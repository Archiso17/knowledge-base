# First, delete any existing deployment with the same name if needed

Okay, here's an explanation of the video content in Markdown format, focusing on the steps and concepts covered for creating a Helm chart.

## Creating Your First Helm Chart (Video Summary)

The video demonstrates how to create a basic Helm chart from scratch for deploying a simple Nginx application on Kubernetes. It covers the fundamental structure, required files, adding Kubernetes manifests, installing, upgrading, rolling back, and basic parameterization using `values.yaml`.

**Speaker:** Venkat from the "Just Me and Open Source" channel.

**Key Technologies/Versions Used:**

*   **Helm:** v2.14.1 (Client & Server/Tiller). *Note: The speaker explicitly mentions using v2 and that Helm v3 (which removes Tiller) has differences.*
*   **Kubernetes:** Client v1.16.0, Server v1.15.3
*   **kubectl:** Used for generating manifest examples and interacting with the cluster.

---

### 1. Introduction & Prerequisites (0:00 - 1:22)

*   The goal is to create a first Helm chart.
*   Assumes the viewer has Helm v2 and Tiller installed, and a Kubernetes cluster available.
*   Assumes basic familiarity with Helm commands (`install`, `update`, `rollback`, `delete`).

### 2. Why Create Your Own Helm Chart? (1:22 - 2:03)

*   Instead of just using `kubectl create deploy` or existing charts.
*   **Standardization:** Enforce consistency across deployments within a team.
*   **Best Practices:** Share and reuse configuration patterns.
*   **Packaging:** Bundle application components (Deployment, Service, etc.) together.
*   **Parameterization:** Make parts of the deployment configurable (e.g., image tag, replica count).
*   **Reusability:** Avoid writing the same manifests repeatedly.
*   **CI/CD:** Integrate easily into automated deployment pipelines.

### 3. Manual Chart Creation: Structure & Required Files (2:03 - 5:19)

*   The speaker chooses to build the chart manually first to show the core components, rather than using `helm create`.
*   **Create Chart Directory:**
    ```bash
    mkdir charts
    cd charts
    mkdir my-nginx # The directory name becomes the default chart name
    cd my-nginx
    ```
*   **Create `Chart.yaml` (Metadata File - Uppercase 'C' is crucial):**
    *   This file contains metadata about the chart.
    *   Command: `vi Chart.yaml`
    *   **Mandatory Fields:**
        ```yaml
        apiVersion: v1
        name: my-nginx        # Must match the directory name
        version: 0.1.0       # The version of this chart (SemVer recommended)
        ```
    *   **Optional Fields Added:**
        ```yaml
        appVersion: 1.0      # The version of the application being packaged
        description: My custom nginx chart
        ```
*   **Create `templates` Directory:**
    *   This directory holds the Kubernetes manifest files that will be templated by Helm.
    *   Command: `mkdir templates`

### 4. Adding Kubernetes Manifests to `templates` (5:19 - 8:10)

*   **Generate Deployment Manifest (Shortcut):** Use `kubectl` with `--dry-run -o yaml` to generate a basic manifest.
    ```bash
    # First, delete any existing deployment with the same name if needed
    # kubectl delete deploy my-nginx

    # Generate the deployment YAML and save it
    kubectl create deploy my-nginx --image nginx --dry-run -o yaml > templates/deployment.yaml
    ```
*   **Generate Service Manifest (Shortcut):**
    ```bash
    kubectl expose deploy my-nginx --port 80 --dry-run -o yaml > templates/service.yaml
    ```
*   **Resulting Structure:**
    ```
    my-nginx/
    ├── Chart.yaml
    └── templates/
        ├── deployment.yaml
        └── service.yaml
    ```

### 5. Installing the Chart (8:10 - 11:02)

*   Use `helm install` command from *within* the `my-nginx` directory.
*   `--name`: Gives the Helm release a specific name.
*   `.` (dot): Specifies that the chart to be installed is in the current directory.
    ```bash
    helm install --name my-nginx .
    ```
*   Verify deployment using `kubectl get all` and `helm list`.

### 6. Updating and Upgrading the Chart (11:02 - 14:43)

*   **Modify the Chart:**
    1.  Add a new manifest (e.g., `templates/service.yaml` was added conceptually earlier).
    2.  Update the chart version in `Chart.yaml` (e.g., change `version:` to `0.2.0`). This is crucial for Helm to recognize it as an upgrade.
*   **Upgrade the Release:** Use `helm upgrade <release-name> <chart-path>`.
    ```bash
    # Update Chart.yaml version to 0.2.0
    vi Chart.yaml

    # Upgrade the existing 'my-nginx' release using the chart in the current directory
    helm upgrade my-nginx .
    ```
*   Verify changes with `kubectl get all` (new service appears) and `helm list` (shows increased revision number and updated chart version).

### 7. Rolling Back a Release (14:43 - 15:38)

*   Use `helm rollback <release-name> <revision-number>`.
    ```bash
    # Roll back to the first revision (which only had the deployment)
    helm rollback my-nginx 1

    # Roll forward to the second revision (deployment + service)
    helm rollback my-nginx 2
    ```
*   `helm list` shows the revision number increasing with each rollback operation.

### 8. Parameterization with `values.yaml` (15:38 - 21:45)

*   **Create `values.yaml`:** This file holds default configuration values for the chart.
    *   Command: `vi values.yaml`
    *   Example content:
        ```yaml
        replicaCount: 1
        service:
          type: NodePort
        ```
*   **Update Templates to Use Values:** Modify Kubernetes manifests in the `templates` directory to use Go template syntax `{{ .Values.<path>.<to>.<value> }}`.
    *   Edit `templates/deployment.yaml`:
        *   Change `replicas: 1` to `replicas: {{ .Values.replicaCount }}`
    *   Edit `templates/service.yaml`:
        *   Add `type: {{ .Values.service.type }}` under the `spec:` section.
*   **Update `Chart.yaml` Version:** Increment the chart version (e.g., to `0.3.0` then `0.4.0`) for upgrades.
*   **Install/Upgrade Overriding Values:**
    *   **Using `--set`:** Override individual values directly on the command line.
        ```bash
        helm install --name my-nginx --set replicaCount=2 .
        helm upgrade my-nginx --set service.type=LoadBalancer .
        ```
    *   **Using `--values` (or `-f`):** Provide a separate YAML file containing overrides.
        1.  Inspect default values: `helm inspect values .`
        2.  Save to a file: `helm inspect values . > /tmp/my-nginx.values`
        3.  Edit the file: `vi /tmp/my-nginx.values` (e.g., change `replicaCount: 3`)
        4.  Install using the file: `helm install --name my-nginx --values /tmp/my-nginx.values .`

### 9. Alternative: `helm create` (Scaffolding) (22:10 - 29:08)

*   Helm provides a command to generate a standard chart structure with example files and comments.
    ```bash
    # Navigate outside the manually created chart directory
    cd ..

    # Create a new chart called 'myapp' using the scaffold
    helm create myapp

    # View the generated structure
    tree myapp
    ```
*   This creates `Chart.yaml`, `values.yaml`, `.helmignore`, `templates/` (with deployment, service, ingress, notes, helpers, tests), etc. This is often a better starting point than creating everything manually.

### 10. Documentation & Best Practices (29:08 - 33:55)

*   The speaker shows how to find the official Helm documentation for:
    *   Developing Charts: `helm.sh/docs/developing_charts/` (Covers file structure, `Chart.yaml` fields like `tillerVersion` constraints).
    *   Chart Best Practices: `helm.sh/docs/chart_best_practices/`
*   Recommends reading these for more complex chart development.

This summary covers the core steps and concepts demonstrated in the video for creating and managing a basic Helm chart using Helm v2.
