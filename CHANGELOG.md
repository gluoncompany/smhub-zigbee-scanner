# Changelog

## 1.2.0
- Sign-in with the hub's own account (the same user and password as the hub's panel), checked by the hub's backend; when the hub asks for no sign-in, the app does not either and says so on its page.
- Ready for the hub's **Apps > Community** list (smhub-services 2.2.2 or later): packaged with `tools/apps.py` of smhub-community-apps, released by a GitHub workflow, with an icon, a Spanish description and the hubs it is for.
- The service no longer turns "Start with the hub" on by itself at every install; after an update it runs again only if it ran before.
- `build.py`, `install-root.sh` and the local opkg feed are gone: install from the Community list or with `opkg install` of the release file.
- Only for hubs with a Silicon Labs radio (`requires: silabs_radio`).

## 1.1.0
- Spanish / English UI with language selector (browser language by default).
- The server now returns message codes instead of Spanish text; translations live in the UI.

## 1.0.0
- First release: active scan for Zigbee networks, energy per channel, channel ranking, SMHUB panel integration.
