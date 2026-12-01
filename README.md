# Swiss Crunch AG · Live-Dashboard

Live-Dashboard für das FHNW-Projekt Swiss Crunch AG: Bestellungen, Lieferverzug und die beiden Agenten
(Agent 1 Reaktivierung, Agent 2 Order Desk).

**Website:** https://lucaalthoff.github.io/swisscrunch-dashboard/

## So funktioniert es

- `index.html` ist eine eigenständige Seite ohne Build-Schritt.
- Sie ruft die Supabase-Funktion `public.dashboard_daten()` über die REST-API auf
  (`/rest/v1/rpc/dashboard_daten`) und aktualisiert sich jede Minute.
- Der Schlüssel in der Seite ist der **öffentliche** Supabase-Schlüssel (publishable key).
  Er gibt nur diese Funktion frei. Die Bestellstatistik wird per pg_cron alle 5 Minuten in `dashboard_statistik` vorberechnet, weil Abfragen über den öffentlichen Schlüssel nach 3 Sekunden abgebrochen werden. Die Funktion liefert nur Zusammenfassungen:
  keine E-Mail-Adressen, Gutscheincodes oder Mail-Texte. Alle Tabellen bleiben durch RLS gesperrt.

## Freigabe zurücknehmen

Im Supabase SQL Editor:

```sql
revoke execute on function public.dashboard_daten() from anon, authenticated;
```

## Wichtig

Keine Dateien aus dem Ordner `geheim/` (API-Schlüssel, Gmail-Zugang, `.env`) in dieses Repository legen.
