# Sturmwurf Island – eigene Webseite mit Google-Anmeldung

Diese Fassung des Spiels läuft **ohne Claude**. Man meldet sich mit **Google** an,
der Spielstand wird online gespeichert (auf jedem Gerät derselbe), Freunde-Angriffe
funktionieren mit allen, die sich angemeldet haben, und am Handy lässt sich das
Spiel **wie eine App installieren**.

Du brauchst zwei kostenlose Dinge:
- **Firebase** (von Google) – für die Google-Anmeldung und die Spielstände
- **GitHub Pages** – damit die Webseite im Internet erreichbar ist

Dauer: ca. 15 Minuten, am besten am PC.

---

## Teil 1: Firebase einrichten

1. Öffne https://console.firebase.google.com und melde dich mit deinem Google-Konto an.
2. **Projekt hinzufügen** → Name z. B. `sturmwurf-island` → Google Analytics kannst du ausschalten → **Projekt erstellen**.

### Google-Anmeldung einschalten
3. Links im Menü: **Build → Authentication** → **Jetzt starten**.
4. Reiter **Sign-in method** → **Google** → **Aktivieren**, eine Support-E-Mail auswählen → **Speichern**.

### Datenbank für die Spielstände
5. Links: **Build → Firestore Database** → **Datenbank erstellen**.
6. Standort: **europe-west3 (Frankfurt)** → **Im Produktionsmodus starten** → **Erstellen**.
7. Oben den Reiter **Regeln** öffnen, alles darin löschen und den kompletten Inhalt
   der Datei **`firestore.rules`** hineinkopieren → **Veröffentlichen**.
   (Die Regeln sorgen dafür, dass jeder nur seinen eigenen Spielstand ändern kann.)

### Zugangsdaten holen
8. Oben links auf das **Zahnrad → Projekteinstellungen**.
9. Ganz unten bei **Meine Apps** auf das Symbol **`</>`** (Web) klicken.
10. App-Name z. B. `Sturmwurf Web` → **App registrieren** (Firebase Hosting nicht ankreuzen).
11. Es erscheint ein Code mit `const firebaseConfig = { apiKey: "...", ... }`.
12. Öffne die Datei **`firebase-config.js`** und ersetze jedes `HIER_EINFUEGEN`
    durch den passenden Wert aus Firebase (`apiKey`, `authDomain`, `projectId`,
    `storageBucket`, `messagingSenderId`, `appId`). Speichern.

Diese Werte sind nicht geheim – sie dürfen öffentlich auf der Webseite stehen.
Geschützt wird alles durch die Regeln aus Schritt 7.

---

## Teil 2: Webseite auf GitHub Pages

1. Auf https://github.com ein **neues Repository** anlegen, z. B. `sturmwurf-island`.
   **Wichtig: „Public“ wählen** – GitHub Pages ist für private Repositories nur im
   kostenpflichtigen Tarif verfügbar.
2. Im neuen Repository: **Add file → Upload files** → **alle Dateien aus diesem Ordner**
   hineinziehen (`index.html`, `firebase-config.js`, `manifest.webmanifest`, `sw.js`,
   `icon-192.png`, `icon-512.png`, `firestore.rules`, `.nojekyll`, `ANLEITUNG.md`)
   → **Commit changes**.
3. Im Repository: **Settings → Pages** → bei *Source* **Deploy from a branch**,
   Branch **main** und Ordner **/(root)** → **Save**.
4. Nach 1–2 Minuten steht oben die Adresse deiner Seite, z. B.
   `https://jradloff115-sketch.github.io/sturmwurf-island/`

### Domain bei Firebase freigeben
5. Zurück in Firebase: **Authentication → Einstellungen → Autorisierte Domains**
   → **Domain hinzufügen** → `jradloff115-sketch.github.io` → **Hinzufügen**.
   (Ohne diesen Schritt klappt die Google-Anmeldung nicht.)

---

## Teil 3: Am Handy spielen und als App installieren

1. Die Adresse aus Teil 2, Schritt 4 am Android-Handy in **Chrome** öffnen.
2. **Mit Google anmelden** antippen.
3. Chrome-Menü (drei Punkte) → **App installieren** bzw. **Zum Startbildschirm hinzufügen**.
4. Fertig – Sturmwurf Island hat jetzt ein eigenes App-Icon und startet im Vollbild.

Schick die Adresse an deine Freunde: Sobald sie sich angemeldet und einmal gespielt
haben, tauchen sie bei dir auf den Freunde-Angriff-Feldern auf.

---

## Spiel aktualisieren

Neue `index.html` im Repository hochladen (gleicher Dateiname, alte ersetzen).
Nach ein paar Minuten haben alle die neue Version – der Spielstand bleibt erhalten.

## Kosten

Firebase (Spark-Tarif) und GitHub Pages sind für ein Spiel mit Freunden kostenlos.
Firebase verlangt dafür keine Kreditkarte.
