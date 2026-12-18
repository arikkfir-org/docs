# docs

The hub-wide part of the `arikkfir-org` knowledge base: conventions, and the designs and runbooks that are about no one
repository. Every repository keeps the pages about it in its own `docs/<repository>/`, the names it creates included
([docs ownership](hub/designs/docs-ownership.md)). Every meaningful unit
of work gets a visual design document in the repository it changes.

## Start here

- [Hub overview](hub/overview.html): the whole platform on one page
- The hub's names, addresses, identities and permissions, each in the pages of the repository that creates it: kfirs/infra's
  [GCP](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/gcp.md), [GitHub](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/github.md) and [Keycloak](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/keycloak.md)
  roots and its [platform](https://cobranch.app/kfirs/infra/blob/main/docs/platform.md), Octomaton's [deployment](octomaton/designs/deployment.md) and
  Fin's [environments](fin/designs/environments.md)
- [Bootstrap runbook](https://cobranch.app/kfirs/infra/blob/main/docs/runbooks/bootstrap.md): bringing the hub up from nothing
- [Octomaton rename runbook](https://cobranch.app/kfirs/infra/blob/main/docs/runbooks/octomaton-rename.md): the one-off move from Octomatron to Octomaton
- [Contributing](CONTRIBUTING.md): commits, pull requests, Linear, design docs

Designs:

| Phase | Design |
| --- | --- |
| 0 | [Documentation](hub/designs/phase-0-documentation.md) |
| 0 | [Each repository owns its docs](hub/designs/docs-ownership.md) |
| 1 | Foundations: the Terraform roots [gcp](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/gcp.md), [argocd](infra/terraform/argocd.md), [github](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/github.md) and [keycloak](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/keycloak.md) |
| 2 | [Octomaton](octomaton/designs/phase-2-octomaton.md) |
| 2 | [octomaton.dev: domain, webhook and Go module](octomaton/designs/octomaton-dev.md) |
| 3 | [Ingress and authentication](https://cobranch.app/kfirs/infra/blob/main/docs/designs/phase-3-ingress-and-auth.md) |
| 4 | [Docs site](hub/designs/phase-4-docs-site.md), replaced by the composition below |
| 4 | [Docs site composition: one URL space from every repository](hub/designs/docs-site-composition.md) |
| 5 | [Claude Code tooling](tooling/designs/phase-5-tooling.md) |

## Formats

| Format                     | Use for                                                         | Published as                                                   |
|----------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|
| Markdown (`.md`)           | Designs, runbooks, conventions                                  | `page.md.html` (rendered) and `page.md` (original, for agents) |
| HTML (`.html`)             | Rich, self-contained pages such as generated architecture views | `page.html`, unchanged                                         |
| Images (`.svg`, `.png`, …) | Diagrams referenced from pages                                  | unchanged                                                      |

Diagrams in Markdown are Mermaid code blocks; GitHub and the site both render them.

## Publishing

Every push to `main` publishes this repository to `https://docs.dev.kfirs.com/<path>` (behind the hub's sign-in), in one URL space with every other repository's `docs/`, so this page is at [README.md.html](https://docs.dev.kfirs.com/README.md.html). There are no menus or index pages; link to pages directly. How it works: [docs site composition](hub/designs/docs-site-composition.md).
