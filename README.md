# Woodstock OS – udgivelser / releases

Her ligger de færdige installere til **Woodstock OS**, Woodstock Robotics' interne
skrivebordsapp. Kildekoden er privat; dette repo indeholder kun de byggede installere, som CI
lægger op automatisk.

## Installér (kun første gang)

1. Åbn den [nyeste udgivelse](https://github.com/Woodstock-Digital/woodstock-os-releases/releases/latest).
2. Hent installeren:
   - **Windows:** filen der ender på `_x64-setup.exe`
   - **macOS:** filen der ender på `_universal.dmg`
3. Installererne er endnu ikke kodesigneret, så første gang vises en advarsel:
   - **Windows:** vælg "Flere oplysninger" → "Kør alligevel".
   - **macOS:** højreklik på appen og vælg Åbn (eller Systemindstillinger → Anonymitet og
     sikkerhed → Åbn alligevel).

## Opdateringer

Woodstock OS opdaterer sig selv. Appen tjekker hver time, henter en ny version i baggrunden og
viser "Genstart og opdatér", når den er klar. Opdateringer er signeret, så appen installerer
kun versioner, der er bygget af vores CI.

Filerne `latest.json`, `*.sig` og `*.tar.gz` i hver udgivelse bruges af opdateringen. Du skal
ikke hente dem selv.

---

## English

This repository holds the built installers for **Woodstock OS**, Woodstock Robotics' internal
desktop app. The source code is private; CI publishes the installers here automatically.

**Install once** from the [latest release](https://github.com/Woodstock-Digital/woodstock-os-releases/releases/latest):
the file ending in `_x64-setup.exe` on Windows or `_universal.dmg` on macOS. The installers
are not code-signed yet: on Windows choose "More info" → "Run anyway"; on macOS right-click the
app and choose Open.

**After that it updates itself.** The app checks every hour, downloads the update in the
background and shows "Restart and update" when it is ready. Updates are signed, so the app only
installs versions built by our CI.

Please do not commit to this repository by hand: releases are created by the Release workflow
in the source repository.
