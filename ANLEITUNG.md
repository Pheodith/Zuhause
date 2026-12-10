# Unser Zuhause – Einrichtung

Die App funktioniert genauso wie euer Finanzplaner: Sie liegt auf **GitHub Pages**, ihr meldet euch mit **Microsoft** an, und die Daten liegen in einer gemeinsamen Datei auf deinem **OneDrive** (`Haushaltsboard/haushalt.json`). Ohne Anmeldung läuft die App nur lokal auf dem Gerät.

## 1. Auf GitHub Pages stellen
1. Lege auf GitHub ein neues Repository an, zum Beispiel `zuhause`.
2. Lade diese Dateien hoch: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png` und `icon-512.png`.
3. Gehe zu **Settings → Pages → Branch: main / (root) → Save**.
4. Kurz darauf ist die App unter `https://DEIN-NAME.github.io/zuhause/` erreichbar.

## 2. Microsoft-Anmeldung freischalten
Du kannst dafür die **App-Registrierung vom Finanzplaner** verwenden:
1. Öffne portal.azure.com und gehe zu **App-Registrierungen**. Wähle dort deine Finanzplaner-App aus.
2. Unter **Authentifizierung → Single-Page-Anwendung** fügst du die neue URL als Umleitungs-URI hinzu, und zwar genau so, mit Schrägstrich am Ende: `https://DEIN-NAME.github.io/zuhause/`
3. Unter **API-Berechtigungen → Microsoft Graph → Delegiert** fügst du diese Berechtigungen hinzu:
   `Files.ReadWrite.All`, `Calendars.Read`, `User.Read` und `offline_access`
4. Kopiere die **Anwendungs-ID (Client-ID)** von der Übersichtsseite.

## 3. Einrichtung bei dir (Coralie)
1. Öffne die App und wähle bei „Ich bin“ **Person 1**. Dort kannst du auch den Namen deines Partners eintragen.
2. Gehe zu ⚙︎ → **Client-ID** einfügen → **Mit Microsoft anmelden**.
3. Tippe auf **Neue gemeinsame Datei anlegen**.
4. Tippe auf **Partner:in einladen** und gib die E-Mail-Adresse seines Microsoft-Kontos ein. Er bekommt dann eine Einladungs-Mail.

## 4. Einrichtung bei deinem Partner
1. Er öffnet dieselbe URL und wählt bei „Ich bin“ **Person 2**.
2. Dann geht er zu ⚙︎ → dieselbe **Client-ID** einfügen → **Mit Microsoft anmelden**.
3. Er tippt auf **Mit Einladungslink verbinden** und fügt den Link aus der Einladungs-Mail ein. Das ist der Link hinter „Öffnen“.

Danach synchronisiert die App alle 30 Sekunden, beim Öffnen und nach jeder Änderung. Wenn ihr beide gleichzeitig etwas ändert, gehen keine Einträge verloren, denn die App führt die Änderungen automatisch zusammen.

## 5. Kalender einspeisen
- **Outlook / Microsoft-Kalender:** Tippe auf ⚙︎ → **Outlook-Kalender einspeisen**. Danach aktualisiert sich der Kalender automatisch alle 30 Minuten.
- **Google-Kalender und iPhone-Kalender:** Diese fügst du unter ⚙︎ → **Kalender-Abos → ＋ Kalender-Abo hinzufügen** per Link hinzu. Die Termine aktualisieren sich dann alle 30 Minuten von selbst, und ihr seht sie beide.
  **Voraussetzung:** Unter ⚙︎ → **Abruf-Dienst** muss der eigene Cloudflare-Dienst aus Abschnitt 7 eingetragen sein. So laufen eure privaten Kalender-Links nicht über fremde Server.
  - **Google:** Öffne calendar.google.com **am Computer** → ⚙︎ **Einstellungen** → links unter „Einstellungen für meine Kalender“ den Kalender anklicken → **Kalender integrieren** → **„Privatadresse im iCal-Format“** kopieren. Diese Adresse gibt dir Google nur am Computer, nicht in der Handy-App.
  - **iPhone deines Partners (iCloud):** Er öffnet die Kalender-App → tippt unten auf **Kalender** → tippt auf ⓘ neben seinem Kalender → schaltet **„Öffentlicher Kalender“** ein → **„Link teilen…“ → „Kopieren“**. Den Link schickt er dir oder fügt ihn selbst in der App ein. Das funktioniert nur mit iCloud-Kalendern, nicht mit Kalendern „Auf meinem iPhone“. Wenn sein iPhone einen Google- oder Outlook-Kalender anzeigt, nehmt ihr stattdessen den Weg für Google oder Outlook.
  - **Gut zu wissen:** Wer den Link hat, kann den Kalender lesen. Teilt ihn also nicht weiter. Bei Google kannst du die Privatadresse jederzeit zurücksetzen. Beim iPhone schaltet dein Partner „Öffentlicher Kalender“ einfach wieder aus.
- **Gemeinsame Termine** legt ihr direkt im Kalender mit **＋** an.

## 6. Auf den Homescreen legen
- **iPhone:** In Safari auf **Teilen → Zum Home-Bildschirm** tippen.
- **Android:** In Chrome über das Menü **⋮ → App installieren** wählen.

Die App funktioniert auch offline. Änderungen werden synchronisiert, sobald wieder Internet da ist.

## 7. Rezepte aus Links speichern & Abruf-Dienst
Tippe unter **Rezepte → 🔗 Link** und füge den Link zu einem Rezept ein. Die App liest Name, Portionen, Dauer, Stichworte, Zutaten und Zubereitung automatisch aus und speichert das Rezept. Das klappt mit den meisten Rezeptseiten, zum Beispiel Chefkoch, Lecker, Kitchen Stories, EatSmarter und vielen Foodblogs. Diese Seiten hinterlegen ihre Rezepte in einem Standardformat. Bei Instagram, TikTok und Pinterest funktioniert es nicht.

**Android:** Wenn die App auf dem Homescreen installiert ist, erscheint „Zuhause“ im **Teilen**-Menü. Du kannst einen Rezeptlink dann direkt aus dem Browser oder der Chefkoch-App teilen.

**Wie der Abruf funktioniert:** Ein Browser darf fremde Webseiten nicht direkt auslesen. Deshalb holt ein kleiner Abruf-Dienst die Seite. Ohne Einstellung nutzt die App öffentliche, kostenlose Dienste. Über sie läuft nur der Rezeptlink, nicht eure Daten. Diese Dienste sind aber manchmal langsam oder nicht erreichbar.

**Eigener Dienst bei Cloudflare (kostenlos, ca. 5 Minuten).** Für Rezepte ist er empfohlen, für Kalender-Abos ist er nötig.
1. Erstelle ein kostenloses Konto auf dash.cloudflare.com. Gehe zu **Workers & Pages → Erstellen → Worker** und nenne ihn zum Beispiel `rezepte`.
2. Klicke auf **Code bearbeiten**, ersetze den Code durch den Code unten und klicke auf **Bereitstellen**.
3. Trage in der App unter ⚙︎ → **Abruf-Dienst** Folgendes ein: `https://rezepte.DEIN-NAME.workers.dev/?url={url}`

```js
const ERLAUBT = "https://DEIN-NAME.github.io";   // ohne Schrägstrich am Ende!

export default {
  async fetch(request) {
    const cors = { "Access-Control-Allow-Origin": ERLAUBT, "Content-Type": "text/plain; charset=utf-8" };
    try {
      const target = new URL(request.url).searchParams.get("url");
      if (!target || !/^https?:\/\//.test(target)) return new Response("url fehlt", { status: 400, headers: cors });
      const res = await fetch(target, { headers: { "User-Agent": "Mozilla/5.0 (Rezept-Import)", "Accept-Language": "de-DE,de" }, redirect: "follow" });
      return new Response(await res.text(), { status: res.status, headers: cors });
    } catch (e) {
      return new Response("Fehler: " + e.message, { status: 502, headers: cors });
    }
  }
};
```
Ersetze `DEIN-NAME` in der ersten Zeile durch deinen GitHub-Namen, also genau die Adresse, unter der eure App läuft, aber nur bis `.io`, ohne `/zuhause/`. Dann kann nur eure App den Dienst nutzen.

**Test:** Öffne `https://rezepte.DEIN-NAME.workers.dev/?url=https://www.chefkoch.de` im Browser. Wenn viel Text erscheint, läuft der Dienst.

## Was die App kann
- **Routinen:** Hier sind die Routinen aus deinem Kalender schon voreingetragen (täglich bis jährlich). Ihr könnt sie abhaken, für jede Routine das ganze Jahr ansehen und Erledigtes nachtragen. Ihr seht, wer zuständig ist, wer es zuletzt erledigt hat und was überfällig ist.
- **Einkauf:** Du kannst mehrere Artikel auf einmal eintragen („Milch, Eier, Brot“). Die App ordnet sie automatisch Kategorien zu. Abgehakte Artikel landen „im Wagen“.
- **Kalender:** Es gibt eine Monatsansicht und darunter die nächsten 14 Tage. Die Farben zeigen, um wessen Termin es sich handelt.
- **To-dos:** Ihr könnt Zuständigkeit, Fälligkeitsdatum, Priorität (★) und eine Notiz angeben. Die Aufgaben sind nach Überfällig, Heute, Demnächst und Ohne Datum sortiert.
- **Rezepte:** Hier sammelt ihr eure Lieblingsrezepte, mit Zutaten (eine pro Zeile, Menge zuerst), Zubereitung, Stichworten und Favoriten-Stern. Mit **🔗 Link** speichert ihr Rezepte direkt aus dem Internet. Ihr könnt nach Rezepten und Zutaten suchen und die Portionen anpassen. Die Mengen rechnen sich dabei automatisch mit. Dann wählt ihr die Zutaten aus, die fehlen, und tippt auf **„… auf die Einkaufsliste“**. Zutaten, die schon auf der Liste stehen, werden nicht doppelt eingetragen.
- **Backup:** Unter ⚙︎ → Daten kannst du ein Backup als JSON-Datei herunterladen und wieder einspielen.
