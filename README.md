# flexget for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for flexget 3.22.25,
packaged unmodified from the official upstream Docker image.
Official site: https://flexget.com
Help / documentation: https://github.com/Flexget/Flexget
Source repository: https://github.com/fe2131-art/tos-flexget
Publisher: fe2131-art

## Package contents

The submitted package (`flexget-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `flexget-fe2131art.lang`, `flexget-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-flexget#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-flexget (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry or analytics. The app contacts only the RSS feeds, download clients and notification services you configure in your tasks. The Web UI fetches the latest version from pypi.org only when you open the version page; the optional version_checker task plugin is off by default. The Web UI loads an icon font reference from fonts.googleapis.com (seen in the GET / response). It runs as a non-root user (1000:1000). There is no fixed default password: the first start generates a random Web UI password, prints it once in the container log and saves it to /config/.webui_password (mode 600). If the app data folder is not writable, the app falls back to a temporary live folder (/tmp/flexget-live) and settings there do not survive a container recreation. Only the web UI port is published (19701). The web UI is plain HTTP; keep the port on a trusted LAN only.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry or analytics. The app contacts only the RSS feeds, download clients and notification services you configure in your tasks. The Web UI fetches the latest version from pypi.org only when you open the version page; the optional version_checker task plugin is off by default. The Web UI loads an icon font reference from fonts.googleapis.com (seen in the GET / response). It runs as a non-root user (1000:1000). There is no fixed default password: the first start generates a random Web UI password, prints it once in the container log and saves it to /config/.webui_password (mode 600). If the app data folder is not writable, the app falls back to a temporary live folder (/tmp/flexget-live) and settings there do not survive a container recreation. Only the web UI port is published (19701). The web UI is plain HTTP; keep the port on a trusted LAN only.
