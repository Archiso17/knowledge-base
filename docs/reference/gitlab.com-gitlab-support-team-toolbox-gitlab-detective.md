# GitLab.Com  GitLab Support Team  Toolbox  GitLab Detective

[**README.md**](https://gitlab.com/gitlab-com/support/toolbox/gitlab-detective/-/blob/main/README.md?ref_type=heads)

## GitLab Detective

> **Note**
> GitLab Detective is [an experimental tool](https://docs.gitlab.com/policy/development_stages_support/#experiment). Use the issue tracker in this project if you have questions or encounter trouble using GitLab Detective. Please [share your feedback](https://gitlab.com/gitlab-com/support/toolbox/gitlab-detective/-/issues/203 "GitLab Detective Feedback 2026") if there are features or improvements you would like to see implemented.

GitLab Detective is an automated diagnostic tool that helps identify and troubleshoot common issues in Omnibus-based GitLab installations. It runs a series of read-only checks against your GitLab instance using containerized Ansible playbooks and provides actionable guidance for resolving problems.

## What GitLab Detective Does

GitLab Detective checks for:

- Configuration issues and misalignments
- Performance problems and bottlenecks
- Security concerns
- Common operational mistakes
- Version-specific known issues

Each check includes detailed failure messages with links to an issue and resolution steps (if known).

## Contributing to GitLab Detective

We welcome contributions to GitLab Detective! Whether you're fixing bugs, adding new checks, improving documentation, or suggesting features, your help makes this tool better for everyone. Ways to contribute:

- Report issues: Found a bug or have a feature request? Open an issue with details about your environment and the problem you encountered.
- Add new checks: Have an idea for a diagnostic check? See CONTRIBUTING.md for tips on creating checks.
- Improve documentation: Help make GitLab Detective easier to use by clarifying instructions or adding examples.
- Fix bugs and add new features: Browse open issues and submit a merge request with your fix.

## Scope

#### Supported

- Omnibus-based GitLab installations
- GitLab 13.0 and later
- Multi-node and single-node deployments

#### Not Supported

- GitLab Helm Chart deployments (coming soon!)
- External Postgresql and Redis (coming soon!)
- Self-compiled GitLab installations
- Non-default log directories
- GitLab Runner host checks

## Architecture

GitLab Detective consists of two main components:

**Container-Based Ansible Application**: The core diagnostic engine runs as a containerized Ansible application that executes read-only checks across your GitLab infrastructure. Checks are organized as Ansible playbooks and executed within an isolated container environment.

**Frontend Helper**: An interactive CLI tool that guides users through configuration, inventory generation, and execution. The frontend simplifies setup for first-time users and can be used interactively or configured for automation.

## Prerequisites

- **Detective host**: A machine where you will run GitLab Detective commands from.
- **GitLab instance**: Omnibus-based GitLab 13.0 or later
- **SSH access**: SSH key and user account with `sudo` permissions on GitLab nodes
- **Container runtime**: Docker or Podman (for running the diagnostic checks)
- **Network access**: Ability to SSH to all nodes in your GitLab environment from your GitLab Detective host

## Where to run GitLab Detective

Run GitLab Detective from a computer where you can SSH to the nodes in your GitLab environment. We do not recommend trying to run it on one of the hosts running GitLab services.

## Quick Start

#### Option 1: Using the CLI Frontend (Recommended for First-Time Users)

The interactive CLI frontend guides you through configuration.

1. [Install the frontend](#installing-the-frontend)
2. Run the `detective` command, and follow the prompts to configure the SSH key path, execution environment image, and GitLab instance details:

```shell
./detective
```

To skip the prompts in step 2, create a `detectiverc.json` file in the same directory as the binary:

```json
{
  "ssh_key_path": "~/.ssh/id_ed25519",
  "ssh_user": "ubuntu",
  "execution_environment_image": "registry.gitlab.com/gitlab-com/support/toolbox/gitlab-detective:latest",
  "gitlab_version": "17.7.5"
}
```

#### Option 2: Using the Container Image (For Automation)

Run checks directly using the container:

```shell
podman run \
  -v $HOME/.ssh:/runner/.ssh:ro \
  -v $(pwd)/inventory.yml:/inventory.yml:ro \
  -v $(pwd)/results:/working \
  registry.gitlab.com/gitlab-com/support/toolbox/gitlab-detective:latest \
  ansible-playbook \
  --inventory /inventory.yml \
  /detective/playbooks/playbook.yml
```

### Running Checks

#### Interactive Mode

```shell
./detective
```

The tool will prompt you for:

- SSH key path
- SSH username (default: root)
- Execution environment image
- GitLab version

#### Non-Interactive Mode

```shell
detective \
  --ssh_key_name id_ed25519 \
  --execution_environment_image registry.gitlab.com/gitlab-com/support/toolbox/gitlab-detective:latest \
  --inventory_path inventory.yml
```

## Understanding Results

GitLab Detective generates a report called `failed_checks_report` with check results. The report is created in the directory containing the `detective` binary. Each check includes:

- **Status**: Pass or fail
- **Message**: What went wrong (if failed)
- **Workaround URL**: Link to resolution steps
- **Host**: Which node the check ran on

Review the report and address any failed checks. Re-run GitLab Detective after making changes to verify fixes.

## Frontend

GitLab Detective comes with a frontend binary (`detective`) which can assist with running checks on a remote host. See the [installation instructions](#installing-the-frontend) for more information on installing the frontend.

The GitLab Detective frontend is distributed as a single binary for the following operating systems:

- Linux (x86\_64 and aarch64/arm64)
- macOS (aarch64/Apple Silicon)

The frontend has been tested with the following container runtimes:

**macOS**:

- [Rancher Desktop](https://rancherdesktop.io/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Docker running in [Lima](https://lima-vm.io/)

**Linux**:

- Docker

The frontend has been tested primarily on Ubuntu, Rocky Linux, and Amazon Linux 2023.

### Installing the frontend

Command line arguments are meant to be examples for a basic setup. Further research may be necessary to meet the requirements of your own environments.

#### Step 1: Install Docker

Docker is software that allows GitLab Detective to run in an isolated environment. You need to install it on the computer where you'll run GitLab Detective (called the "GitLab Detective host").

**For macOS users:**

1. Download and install [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/) or [Rancher Desktop](https://rancherdesktop.io/).
2. Follow the installation wizard and start the application.

**For Linux users:**

1. Follow the [official Docker installation guide](https://docs.docker.com/engine/install/) for your Linux distribution.
2. Verify Docker is running: `docker --version`

**Note:** [Podman](https://podman-desktop.io/) is an alternative to Docker that is also supported

#### Step 2: Set up SSH access

SSH (Secure Shell) is how GitLab Detective connects to your GitLab servers to run checks. You need:

1. **An SSH key**:
	1. If you don't have one, create it by opening a terminal and running:
	```shell
	ssh-keygen -t ed25519 -C "user@example.com"
	```
	1. Press Enter to accept the default location (`~/.ssh/id_ed25519`)
		2. You can set a password or press Enter twice to skip
		3. You need to copy your SSH key to each GitLab server. Run this command for each server:
	```shell
	ssh-copy-id user@example.com
	```
2. **A user account on your GitLab servers** that can use `sudo` (administrative privileges)
3. **Test your SSH connection** to make sure it works:
	```shell
	ssh user@example.com
	```
	If you can log in without errors, you're ready to proceed

#### Step 3: Create a Detective directory (recommended)

It's helpful to keep all Detective files in one place:

1. Open a terminal
2. Create a new directory:
	```shell
	mkdir ~/gitlab-detective
	```
3. Navigate into it:
	```shell
	cd ~/gitlab-detective
	```

You'll run all Detective commands from this directory.

#### Step 4: Download the Detective binary

1. Go to the [Releases page](https://gitlab.com/gitlab-com/support/toolbox/gitlab-detective/-/releases)
2. Find the latest release (at the top of the page)
3. Download the correct file for your operating system:
	- **macOS (Apple Silicon/M1/M2/M3)**: `detective-macos`
		- **Linux (Intel/AMD 64-bit)**: `detective-amd64`
		- **Linux (ARM 64-bit)**: `detective-arm64`

#### Step 5: Rename the binary

Rename the downloaded file to `detective`. If skipped, substitute `detective` in any future commands with the actual binary name:

```shell
cd ~/gitlab-detective
mv /path/to/downloaded/detective-macos detective
```

**Note:** Replace `detective-macos` with the actual filename you downloaded (e.g., `detective-amd64`).

#### Step 6: Make the binary executable

By default, downloaded files can't be run as programs. You need to change the permissions:

```shell
chmod +x detective
```

This command tells your operating system that `detective` is a program that can be executed.

#### Step 7: Verify the installation

Test that everything is working:

```shell
./detective --help
```

You should see a help message with usage information. If you see an error ginstead, double-check the previous steps.

**macOS users:** If you see a security warning saying the app is from an unidentified developer:

1. Go to System Preferences → Privacy & Security
2. Click "Allow Anyway" next to the message about `detective`
3. Run `./detective --help` again

macOS binary signing [is planned in the future](https://gitlab.com/gitlab-com/support/toolbox/gitlab-detective/-/issues/174).

#### What's next?

Now that the frontend is installed, you can run GitLab Detective! See the [Running the frontend](#running-the-frontend) section for next steps.

## Running the frontend

The frontend is designed to guide you through the process of running GitLab Detective, and is designed to be easy to use.

```md
usage: detective [-h] [--config_path CONFIG_PATH] [--container_runtime_executable CONTAINER_RUNTIME_EXECUTABLE]
                    [--playbook_path PLAYBOOK_PATH] [--inventory_path INVENTORY_PATH] [--non_interactive] [--no_cleanup]
                    [--save_config] [--execution_environment_image EXECUTION_ENVIRONMENT_IMAGE] [--ssh_key_name SSH_KEY_NAME]

options:
  -h, --help            show this help message and exit
  --config_path CONFIG_PATH
                        Path to config file
  --container_runtime_executable CONTAINER_RUNTIME_EXECUTABLE
                        Container runtime executable to use. Must be one of: podman, docker
  --playbook_path PLAYBOOK_PATH
                        Path to the Detective playbook to run (must be inside the execution environment)
  --inventory_path INVENTORY_PATH
                        Path to the Ansible inventory file to use for this run
  --non_interactive     Run without prompting anything (fail on missing config keys)
  --no_cleanup          Don't clean up temp dirs after run
  --save_config         Should the config be saved after a successful run?
  --execution_environment_image EXECUTION_ENVIRONMENT_IMAGE
                        Full path to the execution environment image to use
  --ssh_key_name SSH_KEY_NAME
                        The SSH key to use to connect to hosts
```

Detective is changing rapidly, so these options are subject to change. Run `detective --help` to print up-to-date usage information.

Running the frontend without any command line arguments will walk you through running Detective by prompting you for information when needed. If you specify any options on the command line or in the [configuration file](#configuration), those prompts will be skipped.

You'll need to provide an [Ansible inventory file](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html) to inform Detective of your architecture. It should use the correct [host groups](#inventory-host-groups) If you don't provide an inventory on the command line, the frontend will launch the [inventory generator](#inventory-generator) and walk you through creating one.

## SSH key behavior

For convenience, you can specify either the name of an SSH private key file located in `~/.ssh` (for example, `id_ed25519`) or the path to the private key file (for example, `/opt/keys/id_ed25519`). This means you can use private keys located at any path.

If you want to use a key that's located in your GitLab Detective working directory, prefix the file name with `./` explicitly. For example, if you have a private key file named `detective_key` in your Detective working directory, use `./detective_key`. If you don't add the `./`, Detective will look for the key in `~/.ssh/` instead, which might not be correct.

## Inventory generator

The GitLab Detective frontend includes an inventory generator to assist in creating an inventory for running Detective. If the inventory file specified in the `inventory_path` option doesn't exist, the inventory generator will be launched automatically. The default inventory path is `hosts.yml`.

## Inventory host groups

GitLab Detective uses the following host groups to run checks:

- `consul_nodes` - Applies to all [Consul](https://docs.gitlab.com/administration/consul/) nodes.
- `database_primary_nodes` - Applies to all **primary** [PostgreSQL](https://docs.gitlab.com/administration/postgresql/) nodes.
- `database_replica_nodes` - Applies to all **replica** [PostgreSQL](https://docs.gitlab.com/administration/postgresql/) nodes.
- `praefect_postgresql_nodes` - Applies to all **Praefect** [PostgreSQL](https://docs.gitlab.com/administration/postgresql/) nodes.
- `gitaly_nodes` - Applies to all [Gitaly](https://docs.gitlab.com/administration/gitaly/) nodes.
- `pgbouncer_nodes` - Applies to all [PgBouncer](https://docs.gitlab.com/administration/postgresql/pgbouncer/) nodes.
- `praefect_nodes` - Applies to all [Praefect](https://docs.gitlab.com/administration/gitaly/praefect/) nodes.
- `prometheus_nodes` - Applies to all [Prometheus](https://docs.gitlab.com/administration/monitoring/prometheus/) nodes.
- `rails_nodes` - Applies to all Rails (webservice) nodes.
- `redis_cache_primary_nodes` - Applies to all **primary** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) cache nodes.
- `redis_cache_replica_nodes` - Applies to all **replica** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) cache nodes.
- `redis_persistent_primary_nodes` - Applies to all **primary** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) persistent nodes.
- `redis_persistent_replica_nodes` - Applies to all **replica** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) persistent nodes.
- `redis_primary_nodes` - Applies to all **primary** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) nodes.
- `redis_replica_nodes` - Applies to all **replica** [Redis](https://docs.gitlab.com/omnibus/settings/redis/) nodes.
- `sidekiq_nodes` - Applies to all [Sidekiq](https://docs.gitlab.com/administration/sidekiq/) nodes.

There's also a special host group (`single_node`) for single-node Linux package installations. This host group will implicitly run all checks that apply to a single-node instance.

An inventory file for a single-node instance might look like this:

```yaml
single_node:
  hosts:
    gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
```

An inventory file for a [2000 user reference architecture](https://docs.gitlab.com/administration/reference_architectures/2k_users/) might look like this:

```yaml
rails_nodes:
  hosts:
    rails.gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
sidekiq_nodes:
  hosts:
    sidekiq.gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
gitaly_nodes:
  hosts:
    gitaly.gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
redis_primary_nodes:
  hosts:
    redis.gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
database_primary_nodes:
  hosts:
    db.gitlab.example.net:
      ansible_port: 22
      ansible_user: example_user
```

## Configuration

The Detective frontend can use a config file (`detectiverc.json` by default) to provide the information needed for the Detective run. The format of this file is relatively straightforward, and follows the command line options as closely as possible. Here's an example config:

```json
{
  "config_path": "detectiverc.json",
  "container_runtime_executable": "docker",
  "playbook_path": "/detective/playbooks/playbook.yml",
  "inventory_path": "hosts.yml",
  "non_interactive": false,
  "no_cleanup": false,
  "save_config": true,
  "execution_environment_image": "registry.gitlab.com/gitlab-com/support/toolbox/gitlab-detective:0fe308b3427b062a2ff533d3e13aee0369a789f7-amd64",
  "ssh_key_name": "google_compute_engine"
}
```

## Data collection and security

For information about data collected by GitLab Detective, and security best practices while using the tool, see Data and Security.

## Troubleshooting

For common issues and solutions, see Troubleshooting GitLab Detective.

Common problems:

- **SSH connection fails**: Verify SSH key permissions and network access
- **Execution environment image not found**: Check image registry and credentials
- **Checks timeout**: May indicate network issues or slow GitLab instance
