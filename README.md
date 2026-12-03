# Kopf frei

Abend-Journal zum Kopf-Lüften: geführte Fragen oder freies Schreiben, Stimmung, Archiv und Rückblick.

- Eine einzige Datei: `index.html` (kein Build nötig)
- Daten: Supabase-Projekt `kopf-frei` (Tabelle `public.entries`, Row Level Security: jeder sieht nur seine eigenen Einträge)
- Login: E-Mail + Passwort über Supabase Auth
- Hosting: GitHub Pages (Branch `main`, Ordner `/`)

Der Schlüssel in `index.html` ist der öffentliche Publishable Key von Supabase und darf im Code stehen. Geschützt werden die Daten über Login und die Zugriffsregeln in der Datenbank.
