# sparkybudget for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for sparkybudget v.21-2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/CodeWithCJ/SparkyBudget
Help / documentation: https://github.com/CodeWithCJ/SparkyBudget
Source repository: https://github.com/fe2131-art/tos-sparkybudget
Publisher: fe2131-art

## Package contents

The submitted package (`sparkybudget-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `sparkybudget-fe2131art.lang`, `sparkybudget-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-sparkybudget#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-sparkybudget (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default (no SimpleFin token configured) the SparkyBudget server contacts no external service and makes no telemetry or update-check calls; bank sync is off. If you configure SimpleFin bank sync, the server claims an access URL by POSTing your SimpleFin setup token (base64-decoded) to the SimpleFin claim URL, then GETs {access-url}/accounts?start-date=<10 days ago>&pending=1 from the SimpleFin Bridge every 4 hours (scheduler) and on manual sync, and stores the returned accounts and transactions in the local SQLite database; the access URL is saved as /private/access_url.txt. No financial data leaves the NAS unless you enable that sync. When a page renders, the visitor's browser loads JavaScript and style sheets from cdn.jsdelivr.net, cdnjs.cloudflare.com, cdn.datatables.net, code.jquery.com, maxcdn.bootstrapcdn.com, d3js.org and Google Fonts, sending no budget data. Login is required: the first start generates a random username, password and session secret, saved as credentials.txt in the app data folder (mode 600); the documented default Sparky/Sparky is never used. If the TOS data folder is not writable by user 1000, the app starts from a temporary folder inside the container (/tmp/sparky-live) so it still runs; data there does not survive an app upgrade -- make the data folder writable by user 1000 for persistent storage. The connection is plain HTTP on port 19458, so keep port 19458 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the SparkyBudget project (CodeWithCJ).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default (no SimpleFin token configured) the SparkyBudget server contacts no external service and makes no telemetry or update-check calls; bank sync is off. If you configure SimpleFin bank sync, the server claims an access URL by POSTing your SimpleFin setup token (base64-decoded) to the SimpleFin claim URL, then GETs {access-url}/accounts?start-date=<10 days ago>&pending=1 from the SimpleFin Bridge every 4 hours (scheduler) and on manual sync, and stores the returned accounts and transactions in the local SQLite database; the access URL is saved as /private/access_url.txt. No financial data leaves the NAS unless you enable that sync. When a page renders, the visitor's browser loads JavaScript and style sheets from cdn.jsdelivr.net, cdnjs.cloudflare.com, cdn.datatables.net, code.jquery.com, maxcdn.bootstrapcdn.com, d3js.org and Google Fonts, sending no budget data. Login is required: the first start generates a random username, password and session secret, saved as credentials.txt in the app data folder (mode 600); the documented default Sparky/Sparky is never used. If the TOS data folder is not writable by user 1000, the app starts from a temporary folder inside the container (/tmp/sparky-live) so it still runs; data there does not survive an app upgrade -- make the data folder writable by user 1000 for persistent storage. The connection is plain HTTP on port 19458, so keep port 19458 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the SparkyBudget project (CodeWithCJ).
