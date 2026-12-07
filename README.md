# TickTrack

Aplikace pro záznam klíšťat. Připomene kontrolu po 1, 3 a 6 týdnech v 9:00 ráno.

- `www/` – celá aplikace (HTML, CSS, JS, písmo, ikony)
- `ios/` – hotový Xcode projekt (Capacitor 9, Swift Package Manager, bez CocoaPods)
- `resources/icon.png` – ikona 1024×1024

Data zůstávají jen v telefonu. Nic se nikam neposílá.

## Instalace na vlastní iPhone (Mac + Xcode)

Potřebujete: Mac, Xcode z App Store, Node.js 24+, Apple ID a iPhone s kabelem.

1. Rozbalte složku a otevřete v ní Terminál.
2. `npm install`
3. `npx cap sync ios`
4. `npx cap open ios` (otevře Xcode)
5. V Xcode klikněte vlevo na **App** → záložka **Signing & Capabilities** →
   **Team**: zvolte své Apple ID (Add Account…). Pokud Xcode hlásí obsazený
   Bundle Identifier, změňte `cz.ticktrack.app` na něco svého, např. `cz.vasejmeno.ticktrack`.
6. Připojte iPhone kabelem, nahoře vyberte svůj telefon a stiskněte ▶︎ (Run).
7. Na iPhonu poprvé: **Nastavení → Soukromí a zabezpečení → Režim vývojáře** zapnout
   (telefon se restartuje), pak **Nastavení → Obecné → Správa VPN a zařízení** →
   důvěřovat svému Apple ID.

Se zdarma Apple ID aplikace přestane po 7 dnech fungovat a stačí ji znovu
nainstalovat z Xcode (data zůstanou). S placeným Apple Developer Program
(99 USD/rok) vydrží rok a jde distribuovat přes TestFlight.

## Úpravy

Měňte jen soubory ve `www/`, potom spusťte `npx cap sync ios` a znovu ▶︎ v Xcode.

## Webová verze (bez Macu)

Složku `www/` lze nahrát na libovolný HTTPS hosting (např. Netlify Drop) a v Safari
dát **Sdílet → Přidat na plochu**. Funguje offline, ale iOS webovým aplikacím
neumožňuje naplánovat upozornění dopředu. Připomenutí tedy umí jen nativní verze.

Aplikace nenahrazuje lékaře.
