# Swiss Crunch AG · Live-Dashboard

Live-Dashboard für das FHNW-Projekt Swiss Crunch AG: Bestellungen, Lieferverzug und die beiden Agenten
(Agent 1 Reaktivierung, Agent 2 Order Desk).

**Website:** https://lucaalthoff.github.io/swisscrunch-dashboard/

---

## 1. Woher die Zahlen kommen

```
deal (Supabase)  ──pg_cron alle 5 Min.──►  dashboard_kunde_monat  ──┐
                                           (vorberechnet)           │
abwanderung_*, mail_entwurf,                                        ├─► dashboard_daten(p_jahr, p_cust_id) ──► Website
agent2_entwurf, bestell_log, agent_log ──────────── live ───────────┘
```

- **Bestellstatistik** (Kennzahlen oben, Umsatz pro Monat, Lieferart, Anteil verspätet): Sie stammt aus der
  vorberechneten Tabelle `dashboard_kunde_monat`, also versandten Bestellungen je Unternehmen, Monat und Lieferart.
  Die Datenbank berechnet sie **alle 5 Minuten** neu (pg_cron-Job `dashboard-statistik`). Der Grund: Abfragen über
  den öffentlichen Schlüssel bricht Supabase nach 3 Sekunden ab, und eine Auswertung über alle 375'000 Bestellungen
  dauert länger.
- **Agent 1 und Agent 2** (Kacheln, Tabellen, Log): Diese Bereiche kommen **live** aus den Agenten-Tabellen.
- **Die Website** lädt sich **jede Minute** neu. Mit dem Knopf «Aktualisieren» geht es sofort.

Wann die Statistik zuletzt berechnet wurde, steht unter «Umsatz pro Monat» («Bestellstatistik berechnet …»).

## 2. Welche Bestellungen oben gezählt werden

Eine Bestellung zählt in der Bestellstatistik nur, wenn **beides** zutrifft:

1. `dealstage = 'versandt'`
2. `shipped_date` ist ausgefüllt.

Grund: Ob eine Lieferung verspätet war, lässt sich nur mit einem Versanddatum bestimmen. Ohne diese Regel würden
Bestellungen ohne Versanddatum als «pünktlich» zählen und die Verspätungsquote verfälschen.

Neue Bestellungen von Agent 2 stehen zuerst auf `erfasst` oder `zu_pruefen`. Sie erscheinen sofort unten unter
**Agent 2 → «Neue Bestellungen»** (live). In der Statistik oben erscheinen sie erst, wenn sie versandt sind und ein
Versanddatum haben, und dann spätestens 5 Minuten später.

## 3. Umsatz und neue Bestellungen

Der Umsatz ist die Summe von `deal.amount` der versandten Bestellungen (siehe Abschnitt 2).

**Bis 01.12.2026** hat Agent 2 bei neuen Bestellungen nur Menge, Lieferart und Kunde erfasst, aber keinen Betrag.
Darum blieb der Umsatz gleich, als ORD-375697 versandt wurde. Er stand weiter bei CHF 833'259'662.

**Seit 01.12.2026** erfasst Agent 2 eine Bestellung wie die historischen Bestellungen:

- `deal.amount` = **Menge × Listenpreis** aus der Tabelle `produkt` (Kekse, CHF 5.4529 pro Stück), gerundet auf Rappen
- dazu eine Positionszeile in `line_item` mit Menge und Stückpreis

Die vier Bestellungen, die der Agent vorher erfasst hatte (ORD-375695 bis ORD-375698), wurden nach derselben Regel
nachgerechnet. Damit ist der Umsatz um den Betrag der versandten ORD-375697 gestiegen (10'000 × 5.4529 =
CHF 54'529) und liegt bei **CHF 833'314'191**.

Wichtig:
- Neue Bestellungen zählen erst zum Umsatz, wenn sie **versandt** sind und ein Versanddatum haben. Bis dahin zeigt
  die Tabelle «Neue Bestellungen» ihren Betrag schon an.
- Bis die Statistik oben den neuen Umsatz zeigt, dauert es **bis zu 5 Minuten** (Vorberechnung).
- **Noch nicht im Betrag:** Express-Zuschlag, Rabatte und Kulanz-Gutschriften. Die Preisliste dafür ist im Projekt
  noch nicht festgelegt. Ein Gutscheincode macht nur die Express-Lieferung gratis und ändert den Warenwert nicht.
  Kulanz-Gutschriften stehen separat in `kulanz_log`.
- Historisch schwankt der Stückpreis je Bestellung leicht um durchschnittlich CHF 5.59. Neue Bestellungen verwenden
  einheitlich den Listenpreis.

## 4. Filter

Die Filterleiste steht unter dem Titel.

| Filter | Wirkt auf | Wirkt nicht auf |
|---|---|---|
| **Jahr** (Jahr des Bestelldatums) | Kennzahlen oben, Verspätungsquote, «Umsatz pro Monat», «Verspätung nach Lieferart», «Anteil verspätet pro Monat» | Agent 1 und Agent 2, weil sie den aktuellen Stand zeigen. Agent 1 vergleicht bereits fest das aktuelle Jahr mit dem Vorjahr. |
| **Unternehmen** | **alle Bereiche:** Bestellstatistik, Agent 1 (Status, Muster, Top-Liste, Kacheln), Agent 2 (Mails, Antwortarten, neue Bestellungen, Log) | nichts |

- **Unternehmen wählen:** Namen oder CUST-Nummer ins Feld tippen und einen Vorschlag auswählen. Ein Klick auf
  einen Firmennamen in den Tabellen setzt den Filter ebenfalls.
- **Kombinieren:** Beide Filter lassen sich gleichzeitig nutzen, zum Beispiel 2025 und Arnold Ltd.
- **Aktive Filter** stehen als gelbe Marke neben den Überschriften und im Text unter der grossen Zahl.
- **Teilen:** Die Auswahl steht in der Adresse, zum Beispiel
  `…/swisscrunch-dashboard/?jahr=2025&kunde=CUST-462`. Wer den Link öffnet, sieht dieselbe Auswahl.
- **Zurücksetzen:** Knopf «Filter zurücksetzen» oder das Unternehmensfeld leeren.

## 5. Definitionen

| Begriff | Bedeutung |
|---|---|
| Versandte Bestellung | `dealstage = 'versandt'` und `shipped_date` gesetzt |
| Umsatz | Summe von `deal.amount` der versandten Bestellungen, gerundet auf CHF. **Enthält auch noch nicht bezahlte Rechnungen** (verrechneter Umsatz, nicht eingegangenes Geld). |
| Umsatz pro Monat | Balken = Umsatz des Monats; **roter Teil unten = noch nicht bezahlt** (`inkasso_bezahlt = false`), blauer Teil = bezahlt. Tooltip: Betrag, offener Anteil, Anzahl Bestellungen. |
| Verspätet | Tage zwischen Bestelldatum (`closedate`, Zeitzone Zürich) und `shipped_date` liegen über dem Richtwert: **Standard 7 Tage, Express 2 Tage** |
| Anteil verspätet | verspätete ÷ versandte Bestellungen |
| Tage im Schnitt | Durchschnitt der Tage zwischen Bestellung und Versand |
| Offene Rechnungen | versandte Bestellungen mit `inkasso_bezahlt = false`; die Kachel zeigt Anzahl und Betrag (Stand 01.12.2026: 22'378 Rechnungen, CHF 49.2 Mio. = 5.9 % des Umsatzes) |
| Kunden mit Bestellungen | Unternehmen mit mindestens einer versandten Bestellung in der Auswahl |
| Monat schraffiert | Der Monat ist noch nicht vollständig: Die letzte Bestellung des Monats liegt vor dem Monatsende (z. B. Juni 2026, Daten bis 10.06.). |
| Leerer Monat | Monate ohne Bestellung erscheinen als Lücke (0), damit die Zeitachse durchgehend bleibt. |
| Kunden mit Rückgang (Agent 1) | Bestellungen im aktuellen Jahr mehr als 10 % unter dem Vorjahr (`abwanderung_kunde.delta < -0.10`) |
| Neue Bestellungen (Agent 2) | alle Bestellungen aus `bestell_log`; «davon noch offen» = Status `erfasst`, `zu_pruefen` oder `bestaetigt`; Betrag = Menge × Listenpreis |

## 6. Technik und Sicherheit

- `index.html` ist eine eigenständige Seite ohne Build-Schritt. Sie ruft zwei Supabase-Funktionen über die REST-API auf:
  - `dashboard_filter()` liefert die Listen für Jahr und Unternehmen.
  - `dashboard_daten(p_jahr, p_cust_id)` liefert alle Werte für die gewählte Auswahl.
- Der Schlüssel in der Seite ist der **öffentliche** Supabase-Schlüssel (publishable key). Er gibt nur diese beiden
  Funktionen frei. Sie liefern nur Zusammenfassungen, also **keine E-Mail-Adressen, Gutscheincodes oder Mail-Texte**.
  Alle Tabellen bleiben durch Row Level Security gesperrt.
- Freigabe zurücknehmen (Supabase SQL Editor):

  ```sql
  revoke execute on function public.dashboard_daten(integer, text) from anon, authenticated;
  revoke execute on function public.dashboard_filter() from anon, authenticated;
  ```

- Statistik sofort neu berechnen, ohne 5 Minuten zu warten:

  ```sql
  select public.dashboard_statistik_aktualisieren();
  ```

## 7. Wenn etwas nicht stimmt

| Anzeige | Ursache und Lösung |
|---|---|
| Roter Punkt, «Supabase antwortet mit 500 … statement timeout» | Abfrage dauerte über 3 Sekunden. In einer Minute erneut versuchen. Tritt der Fehler dauerhaft auf, läuft der Cron-Job nicht: `select * from cron.job_run_details order by start_time desc limit 5;` |
| Roter Punkt, keine Verbindung | Das Supabase-Projekt ist pausiert. Im Gratis-Plan passiert das nach etwa einer Woche ohne Nutzung. Im Supabase-Dashboard wieder starten. |
| Neue Bestellung fehlt oben | siehe Abschnitt 2: Sie ist noch nicht versandt oder hat kein Versanddatum. Unten bei Agent 2 steht sie trotzdem. |
| Umsatz bleibt gleich | Bestellung noch nicht versandt oder ohne Versanddatum, oder die Statistik ist noch nicht neu berechnet (bis 5 Min.). Siehe Abschnitt 2 und 3. |
| Alte Version der Seite | GitHub Pages braucht nach dem Hochladen bis zu 10 Minuten. Neu laden mit Cmd + Shift + R. |

## Wichtig

Keine Dateien aus dem Ordner `geheim/` (API-Schlüssel, Gmail-Zugang, `.env`) in dieses Repository legen.
