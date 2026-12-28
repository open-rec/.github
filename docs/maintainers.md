# Maintain the OpenRec community pages

The [organization homepage](https://github.com/open-rec) comes from
[`profile/README.md`](../profile/README.md). Keep its [Chinese edition](../profile/README.zh-CN.md)
and the [distribution quick start](https://github.com/open-rec/openrec#quick-start) aligned
with the same public release.

This repository holds the [shared issue forms](../.github/ISSUE_TEMPLATE).
The [discussion forms](https://github.com/open-rec/openrec/tree/master/.github/DISCUSSION_TEMPLATE)
live in the distribution repository that hosts OpenRec Discussions.

## Release updates

Use the [distribution checklist](https://github.com/open-rec/openrec/blob/master/docs/releasing.md)
from the target release checkout. Edit the two summaries in `release/highlights.json`
in that repository. Run `python3 scripts/release/organization.py --write` there with
this checkout next to it as `.github`. Review the generated sections in **both**
profiles. Keep historical numbers and screenshots in the [tour](tour.md).

Merge the profiles to this repository's default branch before publishing the
distribution. The release job checks the public branches even when local files
are current. Never put a cross-repository write token in the distribution job.
