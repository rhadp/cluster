# Red Hat Automotive Suite: Cluster

This repository creates an OpenShift cluster on AWS or Google Cloud that is ready to host the [Red Hat Automotive Suite](https://github.com/rhadp) (RHAS), a cloud-native development environment for automotive software.

## Why it exists

A new OpenShift cluster is not ready for a team. It has a self-signed certificate, one temporary administrator and no single sign-on, and it has no GitOps or pipeline tooling. Setting these up by hand takes many ordered steps, and the result is hard to reproduce.

This repository does that work with one command. You describe the cluster in one settings file and run `./install.sh`. A second command, `./destroy.sh`, removes the cluster and its cloud resources.

## What you get

- An OpenShift cluster on AWS or Google Cloud, with separate worker nodes or as a compact three-node cluster
- Trusted TLS certificates from Let's Encrypt for the console and all applications
- Single sign-on with Keycloak, plus a local administrator account
- OpenShift GitOps (Argo CD) and OpenShift Pipelines (Tekton)
- The namespaces and access rules that the RHAS components expect

The RHAS components themselves, such as Dev Spaces and Jumpstarter, are not installed. Their manifests are in [rhadp/manifests](https://github.com/rhadp/manifests), and you add them once the cluster is running.

## Example

After the [one-time setup](docs/installation.md), describe your cluster in `inventory/secrets/.env`:

```bash
CLOUD_PROVIDER=aws
CLUSTER_TOPOLOGY=default
CLUSTER_VERSION=4.22.25
CLUSTER_BASE_DOMAIN=example.com
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=eu-central-1
LETSENCRYPT_EMAIL=you@example.com
```

Then create it:

```bash
./install.sh
```

Allow 60 to 90 minutes. When it finishes, the script prints the address of the web console:

```
https://console-openshift-console.apps.rhas.example.com
```

To remove the cluster, run `./destroy.sh`.

## Documentation

| I want to... | Read |
|---|---|
| Install a cluster and log in | [Installation](docs/installation.md) |
| Change the size, region, credentials or users | [Configuration](docs/configuration.md) |
| Look up a command | [Commands](docs/cli.md) |
| Fix a problem | [Troubleshooting](docs/troubleshooting.md) |
| Understand how it works | [Architecture](docs/architecture.md) |
| Change the code | [Development](docs/development.md) |

## Contributing

Fork the repository and open a pull request. [Development](docs/development.md) explains the setup and conventions. Planned work is in the [issues](https://github.com/rhadp/cluster/issues) and on the [project board](https://github.com/orgs/rhadp/projects/1).

## License

Licensed under the terms in [LICENSE](LICENSE). This is not an officially supported Red Hat product.
