# trfs-weekly-dashboard
BFT to TRFS weekly monitoring dashboard

## Publish a shared report

The public viewer is https://mahadirabdulhamid3-dotcom.github.io/trfs-weekly-dashboard/.
It loads `data/history.json` when it opens. The file is public, so do not
publish confidential or personal information.

To publish or update the report:

1. Open the dashboard, upload the Excel workbook, and select **Export history**.
2. Rename the downloaded JSON file to `history.json`.
3. In this repository, replace `data/history.json` and commit the change to `main`.
4. Wait for the GitHub Pages deployment to finish, then reload the dashboard.

Viewers load the published history automatically. New Excel uploads are saved
only in the uploader's browser until the updated history file is published.
