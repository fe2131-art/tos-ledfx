# ledfx for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ledfx 2.2.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/LedFx/LedFx
Help / documentation: https://docs.ledfx.app/en/stable
Source repository: https://github.com/fe2131-art/tos-ledfx
Publisher: fe2131-art

## Package contents

The submitted package (`ledfx-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ledfx-fe2131art.lang`, `ledfx-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ledfx#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ledfx (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: LedFx is started with upstream's --offline switch, so the Sentry crash logger and automatic update checks are disabled and the container sends nothing to the internet by itself. It only talks to the LED devices you add on your LAN (for example WLED, E1.31, DDP, Art-Net, LIFX, Nanoleaf or Hue devices at the addresses you enter; automatic WLED discovery uses mDNS multicast, which does not cross the container network, so add devices manually by LAN IP), and, only if you configure them, optional integrations such as Spotify or now-playing album art (MusicBrainz) and image URLs you paste, which are fetched and cached. There is no authentication and the HTTP is unencrypted, so keep it on your trusted LAN only; anyone who can reach the port can fully control LedFx and the devices it drives.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: LedFx is started with upstream's --offline switch, so the Sentry crash logger and automatic update checks are disabled and the container sends nothing to the internet by itself. It only talks to the LED devices you add on your LAN (for example WLED, E1.31, DDP, Art-Net, LIFX, Nanoleaf or Hue devices at the addresses you enter; automatic WLED discovery uses mDNS multicast, which does not cross the container network, so add devices manually by LAN IP), and, only if you configure them, optional integrations such as Spotify or now-playing album art (MusicBrainz) and image URLs you paste, which are fetched and cached. There is no authentication and the HTTP is unencrypted, so keep it on your trusted LAN only; anyone who can reach the port can fully control LedFx and the devices it drives.
