## Week 7: Security Hardening and Shift Left

**Sprint 4 Kickoff**

### Overview

In this lab, you apply Kubernetes security controls to your deployed application: RBAC (Role-Based Access Control), NetworkPolicy to restrict pod-to-pod traffic, and SecurityContext to prevent privilege escalation inside containers. You will also add an automated image vulnerability scan to the CI pipeline, making security a gate on every build. After completing this lab, you will have a hardened application deployment with RBAC, NetworkPolicy, SecurityContext, and automated vulnerability scanning all committed to your repository.

### Learning Objectives

- Configure Kubernetes RBAC with a least-privilege ServiceAccount, Role, and RoleBinding
- Apply a NetworkPolicy that restricts pod-to-pod communication to declared paths only
- Configure SecurityContext settings to prevent privilege escalation inside containers
- Add automated image scanning to the GitHub Actions pipeline as a required check
- Understand the difference between authentication and authorization in Kubernetes

### Prerequisites

- Week 6 complete: GitHub Actions CI pipeline passing, branch protection configured
- k3d cluster running with application deployed

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week07`) is instructor-provided starter/reference content for Week 7, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week07.git temp-week07
rm -rf temp-week07/.git
cp -r temp-week07/docs/. docs/
cp temp-week07/scripts/check-week7.sh scripts/
rm -rf temp-week07
```

> **Why remove `temp-week07/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week07`, so none of the starter files would actually show up when you check `git status`.

The new `manifests/*.yaml` files below (ServiceAccount, Role, RoleBinding, and the three NetworkPolicies) and the ServiceAccount/SecurityContext additions to your existing `infrastructure/flask.tf` and `.github/workflows/ci.yml` are **not** provided as files to pull -- you create the new manifests and edit your existing Week 4 (`infrastructure/flask.tf`) and Week 6 (`.github/workflows/ci.yml`) files in place yourself, following the steps below. `docs/` merges into your repo's root-level `docs/`.

> **Why `infrastructure/flask.tf`, not `manifests/flask-deployment.yaml`?** Since Week 4, the Flask `Deployment` has been owned by OpenTofu through `infrastructure/flask.tf`. That file is the source of truth, and OpenTofu's local state tracks what the live cluster should look like. `manifests/flask-deployment.yaml` (from Week 3) still exists in your repo, but it is no longer applied and no longer reflects reality. If you added `serviceAccountName` or `securityContext` to that file and ran `kubectl apply -f manifests/flask-deployment.yaml`, the change would appear to work immediately and then vanish the next time anyone runs `tofu apply` (including as part of an Ansible rebuild), because OpenTofu would revert the Deployment back to whatever `infrastructure/flask.tf` says. Edit `infrastructure/flask.tf` instead, and use `tofu plan`/`tofu apply` to apply the change, so OpenTofu's state and the live cluster stay in agreement.

### Sprint Review: Sprint 3

**Step 1.** Open the sprint board. Move all Sprint 3 items to Done.

**Step 2.** As a team, fill out the What Went Well, What Could Be Better, and What We'll Do Differently Next Sprint sections of `docs/sprint-3-retrospective.md`. The Scrum Master facilitates and records the Team Contributions table. Copy your answers into the Google Doc under "Sprint 3 Close."

- What did you contribute to Sprint 3?
- What is the most important thing the team shipped?
- What would you do differently if Sprint 3 started again?


**Step 3.** Environment checkpoint.

```bash
k3d cluster list
kubectl get pods
kubectl get pods -n monitoring
git log --oneline -5
```

Paste into Google Doc under "Sprint 4 Kickoff -- Environment State."

**Step 4.** Assign Sprint 4 roles and open Sprint 4 issues.

---

### Part 1: Kubernetes RBAC

> **Background:** By default, pods run using the `default` ServiceAccount, which has broad permissions. RBAC restricts what actions identities can take on Kubernetes resources. Least privilege means granting only the permissions required for a specific purpose.

**Step 1.** Create `manifests/flask-serviceaccount.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: flask-app
  namespace: default
automountServiceAccountToken: false
```

`automountServiceAccountToken: false` prevents the Kubernetes API token from being automatically mounted inside the container. The Flask app does not call the Kubernetes API, so this token is unnecessary exposure.

**Step 2.** Create `manifests/flask-role.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: flask-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
```

**Step 3.** Create `manifests/flask-rolebinding.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: flask-reader-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: flask-app
    namespace: default
roleRef:
  kind: Role
  name: flask-reader
  apiGroup: rbac.authorization.k8s.io
```

**Step 4.** Update the Flask Deployment to use the new ServiceAccount. Open `infrastructure/flask.tf` and add `service_account_name = "flask-app"` inside the `spec { template { spec { ... } } }` block of the `kubernetes_deployment.flask` resource, alongside the existing `container { ... }` block:

```hcl
      spec {
        service_account_name = "flask-app"

        container {
          name  = "flask"
          image = "week-2-flask:latest"
          # ... existing container config from Week 4 ...
        }
      }
```

Do **not** edit `manifests/flask-deployment.yaml` -- OpenTofu owns this Deployment as of Week 4, and edits to that file are never applied.

**Step 5.** Apply the new RBAC manifests, then apply the ServiceAccount change to the Deployment through OpenTofu.

```bash
kubectl apply -f manifests/flask-serviceaccount.yaml
kubectl apply -f manifests/flask-role.yaml
kubectl apply -f manifests/flask-rolebinding.yaml
```

The ServiceAccount, Role, and RoleBinding are not managed by OpenTofu, so `kubectl apply` is correct for those three. The Deployment change goes through OpenTofu instead:

```bash
cd infrastructure
tofu plan
tofu apply
cd ..
```

`tofu plan` should show exactly one change: the Flask Deployment gaining `service_account_name`. Confirm the plan output before typing `yes` at the apply prompt.

**Discussion (add to Google Doc):** RBAC separates authentication (who are you?) from authorization (what can you do?). Your Flask pod now has a custom ServiceAccount. Does having a custom ServiceAccount mean the pod can do more or less in the cluster than before? What specifically changed? You created a ServiceAccount with no Kubernetes API permissions and disabled automatic token mounting - what attack surface does this reduce compared to the default ServiceAccount behavior?

---

### Part 2: NetworkPolicy

> **Background:** By default, all pods can communicate with all other pods in Kubernetes. A NetworkPolicy restricts which pods can send and receive traffic. Without it, a compromised pod can reach any other pod in the cluster.

**Step 6.** Create `manifests/default-deny.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: default
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

**Step 7.** Apply the deny policy.

```bash
kubectl apply -f manifests/default-deny.yaml
```

**Step 8.** Test that the deny policy blocks traffic. Attempt to reach Flask from a debug pod.

```bash
kubectl run test-pod --image=curlimages/curl:latest --restart=Never --rm -it -- curl --max-time 5 http://flask/health
```

Expected result: the connection times out. **Take a screenshot of the timeout.**

**Step 9.** Create `manifests/allow-nginx-to-flask.yaml`. Without this, `default-deny-ingress` blocks all external traffic into nginx too, and Step 11's verification will fail even with the other two policies correctly applied:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-nginx-to-flask
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: flask
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: nginx
      ports:
        - protocol: TCP
          port: 5000
```


Create `manifests/allow-flask-to-postgres.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-flask-to-postgres
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: flask
      ports:
        - protocol: TCP
          port: 5432
```

Create `manifests/allow-ingress-to-nginx.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-nginx
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
    - Ingress
  ingress:
    - ports:
        - protocol: TCP
          port: 80
```

**Step 10.** Apply the allow policies.

```bash
kubectl apply -f manifests/allow-nginx-to-flask.yaml
kubectl apply -f manifests/allow-flask-to-postgres.yaml
kubectl apply -f manifests/allow-ingress-to-nginx.yaml
```

**Step 11.** Verify the application still works end to end.

```bash
curl http://localhost:<your application port>/incidents
```

Expected: valid JSON response.

**Take a screenshot of the application responding successfully after the allow policies applied. Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** If a real attacker compromised your Nginx container, what traffic paths would they have available after your NetworkPolicies are applied? What paths remain that you might want to restrict further? After applying the allow policies, list each communication path that is now permitted (source, destination, port). Kubernetes NetworkPolicy is enforced by the CNI plugin - if the CNI plugin is not NetworkPolicy-aware, the NetworkPolicy objects exist in etcd but have no enforcement effect. How would you verify that your k3d cluster is actually enforcing NetworkPolicies?

---

### Part 3: SecurityContext

**Step 12.** Add SecurityContext settings to the Flask Deployment. Open `infrastructure/flask.tf` and add a `security_context` block inside the `container { ... }` block of the `kubernetes_deployment.flask` resource (not `manifests/flask-deployment.yaml` -- see the note in the pull-instructions section above):

```hcl
        container {
          name  = "flask"
          image = "week-2-flask:latest"
          image_pull_policy = "IfNotPresent"

          # ... existing env_from, port, resources blocks from Week 4 ...

          security_context {
            allow_privilege_escalation = false
            read_only_root_filesystem  = true
            run_as_non_root            = true
            run_as_user                = 1000

            capabilities {
              drop = ["ALL"]
            }
          }
        }
```

**Step 13.** Apply the updated deployment through OpenTofu.

```bash
cd infrastructure
tofu plan
tofu apply
cd ..
```

`tofu plan` should show the Flask Deployment's container gaining a `security_context` block. Confirm the plan before applying.

**Step 14.** Verify the pods restart and come back healthy.

```bash
kubectl get pods -l app=flask --watch
```

If pods fail to start, check:

```bash
kubectl describe pod <flask-pod-name>
```

A common failure: the Flask app writes to a path that is now read-only. If this happens, add a writable `emptyDir` volume for that specific path.

> **Enterprise Pattern:** Settings like `allowPrivilegeEscalation: false` and `readOnlyRootFilesystem: true` are required by common production security baselines (CIS Kubernetes Benchmark, NSA hardening guide). Dropping all Linux capabilities removes ambient privileges that many container exploits depend on.

**Discussion (add to Google Doc):** `readOnlyRootFilesystem: true` prevents the Flask container from writing to most of its filesystem. Why is this a security improvement? What operational problem does it introduce, and how did you resolve it?

---

### Part 4: Image Vulnerability Scanning in CI

**Step 15.** Update `.github/workflows/ci.yml` to add a Trivy scan job after the build.

```yaml
  security-scan:
    runs-on: ubuntu-latest
    needs: build-and-push
    if: github.event_name != 'pull_request'
    permissions:
      contents: read
      packages: read

    steps:
      - name: Compute lowercase image reference
        id: image
        run: echo "ref=ghcr.io/$(echo '${{ github.repository }}' | tr '[:upper:]' '[:lower:]')/flask-app:latest" >> "$GITHUB_OUTPUT"

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Run Trivy vulnerability scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.image.outputs.ref }}
          format: 'table'
          exit-code: '1'
          severity: 'CRITICAL'
```

**Discussion (add to Google Doc):** The Trivy scan runs after the image is built and pushed. In a stricter security model, where else in the pipeline might you add scanning? What is the tradeoff of scanning earlier versus later?

**Step 16.** Commit all changes.

```bash
git add .github/workflows/ci.yml manifests/ infrastructure/flask.tf
git commit -m "feat: add RBAC, NetworkPolicy, SecurityContext, and Trivy scan to CI"
git push origin main
```

Navigate to the Actions tab and wait for the workflow to run against your push. **Take a screenshot of the Trivy scan result in GitHub Actions. It is expected to fail. Read over its logs to ensure that a result is printed out. Do not worry if you have a red "X" in your Actions workflow. Add the Trivy log to your team's Google Doc.**

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-4.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: Flask Uses Custom ServiceAccount

```bash
kubectl get pod -l app=flask -o jsonpath='{.items[0].spec.serviceAccountName}'
```

Expected output: `flask-app`

#### Validation Check: NetworkPolicy Applied

```bash
kubectl get networkpolicy
```

Expected: rows for `default-deny-ingress`, `allow-nginx-to-flask`, `allow-flask-to-postgres`, and `allow-ingress-to-nginx`.

#### Validation Check: Application Works After NetworkPolicy

```bash
curl -s http://localhost:8081/incidents
```

Expected: valid JSON.

#### Validation Check: SecurityContext Is Set

```bash
kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].securityContext.allowPrivilegeEscalation}'
```

Expected output: `false`

#### Validation Check: OpenTofu State Matches the Cluster (No Drift)

```bash
cd infrastructure
tofu plan
cd ..
```

Expected output: `No changes. Your infrastructure matches the configuration.` If `tofu plan` shows a pending change to the Flask Deployment, `infrastructure/flask.tf` and the live cluster have drifted apart -- usually because a change was applied with `kubectl apply` instead of `tofu apply`. Fix `infrastructure/flask.tf` and re-run `tofu apply` before continuing.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week7.sh
./scripts/check-week7.sh
```

**Take a screenshot of `./scripts/check-week7.sh` passing. Add it to your team's Google Doc.**

---

### Deliverables

- `manifests/flask-serviceaccount.yaml`, `flask-role.yaml`, `flask-rolebinding.yaml` committed
- `manifests/default-deny.yaml`, `allow-nginx-to-flask.yaml`, `allow-flask-to-postgres.yaml`, and `allow-ingress-to-nginx.yaml` committed
- `infrastructure/flask.tf` updated with `service_account_name` and `security_context` on the `kubernetes_deployment.flask` resource
- `.github/workflows/ci.yml` updated with Trivy scan job
- `tofu plan` shows no drift (`No changes`)
- `./scripts/check-week7.sh` runs clean

---

### Sprint Backlog: Preparing for Week 8

Before leaving, the Scrum Master ensures the following tickets are open:

- Provision MinIO container as backup target
- Configure restic to back up PostgreSQL data volume to MinIO
- Set up GitHub Actions scheduled backup workflow
- Simulate data loss and execute recovery drill
- Write Week 8 runbook
- Update Google Doc with Week 8 reflections and storage check

---

