# ldproxy for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ldproxy 4.8.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ldproxy/ldproxy
Help / documentation: https://github.com/ldproxy/ldproxy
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MPL-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: ldproxy connects out only to the data sources an administrator configures in the app data folder, for example PostgreSQL/PostGIS databases, OGC WFS or OGC API Features services, tile/style resources and, if auth is configured, an OIDC or user-info identity provider endpoint. Nothing is sent until sources are configured; with an empty data folder it serves an empty API overview. No analytics or telemetry. There is no authentication by default and no default account; plain HTTP, trusted LAN only. The operations dashboard on container port 7081 is not published. Root-start exemption: the container runs as root because the upstream image defines no unprivileged user (no USER in the image config) and its entrypoint starts the JVM as root with no privilege-drop step

## Licence

Upstream licence: MPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: ldproxy connects out only to the data sources an administrator configures in the app data folder, for example PostgreSQL/PostGIS databases, OGC WFS or OGC API Features services, tile/style resources and, if auth is configured, an OIDC or user-info identity provider endpoint. Nothing is sent until sources are configured; with an empty data folder it serves an empty API overview. No analytics or telemetry. There is no authentication by default and no default account; plain HTTP, trusted LAN only. The operations dashboard on container port 7081 is not published.
