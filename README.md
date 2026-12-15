# ldproxy for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ldproxy 4.8.3-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ldproxy/ldproxy
Help / documentation: https://github.com/ldproxy/ldproxy
Source repository: https://github.com/fe2131-art/tos-ldproxy
Publisher: fe2131-art

## Package contents

The submitted package (`ldproxy-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ldproxy-fe2131art.lang`, `ldproxy-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ldproxy#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ldproxy (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: ldproxy connects out only to the data sources an administrator configures in the app data folder, for example PostgreSQL/PostGIS databases, OGC WFS or OGC API Features services, tile/style resources and, if auth is configured, an OIDC or user-info identity provider endpoint. Nothing is sent until sources are configured; with an empty data folder it serves an empty API overview. No analytics or telemetry. There is no authentication by default and no default account; plain HTTP, trusted LAN only. The operations dashboard on container port 7081 is not published.

## Licence

Upstream licence: MPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: ldproxy connects out only to the data sources an administrator configures in the app data folder, for example PostgreSQL/PostGIS databases, OGC WFS or OGC API Features services, tile/style resources and, if auth is configured, an OIDC or user-info identity provider endpoint. Nothing is sent until sources are configured; with an empty data folder it serves an empty API overview. No analytics or telemetry. There is no authentication by default and no default account; plain HTTP, trusted LAN only. The operations dashboard on container port 7081 is not published.
