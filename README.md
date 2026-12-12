# chronoframe for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for chronoframe 1.3.1,
packaged unmodified from the official upstream Docker image.
Official site: https://docs.chronoframe.art/
Help / documentation: https://github.com/HoshinoSuzumi/chronoframe
Source repository: https://github.com/fe2131-art/tos-chronoframe
Publisher: fe2131-art

## Package contents

The submitted package (`chronoframe-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `chronoframe-fe2131art.lang`, `chronoframe-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-chronoframe#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-chronoframe (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: S3, OpenList, CDN, GitHub OAuth, custom analytics scripts and Matomo are disabled or empty by default and this package configures none of them; they only connect if the administrator configures them in the dashboard, and then photos or login data go to the chosen service. Map tiles load only after a MapTiler or Mapbox token or custom style is added, and the visitor browser then contacts that map provider. One external connection is on by default: GPS coordinates from uploaded photos are sent to the public OpenStreetMap Nominatim service for reverse geocoding unless the administrator changes the provider, enables auto-erase-location or removes GPS data. No telemetry is sent. The database, settings, generated secrets, logs and local photos stay in the app data folder. Root-start exemption: the upstream scratch image has no shell, no /etc/passwd and no non-root user, so the container starts as root only so the Node wrapper can create the storage folder and fix app data ownership; it then drops to uid/gid 1000 before the server serves requests.

## Licence

Upstream licence: AGPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: S3, OpenList, CDN, GitHub OAuth, custom analytics scripts and Matomo are disabled or empty by default and this package configures none of them; they only connect if the administrator configures them in the dashboard, and then photos or login data go to the chosen service. Map tiles load only after a MapTiler or Mapbox token or custom style is added, and the visitor browser then contacts that map provider. One external connection is on by default: GPS coordinates from uploaded photos are sent to the public OpenStreetMap Nominatim service for reverse geocoding unless the administrator changes the provider, enables auto-erase-location or removes GPS data. No telemetry is sent. The database, settings, generated secrets, logs and local photos stay in the app data folder.
