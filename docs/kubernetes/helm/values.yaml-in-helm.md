
Okay, here is the process demonstrated in the video for creating a Helm chart from scratch, presented in a Markdown file format.

```markdown
# Creating Your First Helm Chart (Helm v2)

This guide follows the steps shown in the "Creating Your First Helm Chart" video by the "justmeandopensource" channel, demonstrating how to build a simple Helm chart manually using Helm v2.

**Video Reference:** [Link to the original video if available]

**Speaker:** Venkat (justmeandopensource)
**Helm Version Used:** v2.14.1 (Client & Server/Tiller)
**Kubernetes Version Used:** v1.15.3 (Client v1.16.0)

**Note:** Helm v3 has significant differences, primarily the removal of the Tiller server component. While the core chart structure remains similar, installation and management commands differ. This guide focuses *only* on the v2 process shown.

## Prerequisites

1.  A running Kubernetes cluster.
2.  `kubectl` configured to interact with your cluster.
3.  Helm v2 client installed.
4.  Tiller (Helm v2 server component) installed in your cluster. (Refer to the "Getting Started with Helm" video mentioned by the speaker for installation).
5.  Basic understanding of Kubernetes concepts (Deployments, Services, Pods) and YAML.
6.  A text editor (`vi` is used in the video, but any editor works).
7.  (Optional) `tree` command for viewing directory structures.

## 1. Setting Up the Directory Structure

Helm charts follow a specific directory structure. We'll create ours manually.

```bash
# Create a parent directory for charts (optional, for organization)
mkdir charts
cd charts

# Create the directory for our specific chart
# IMPORTANT: The directory name becomes the chart's default name.
mkdir my-nginx
cd my-nginx

# Verify the current directory
pwd
# Expected output: .../charts/my-nginx
```

## 2. Creating the `Chart.yaml` File

This file contains metadata about the chart.

*   Create the file `Chart.yaml` (note the capital 'C').
*   Add the mandatory fields: `apiVersion`, `name`, `version`.
*   Add optional fields like `appVersion` and `description`.

```bash
# Create and open the file in an editor (e.g., vi)
vi Chart.yaml
```

**`Chart.yaml` Content:**

```yaml
# The Chart API version (v1 for Helm v2 charts) - REQUIRED
apiVersion: v1
# The name of the chart - REQUIRED
# Best practice: Should match the directory name.
name: my-nginx
# The version of the chart itself (SemVer 2 recommended) - REQUIRED
version: 0.1.0
# Optional: The version of the application this chart deploys
appVersion: 1.0
# Optional: A single-sentence description of the project
description: My custom nginx chart
# Optional: The version of Tiller that this chart requires (Example shown later)
# tillerVersion: "<2.14.0"
```

*   Save and close the file.

## 3. Creating the `templates` Directory and Manifests

The `templates` directory holds the Kubernetes manifest files that Helm will process.

```bash
# Create the templates directory
mkdir templates
```

We'll generate basic YAML manifests using `kubectl`'s dry-run feature and place them in the `templates` directory.

**a) Create `deployment.yaml`:**

```bash
# Generate Deployment YAML and redirect to file
kubectl create deploy my-nginx --image nginx --dry-run -o yaml > templates/deployment.yaml

# Review the generated file (optional)
cat templates/deployment.yaml
```

**b) Create `service.yaml`:**kube

```bash
# Generate Service YAML and redirect to file
# Exposing the deployment created above (even though it's dry-run, kubectl understands the intent)
kubectl expose deploy my-nginx --port 80 --dry-run -o yaml > templates/service.yaml

# Review the generated file (optional)
cat templates/service.yaml
```

At this point, your chart structure should look like this:

```
my-nginx/
├── Chart.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml

1 directory, 3 files
```

*Initially, the speaker only creates `deployment.yaml`, installs, then adds `service.yaml` and upgrades. For simplicity here, we create both upfront.*

## 4. Installing the Helm Chart

Now we can install the chart onto the Kubernetes cluster using Helm.

```bash
# Install the chart from the current directory ('.')
# Give the release a name using --name
helm install --name my-nginx .

# Check the status of the release
helm list

# Check the created Kubernetes resources
kubectl get all
# You should see the deployment, pods, replicaset, and service starting up.
```

## 5. Introducing Parameterization with `values.yaml`

To make the chart configurable, we use a `values.yaml` file and Go template syntax in our manifests.

**a) Create `values.yaml`:**

This file holds default values that can be overridden during installation or upgrade.

```bash
# Create and open the file
vi values.yaml
```

**`values.yaml` Content:**

```yaml
# Default replica count
replicaCount: 1

# Nested values for the service
service:
  # Default service type
  type: ClusterIP # Changed to NodePort/LoadBalancer later in demo
```

*   Save and close the file.

**b) Update `templates/deployment.yaml`:**

Modify the `replicas` field to use the value from `values.yaml`.

```bash
# Edit the deployment template
vi templates/deployment.yaml
```

Find the `spec:` section and change `replicas: 1` (or whatever it was generated as) to:

```yaml
spec:
  # Use the replicaCount value from values.yaml
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: my-nginx
  # ... rest of the deployment spec ...
```

*   Save and close the file.

**c) Update `templates/service.yaml`:**

Modify the `type` field to use the value from `values.yaml`.

```bash
# Edit the service template
vi templates/service.yaml
```

Find the `spec:` section and change `type: ClusterIP` to:

```yaml
spec:
  # Use the service.type value from values.yaml
  type: {{ .Values.service.type }}
  ports:
    - port: 80
      protocol: TCP
      targetPort: 80
  selector:
    app: my-nginx
# ... rest of the service spec ...
```

*   Save and close the file.

**d) Bump Chart Version:**

It's good practice to increment the chart version when making changes.

```bash
# Edit Chart.yaml
vi Chart.yaml
```

Change `version: 0.1.0` to `version: 0.2.0` (or subsequent versions like 0.3.0, 0.4.0 as changes are made).

*   Save and close the file.

Your structure now includes `values.yaml`:

```
my-nginx/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml

1 directory, 4 files
```

## 6. Installing/Upgrading with Custom Values

You can override the defaults in `values.yaml` during installation or upgrade.

**a) Using `--set`:**

Overrides individual values directly on the command line.

```bash
# First, delete the previous release if it exists
helm delete --purge my-nginx

# Install, setting replicaCount to 2
helm install --name my-nginx --set replicaCount=2 .

# Check resources - you should see 2 pods creating/running
kubectl get all
```

**b) Using `--values` (or `-f`):**

Overrides values using an external YAML file.

```bash
# First, delete the previous release
helm delete --purge my-nginx

# Create a separate values file (example)
cat <<-EOF > /tmp/my-nginx.values
replicaCount: 3
EOF

# Install, using the external values file
helm install --name my-nginx --values /tmp/my-nginx.values .
# Or: helm install --name my-nginx -f /tmp/my-nginx.values .

# Check resources - you should see 3 pods creating/running
kubectl get all
```

**c) Upgrading with `--set`:**

You can also use `--set` or `--values` with `helm upgrade`.

```bash
# Upgrade the existing release to use LoadBalancer service type
helm upgrade my-nginx . --set service.type=LoadBalancer

# Check the service - its type should now be LoadBalancer
kubectl get service my-nginx
```

## 7. Managing Helm Releases

*   **List Releases:** `helm list`
*   **Upgrade Release:** `helm upgrade <release-name> <chart-path> [flags]`
*   **Rollback Release:** `helm rollback <release-name> <revision-number>`
*   **Delete Release (v2):** `helm delete --purge <release-name>` (The `--purge` flag removes release history as well).

## 8. Using `helm create` (Alternative)

Helm provides a command to scaffold a basic chart structure with more example files.

```bash
# Go back to the parent 'charts' directory
cd ..

# Create a new chart scaffold named 'myapp'
helm create myapp

# View the generated structure
tree myapp
```

This creates a more comprehensive structure, including `helpers`, `ingress.yaml`, `notes.txt`, `tests`, etc., which can be a good starting point for more complex charts.

## Conclusion

This guide covered the manual creation of a simple Helm v2 chart, including:
*   Directory structure setup.
*   Creating `Chart.yaml` for metadata.
*   Using `kubectl dry-run` to generate basic templates.
*   Installing the chart.
*   Parameterizing templates using `values.yaml`.
*   Installing and upgrading with custom values using `--set` and `--values`.
*   Basic release management (list, upgrade, rollback, delete).
*   An alternative start using `helm create`.

From here, you can explore more advanced Helm templating features, chart dependencies, and best practices from the official Helm documentation.
```
