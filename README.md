# gmms-scores

Area middle school basketball scores, standings and schedules for the Lafourche, Terrebonne and St. Mary parishes, branded Golden Meadow Lions. Scores are unofficial.

Live: https://damiensaintpierre.github.io/gmms-scores/ (served by GitHub Pages from `main`, root).

## Files
- `index.html`: the viewer. It fetches `scores.json` from this folder on every load (`?v=<time>` cache-buster).
- `scores.json`: public scores data, slimmed to only the fields the viewer reads. Internal notes and sources are not published.
- `logo-176.png`: Golden Meadow Lions Basketball logo.
- `.nojekyll`: serve files as-is.

## Updating scores
Run `/workspace/gmms/scores-viewer/publish-scores.sh` on the box. It slims `/workspace/gmms/scores/export/scores.json`, commits only if something changed, and pushes. GitHub Pages redeploys in about a minute. No Wix republish is needed, because the Wix page only frames this URL.
