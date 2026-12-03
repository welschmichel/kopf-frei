# Kopf frei

Abend-Journal zum Kopf-Lüften: geführte Fragen oder freies Schreiben, Stimmung, Archiv, Rückblick und Erinnerungen für später.

- Eine einzige Datei: `index.html` (kein Build nötig)
- Daten: Supabase-Projekt `kopf-frei` (Tabellen `public.entries` und `public.reminders`, Row Level Security: jeder sieht nur seine eigenen Einträge)
- Login: E-Mail + Passwort über Supabase Auth
- Hosting: GitHub Pages (Branch `main`, Ordner `/`)

Der Schlüssel in `index.html` ist der öffentliche Publishable Key von Supabase und darf im Code stehen. Geschützt werden die Daten über Login und die Zugriffsregeln in der Datenbank.
