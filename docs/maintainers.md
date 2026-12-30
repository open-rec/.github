# Maintain the OpenRec organization pages

The [organization homepage](https://github.com/open-rec) comes from
[profile/README.md](../profile/README.md) on the default branch of `.github`.
The [Chinese profile](../profile/README.zh-CN.md) and the
[distribution quick start](https://github.com/open-rec/openrec#quick-start)
share the same tagged release.

## When features or screens change

- Update both profiles, the [English tour](tour.md), the [Chinese tour](tour.zh-CN.md)
  and the prose around the [deployment diagrams](../profile/architecture.md).
  Check links against the companion checkouts and the public pages. When a path
  changes, link to a stable guide or to the corresponding section of the local
  architecture page. Check the heading anchor as well as the HTTP status.
- Capture the desktop and phone demo with sample data. For the console, check
  Runtime components, retrieval versions, Airflow runs, model training and the
  populated Grafana dashboard. Review every image for private data, local paths
  and credentials. Commit only the selected screenshots under `profile/images/`.
  Keep browser traces and HTTP journals local.
- Use the same relative `images/…` path for the thumbnail and its full-size
  link in each profile. Preview both Markdown files directly from the checkout
  with network access disabled. A self-contained HTML export can hide a stale
  link to the default branch.
- Keep the screenshot version with its caption. Link performance and quality
  claims to the tag that produced them. Keep the tagged quick start usable
  while the source launcher changes.
- Check the shared [issue forms](../.github/ISSUE_TEMPLATE) here. The distribution
  owns the [discussion forms](https://github.com/open-rec/openrec/tree/master/.github/DISCUSSION_TEMPLATE).

## During a release

Follow the [distribution checklist](https://github.com/open-rec/openrec/blob/master/docs/releasing.md).
Run the commands below from the distribution root with the companion repositories
and this `.github` checkout alongside it.

1. Update the distribution version and both summaries in `release/highlights.json`.
   Run `python3 scripts/release/organization.py --write`. It replaces the marked
   release blocks in all three landing pages and copies three deployment charts
   from the Standalone and Cluster guides. Review the surrounding text and images
   separately. Check the distribution with `python3 scripts/release/organization.py --distribution`.
2. Include the profile, both tours, screenshots and diagrams in the matching
   `release/<version>` branch of `.github`. Once the distribution commit is final
   and tagged locally, update the experiments compatibility lock as described in
   the checklist. Run `python3 scripts/release/organization.py` against the local
   checkouts, then `python3 scripts/release/organization.py --remote-release`
   against the published candidate branches before pushing the distribution tag.
3. After the GitHub Release is public, merge the verified branches to their
   default branches. Run `python3 scripts/release/organization.py --remote` from
   the tagged distribution checkout. Open both public profiles and check the
   quick start, release, validation, tour and screenshot links.
