# Contributing to OpenRec

A useful first contribution can be a small reproduction, a clearer deployment instruction,
a new SDK example or a focused regression test. [Tell us what you are building](https://github.com/orgs/open-rec/discussions/13)
or [discuss an idea](https://github.com/open-rec/openrec/discussions/categories/ideas) before
starting a change that affects several repositories.

## Choose a repository

Use the [support directory](SUPPORT.md#report-a-bug) to find the repository that owns the
behavior. Installation, version compatibility and cross-component acceptance belong in
[openrec](https://github.com/open-rec/openrec). Open one issue there for a defect spanning
repositories and link component pull requests back to it.

For help using the project, ask in [Q&A](https://github.com/open-rec/openrec/discussions/categories/q-a).
For reproducible bugs, search existing issues and include the release or commit, deployment mode,
environment, steps and expected and actual results. Remove credentials, private data and internal
hostnames from logs. Follow the [security policy](SECURITY.md) for vulnerabilities.

## Make a change

1. Start from the [quick start](https://github.com/open-rec/openrec#quick-start) for a complete
   environment, or use the component README for an isolated change.
2. Create a branch in the affected repository. The checkout script may have left the component
   at a detached release commit.
3. Follow the component's coding conventions. Update the tests and documentation for the change,
   then run the smallest test suite that exercises it.
4. When a contract changes, test both the producer and consumer. Include a distribution check and
   update the [version manifest](https://github.com/open-rec/openrec/blob/master/release/openrec.json)
   once the component commits are available.
5. Open one pull request per repository and concern. Fill out the pull request template with the
   commands you ran, affected modes, migration steps, rollback plan and related changes. Add screenshots for visible changes.

## Changes that need compatibility review

- Recommendation or push payloads and SDK behavior
- Kafka mutation envelopes and storage schemas
- Redis keys, Elasticsearch mappings and aliases
- Serving graphs, model artifacts and feature catalogs
- Compose service names, configuration, ports and readiness checks

For these contracts, specify the version, document migration and rollback, and validate the
change end to end. Prefer additive changes and a deprecation period where possible.
Keep commit subjects short and imperative, such as `add recall release check`.

Participation is governed by the [OpenRec Code of Conduct](CODE_OF_CONDUCT.md).
