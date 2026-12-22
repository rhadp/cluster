# Development

The code is Ansible: three playbooks, one role per installation stage, and shell scripts that start the playbooks. [Architecture](architecture.md) explains how they fit together.

- [Set up](#set-up)
- [Repository layout](#repository-layout)
- [Check your changes](#check-your-changes)
- [Common changes](#common-changes)
- [Conventions](#conventions)
- [GitHub workflow](#github-workflow)

## Set up

Follow [Set up the repository](installation.md#set-up-the-repository). No extra tools are needed.

## Repository layout

| Path | Content |
|---|---|
| `install.sh`, `info.sh`, `destroy.sh` | Commands for users |
| `install.yml`, `info.yml`, `destroy.yml` | Playbooks started by those commands |
| `inventory/` | Settings and their defaults |
| `inventory/secrets/` | Your credentials, ignored by Git except for the template |
| `roles/` | The installation stages |
| `bin/` | Downloaded OpenShift installers. `bin/README.md` comes from the installer archive and is overwritten by each download. |
| `docs/` | Documentation |

## Check your changes

There are no automated tests or linters. A syntax check catches basic mistakes without touching a cloud account:

```bash
source venv/bin/activate
for playbook in install info destroy; do
  ansible-playbook -i inventory/main.yml -i inventory/arch-default-aws.yml \
    "$playbook.yml" --syntax-check
done
```

It does not check roles in depth. To test a change to a role, create a cluster with its own `RHAS_CLUSTER_NAME`, and destroy it afterwards. Do not use `--check`: the shell tasks are skipped, and later tasks depend on their results.

## Common changes

**Add a setting.** Map the environment variable in `inventory/main.yml`, following the existing `lookup('env', ...)` entries. Add it to `inventory/secrets/.env.example` and to [Configuration](configuration.md).

**Update an operator.** Change the channel and starting version in `roles/<role>/defaults/main.yml`. The version must exist in the catalog of the OpenShift release you deploy.

**Install another operator.** Use the [`install-operator`](architecture.md#the-install-operator-role) role. If the operator is a RHAS component rather than part of the base cluster, add it to [rhadp/manifests](https://github.com/rhadp/manifests) instead.

## Conventions

- Branch from `main` as `feature/<descriptive-name>`.
- Use conventional commit messages, such as `fix: wait for the ingress certificate`.
- Keep each change to one topic.
- Update the documentation in the same change. [AGENTS.md](../AGENTS.md#documentation) has the writing rules, which apply to people and coding agents alike.

## GitHub workflow

`.github/workflows/deploy.yaml` is meant to create a cluster from GitHub Actions on demand. It does not work at present: it runs a playbook, `1_bootstrap_cluster.yml`, that is no longer in the repository. Use `install.sh`.
