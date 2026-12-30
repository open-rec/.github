# Get help with OpenRec

You can ask in English or Chinese. Start with the [welcome discussion](https://github.com/orgs/open-rec/discussions/13)
and the [quick start](https://github.com/open-rec/openrec#quick-start).

| What do you want to do? | Where to go |
|---|---|
| Ask about installation, integration or unexpected results | [Q&A](https://github.com/open-rec/openrec/discussions/categories/q-a) |
| Discuss a possible change or trade-off | [Ideas](https://github.com/open-rec/openrec/discussions/categories/ideas) |
| Share a demo, experiment or deployment | [Show and tell](https://github.com/open-rec/openrec/discussions/categories/show-and-tell) |
| Report a reproducible defect | Choose the affected repository below |
| Report a suspected vulnerability | Follow the [private reporting instructions](SECURITY.md) |

## Report a bug

If you are unsure which component is responsible, open one
[distribution issue](https://github.com/open-rec/openrec/issues/new/choose).
For problems spanning services, list the affected components and link related work there.

| Symptom | Issue tracker |
|---|---|
| Organization profile, product tour or shared issue forms | [Community pages](https://github.com/open-rec/.github/issues) |
| Setup, deployment, Web Demo or version compatibility | [openrec](https://github.com/open-rec/openrec/issues) |
| Recommendations, push requests or graph execution | [rec-server](https://github.com/open-rec/rec-server/issues) |
| Console UI, workflows, publication or rollback | [rec-console](https://github.com/open-rec/rec-console/issues) |
| Offline retrieval, features or training | [rec-algorithm](https://github.com/open-rec/rec-algorithm/issues) |
| Model loading, scoring or inference | [rank-engine](https://github.com/open-rec/rank-engine/issues) |
| Kafka ingestion, projections or streaming features | [data-processor](https://github.com/open-rec/data-processor/issues) |
| Docker services, storage or observability | [bigdata-platform](https://github.com/open-rec/bigdata-platform/issues) |
| Java, Go or Python client behavior | [sdk](https://github.com/open-rec/sdk/issues) |
| Feature catalog, sample models, serving evaluation, benchmarks or autotest | [openrec](https://github.com/open-rec/openrec/issues) |
| Dataset adapters, offline studies or reviewed results | [experiments](https://github.com/open-rec/experiments/issues) |

## Help others reproduce the problem

Include the release or commit, deployment mode, operating system, relevant tool versions,
smallest failing command and expected result. For startup problems, include the first error
and the output from `curl -sS http://127.0.0.1:13579/ready` if rec-server is reachable.

Remove credentials, identifying data, private URLs and internal hostnames. Share a short
sanitized excerpt. Browser traces, request journals and complete logs may contain private data.
