# Vorgaben für Claude

Sprache: Deutsch, Schweizer Schreibweise (ss statt ß).

## Zeiterfassung in bexio

Zeiteinträge werden über die bexio-API (`api.bexio.com`) erfasst.

Standardwerte für jeden Eintrag, sofern nicht anders gesagt:

- **Status:** immer «Offen» (`status_id: 1`)
- **Benutzer:** Anna Tina Heuss (`user_id: 1`)
- **Verrechenbar:** ja (`allowable_bill: true`)
- **Datum:** heute
- **Leistungsart:** «Redaktion» (`client_service_id: 2`), ausser die Tätigkeit passt klar zu einer anderen (z. B. «Projektleitung» = 7, «Beratung, Konzept, Strategie, PL» = 3)

Zuordnung:

- Den Eintrag immer einem Projekt zuweisen. Bevorzugt aktive Projekte (`pr_state_id: 2`) des Kunden.
- Gibt es Arbeitspakete, das passende Paket wählen.
- Ist die Zuordnung unklar, buchen und im Anschluss die gewählte Zuordnung samt Alternativen nennen.
- Neue Projekte oder Pakete nur auf Anweisung anlegen.

Häufige Kunden (`contact_id`):

- Keller Bauingenieure (KBI): 56
- ZPK: 147
- SE Light Management: 382
