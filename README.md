# owncast for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for owncast 0.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/owncast/owncast
Help / documentation: https://github.com/owncast/owncast
Publisher: fe2131-art

## Package contents

The submitted package (`owncast-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `owncast-fe2131art.lang`, `owncast-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: by default Owncast makes no outbound connections and sends no analytics or telemetry: federation (ActivityPub), the owncast.directory listing and S3 storage are disabled by default. Only if the admin enables them does it contact federated servers, owncast.directory, the configured S3 endpoint or configured webhook URLs. The default welcome page embeds a sample video hosted at assets.owncast.tv / videos.owncast.online, loaded by a visitor's browser until the admin edits that page. There is no fixed or default credential: the upstream defaults (admin password and stream key abc123) are replaced on every start by random values in admin-password.txt and stream-key.txt in the data folder; read those files to log in to /admin and to stream, and edit them (not the admin UI) to change them. Anyone can watch and chat without an account; plain HTTP and RTMP, trusted LAN only, never expose it to the internet without your own HTTPS reverse proxy. RTMP ingest is published on port 1935. Root-start exemption: the container starts as root only to generate the random admin password and stream key files and chown the TOS data folder to the image owncast user, then drops privileges with setpriv and the server itself runs as owncast 101:101

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: by default Owncast makes no outbound connections and sends no analytics or telemetry: federation (ActivityPub), the owncast.directory listing and S3 storage are disabled by default. Only if the admin enables them does it contact federated servers, owncast.directory, the configured S3 endpoint or configured webhook URLs. The default welcome page embeds a sample video hosted at assets.owncast.tv / videos.owncast.online, loaded by a visitor's browser until the admin edits that page. There is no fixed or default credential: the upstream defaults (admin password and stream key abc123) are replaced on every start by random values in admin-password.txt and stream-key.txt in the data folder; read those files to log in to /admin and to stream, and edit them (not the admin UI) to change them. Anyone can watch and chat without an account; plain HTTP and RTMP, trusted LAN only, never expose it to the internet without your own HTTPS reverse proxy. RTMP ingest is published on port 1935.
