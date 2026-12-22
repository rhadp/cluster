# Installation

This guide takes you from an empty cloud account to a running cluster.

- [Prerequisites](#prerequisites)
- [Set up the repository](#set-up-the-repository)
- [Describe the cluster](#describe-the-cluster)
- [Create the cluster](#create-the-cluster)
- [Log in](#log-in)
- [Next steps](#next-steps)
- [Remove the cluster](#remove-the-cluster)

## Prerequisites

Accounts and access:

- An AWS or Google Cloud account with enough quota for six 4 to 8 vCPU nodes (three for a compact cluster), and credentials that can create a cluster
- A DNS domain whose public zone is hosted in that account (Route 53 or Cloud DNS)
- A Red Hat pull secret from [console.redhat.com](https://console.redhat.com/openshift/create)

Tools on your machine, which must run macOS or Linux:

| Tool | Used for |
|---|---|
| Python 3 with `venv` and `pip` | Running Ansible |
| `oc` | Configuring the cluster |
| `helm` | Installing the certificate integration for routes |
| `htpasswd` | Creating the local accounts (package `httpd-tools` or `apache2-utils` on Linux) |
| `curl` and `tar` | Downloading the OpenShift installer |

A missing `helm` or `htpasswd` only shows up after the cluster has been created, so check first:

```bash
command -v python3 oc helm htpasswd curl tar
```

## Set up the repository

```bash
git clone https://github.com/rhadp/cluster.git
cd cluster

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

The virtual environment must be named `venv`, because the scripts activate it by that name.

## Describe the cluster

1. Save your pull secret as `inventory/secrets/pull-secret.txt`.
2. Create your settings file:

   ```bash
   cp inventory/secrets/.env.example inventory/secrets/.env
   ```

3. Edit `inventory/secrets/.env`. Set the cloud provider, topology, OpenShift version, base domain, cloud credentials and `LETSENCRYPT_EMAIL`. Replace every placeholder: the shell reads this file, and `<your email>` is a syntax error.
4. If you are not on an Apple Silicon Mac, set `INSTALLER_ARCHITECTURE` to `mac`, `linux` or `linux-arm64`.
5. Change the default passwords. They are public in this repository and protect services that are reachable from the internet. See [Users and passwords](configuration.md#users-and-passwords).

For Google Cloud, set `CLOUD_PROVIDER=gcp` and use the [Google Cloud settings](configuration.md#google-cloud) instead of the AWS ones.

Git ignores new files in `inventory/secrets/`, so your credentials are not committed.

## Create the cluster

```bash
./install.sh
```

Allow 60 to 90 minutes. The script pauses several times for up to five minutes while services settle. It ends by printing the console address.

## Log in

Open the console address, choose **OpenShift** on the login page, and enter the administrator account. The defaults are `admin` and `openshift`.

The other choice, **AutomotiveSuite**, signs in through Keycloak. Anyone who can reach the login page can register an account there. See [Authentication](architecture.md#authentication) for the rights such users get.

For the command line, use the kubeconfig that the installation saved. The name is `<cluster name>-<cloud>`:

```bash
export KUBECONFIG=~/.kube/rhas-aws
oc get nodes
```

The installer's `kubeadmin` user is removed. The kubeconfig keeps working independently of the login page, so keep it safe.

Avoid shutting the cluster down during its first 24 hours. Doing so can [block logins after the restart](troubleshooting.md#login-loop-after-restarting-a-new-cluster).

## Next steps

Add RHAS components from [rhadp/manifests](https://github.com/rhadp/manifests), following the instructions in that repository. To use your own copy of the manifests, see [GitOps repository](configuration.md#gitops-repository).

## Remove the cluster

```bash
./destroy.sh
```

This deletes the cluster, its data and its local files without asking for confirmation. Run it on the machine that created the cluster, with the same settings file. Read [`destroy.sh`](cli.md#destroysh) first: a failed removal can leave cloud resources behind.
