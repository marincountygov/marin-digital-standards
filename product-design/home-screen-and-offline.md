# Home screen and offline

Every MarinOS app can be added to a phone's, tablet's or computer's home screen. It opens in its own window, with its own icon and name. Each app picks how much of it works with no connection.

## Requirements

- **The App Shell does it.** An app turns it on with `pwa:` in `marin.yml`. It never has its own worker, manifest or icons, and never copies another app's.
- **The offline mode is picked in the spec**, with the owner, and written in `SPEC.md`:
  - `none`: can be added to a home screen, always needs a connection. For live answers, like chat.
  - `shell`: the pages open offline, and a notice says what needs a connection. For apps that show data from elsewhere.
  - `full`: the app and its own data open offline after one visit while connected. For tools that work on the device, and for field or emergency use.
- **Offline never gets in the way.** The newest copy comes from the network first; a saved copy is used only when the network fails or is slow. Live data, outside services, analytics and unsaved work are never held back by a saved copy.
- **Some things are never saved:** anything from another site, anything that is not a plain read (GET), answers marked `no-store` or private, sign-ins, chat or AI answers, and analytics.
- **Private data is not saved for offline use.** A password screen does not protect a copy saved on the device.
- **Every page has a way back** without browser buttons: the header's link to the app's home.
- **Updates never lose work.** A new version waits, and the app offers "Update now". It never reloads a page with unsaved work.
- **Messages are announced.** The offline, back-online and update messages use the page's status area, so screen readers say them. They meet WCAG 2.2 AA in light and dark: keyboard reachable, 24px targets.
- **Apps on one domain stay apart.** Each app's saved copy is under its own folder and name, so one app never reads or removes another's.
- **It is checked.** `scripts/check.sh` runs `audit-pwa.py`, and the browser checks run the shared install and offline test. Test offline on the devices people will use.

## Where it is built

The worker, the manifest, the icons and the messages are in `marin-app-shell` (`docs/integration.md`, "Install, offline and updates"). New apps start with it from `marin-app-template`; the `marin-new-project` and `marin-app-builder` skills say when to turn it on.
