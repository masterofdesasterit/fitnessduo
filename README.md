# FitDuo – Installation auf Infomaniak

Trainings-, Ernährungs- und Einkaufs-App für Samuel & Mimi.
Kein Build, keine Datenbank, keine externen Dienste – reines HTML/CSS/JS mit einem kleinen PHP-Backend.

---

## 1. Hochladen

Per FTP (FileZilla oder Infomaniak Manager → Web-FTP) den **kompletten Inhalt** dieses Ordners
in das Web-Verzeichnis kopieren, z.B.:

```
/web/fit/          ← oder direkt /web/ wenn die App die ganze Domain sein soll
├── index.html
├── manifest.json
├── icon.svg
├── .htaccess
├── api/
│   └── api.php
├── css/
│   └── style.css
├── data/
│   └── .htaccess          ← wichtig, schützt eure Daten
└── js/
    ├── data.js
    ├── core.js
    ├── view-train.js
    ├── view-food.js
    ├── view-body.js
    ├── view-shop.js
    └── app.js
```

**Wichtig:** `.htaccess` beginnt mit einem Punkt. In FileZilla unter
*Server → Versteckte Dateien anzeigen* aktivieren, sonst wird sie nicht mit hochgeladen.

## 2. Schreibrechte setzen

Der Ordner `data/` muss beschreibbar sein – dort landen alle Einträge.

Im FTP-Programm auf `data/` rechtsklicken → *Dateiberechtigungen* → **755** eintragen.
Falls das nicht reicht: **775**.

## 3. Testen

1. `https://eure-domain.ch/fit/api/api.php?a=ping` aufrufen.
   Erwartete Antwort: `{"ok":true,"version":"1.0.0","php":"8.x","writable":true}`
   Steht dort `"writable":false`, stimmen die Rechte aus Schritt 2 noch nicht.
2. `https://eure-domain.ch/fit/` aufrufen → die Profilauswahl erscheint.

## 4. Erster Start

Beim ersten Login legt jede Person ihren eigenen PIN fest (mindestens 4 Zeichen).
Danach wird dieser PIN abgefragt. Er wird als Hash gespeichert, nie im Klartext.

**Auf dem Handy installieren:** Seite im Browser öffnen →
iPhone: *Teilen → Zum Home-Bildschirm*, Android: *Menü → App installieren*.
Danach startet sie wie eine normale App im Vollbild.

> **Nach einem Update auf dem iPhone:** iOS merkt sich Symbol und Darstellung beim
> Anlegen des Home-Bildschirm-Symbols und aktualisiert beides später nicht mehr.
> Wenn sich Icon oder Layout geändert haben, muss das alte Symbol gelöscht und die
> App über Safari neu hinzugefügt werden. Ein blosses Neuladen genügt nicht.

---

## Was die App kann

| Bereich | Funktionen |
|---|---|
| **Start** | Tagesüberblick: Kalorien, Protein, Wasser, nächstes Training, Gewichtstrend, Stand des Partners |
| **Training** | Geführte Einheit Satz für Satz, Anleitung je Übung, automatischer Pausentimer, Gewichtsvorschlag nach der Progressionsregel, Übungstausch, vergangene Einheiten nachtragen, Verlauf, Bestwerte, Cardio & Schritte |
| **Essen** | 180 Lebensmittel in 11 Kategorien (inkl. Auswärts-Essen und Schweizer Klassikern), Suche und „Zuletzt verwendet", eigene Lebensmittel, Mahlzeiten-Vorlagen aus dem Plan, Menge nachträglich korrigierbar, Ziel je Mahlzeit, Wasser, 7-Tage-Verlauf |
| **Gewicht** | Tägliches Wiegen, 7-Tage-Durchschnitt (der einzige Wert, der zählt), Zielfortschritt, Umfänge, automatischer Hinweis bei 2 Wochen Stillstand |
| **Einkauf** | Gemeinsame Liste, Standardliste für die Woche (2 Personen), Kategorien in Ladenreihenfolge, Preisschätzung, abhaken |
| **Ausgaben** | Gemeinsame Erfassung, Budget pro Kategorie, Monatsverlauf, Abrechnung wer wem was schuldet |
| **Plan** | Kompletter Trainingsplan, Zeitplan über 32 Wochen, die Grundregeln |

Einkauf und Ausgaben sind **gemeinsam** – beide sehen und bearbeiten dieselbe Liste.
Training, Ernährung und Gewicht sind **pro Profil getrennt**.

## Offline

Alle Eingaben werden sofort lokal gespeichert. Ist im Gym kein Empfang, wandern die
Änderungen in eine Warteschlange und gehen automatisch raus, sobald wieder Verbindung besteht.
Oben im Kopfbereich steht dann, wie viele Änderungen noch offen sind.

Ein laufendes Training überlebt auch das Schliessen des Browsers – es kann jederzeit
fortgesetzt werden.

## Backup

Alle Daten liegen als lesbare JSON-Dateien in `data/`.
Ein Backup ist eine Kopie dieses Ordners per FTP.
Zusätzlich: *Mehr → Alle Daten als JSON sichern* lädt alles als eine Datei herunter.

## Anpassen

- **Zielwerte** (Kalorien, Makros, Zielgewicht, Schritte): in der App unter *Mehr → Profil & Ziele*.
- **Übungen und Pläne**: `js/data.js`, Abschnitte `EXERCISES` und `PLANS`.
- **Lebensmittel**: `js/data.js`, Abschnitt `FOODS` (Werte pro 100 g).
- **Einkaufsvorlage und Preise**: `js/data.js`, Abschnitt `SHOP_TEMPLATE`.

Nach dem Ändern die betroffene Datei erneut hochladen und im Browser einmal neu laden.

## Sicherheit

- Kein Zugriff auf `data/` aus dem Browser (`.htaccess`).
- PINs sind gehasht (`password_hash`), Sessions laufen über HttpOnly-Cookies.
- Nach 8 falschen PIN-Eingaben ist das Profil 15 Minuten gesperrt; jeder Fehlversuch
  wird zusätzlich verzögert. Damit lässt sich ein vierstelliger PIN nicht durchprobieren.
- Die App ist nur so privat wie ihre URL – wer sie kennt, sieht die Profilauswahl,
  kommt ohne PIN aber nicht an die Daten.
- Empfehlung: im Infomaniak Manager HTTPS erzwingen.

## Wenn etwas nicht geht

| Symptom | Ursache |
|---|---|
| „Verbindung zum Server fehlgeschlagen" | PHP nicht aktiv oder `api/` fehlt. `api/api.php?a=ping` direkt aufrufen. |
| „Der Ordner /data ist nicht beschreibbar" | Rechte auf 755/775 setzen (Schritt 2). |
| Weisse Seite | Browser-Konsole öffnen (F12). Meist fehlt eine der JS-Dateien. |
| Änderungen erscheinen beim anderen nicht | Beide Geräte einmal neu laden – abgeglichen wird beim Öffnen der App. |
