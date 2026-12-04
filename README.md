# DEVUnion Banner Control Center

Interne Verwaltungsoberfläche für die DEVUnion-Attribution auf Kunden-Websites.

## Funktionen

- Geschützter Admin-Bereich mit serverseitiger Passwortprüfung über die DEVUnion-Supabase-Edge-Function.
- Registrierung und Deaktivierung von Kunden-Websites.
- Zwei getrennte HTML-Einbindungen pro Website: Banner und Footer.
- Das Banner lädt `banner.js` bei jedem Seitenaufruf direkt aus dem aktuellen `main`-Branch von `DEVUnion-by-Adam/devunion-banner`, mit Cache-Busting. Neue Banner-Versionen werden dadurch ohne Änderung am Kundencode übernommen.
- Beim Öffnen des Dashboards wird jede aktive Kunden-Website erneut geprüft.
- Die Prüfung sucht nach den eindeutigen DEVUnion-Markierungen im öffentlich abrufbaren HTML-Quelltext.

## Infrastruktur

- Frontend: GitHub Pages
- Backend: Supabase-Projekt `DEVUnion`
- Edge Function: `banner-admin`
- Daten: `public.banner_sites`, `public.banner_admin_config`, `public.banner_admin_sessions`, `public.banner_admin_attempts`

## GitHub Pages aktivieren

Im Repository unter **Settings → Pages** als Quelle **Deploy from a branch** auswählen, Branch `main`, Ordner `/ (root)`. Danach wird die Verwaltung unter der GitHub-Pages-Adresse des Repositories erreichbar.

## Sicherheit

Das Passwort und der Session-Token werden nicht im Frontend gespeichert. Das Passwort liegt nur als PBKDF2-SHA-256-Hash in der Supabase-Datenbank. Die Edge Function stellt zeitlich begrenzte Sessions aus und begrenzt fehlgeschlagene Anmeldeversuche.

Die im Frontend verwendete Supabase-Publishable-Key ist öffentlich und besitzt keine Admin-Rechte. Admin-Datenbankzugriffe laufen ausschließlich über die Edge Function mit dem serverseitigen Supabase-Service-Key.

## Prüfgrenzen

Der Monitor prüft den HTML-Quelltext, den ein öffentlicher HTTP-Aufruf erhält. Bei clientseitig nachgeladenem HTML, Bot-Schutz, Passwortseiten oder Serverfehlern kann eine Website als nicht erreichbar bzw. unvollständig markiert werden, obwohl sie im normalen Browser korrekt aussieht. In solchen Fällen muss die Einbindung manuell geprüft werden.

## Attribution

Beide erzeugten Einbindungen enthalten Quelltext-Kommentare mit `NICHT ENTFERNEN`. Die Footer-Einbindung zeigt zusätzlich den sichtbaren Hinweis, dass die Website von DEVUnion entwickelt wurde.
