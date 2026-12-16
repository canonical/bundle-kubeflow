# Contributing

## Overview

This guide covers contributions to the Charmed Kubeflow bundle repository.
We welcome contributions of all sizes, from small fixes to new features.

To discuss a use case or a proposed change, join the
[MLOps community on Matrix](https://matrix.to/#/#charmhub-mlops-kubeflow:ubuntu.com)
or visit [Discourse](https://discourse.charmhub.io/tag/kubeflow).
To report a security issue, follow the [security policy](SECURITY.md).

Charmed Kubeflow's components and documentation live in separate repositories.
For documentation changes, use the
[documentation repository](https://github.com/canonical/charmed-kubeflow-documentation).

## Before you open a pull request

To make your pull request (PR) easier to review:

- For new features, architectural changes, or major documentation updates,
  [open an issue](https://github.com/canonical/bundle-kubeflow/issues) first.
  Explain the problem and your intended use case so maintainers can discuss
  the approach with you before implementation.
- Keep each PR focused. Put unrelated changes in separate PRs where practical.
- Add or update relevant tests and documentation, or agree with maintainers
  on follow-up work.
- In the PR description, explain what was wrong or missing, why you chose your
  approach, and how you verified the change. Include the results of checks and
  any checks you could not run.
- Whether you contribute by hand or with AI or other tools, check your changes
  locally and be ready to explain them during review.

The repository uses tox for checks. Run `tox -e lint` for the configured
style checks. The [tox configuration](tox.ini) also defines bundle deployment
tests; these require suitable Kubernetes and Juju infrastructure. Choose checks
appropriate to your change and describe the results in your PR.

Respond to review feedback on your PR.

## Canonical Contributor Agreement

Before contributing, read and sign the
[Canonical contributor agreement](https://ubuntu.com/legal/contributors).
