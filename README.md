# Markierungen → Markdown (Zotero-Plugin)

**Was es macht:** Mit einem Klick werden alle Markierungen eines PDFs aus Zotero kopiert.
Sie sind nach Farben sortiert, haben eigene Überschriften und eine Belegstelle, und jede
Stelle hat einen Link zurück ins PDF. Danach in Notion, Obsidian, Word … einfügen.

Beispiel (in Notion als einklappbare Überschriften):

> **Zentrale Punkte**
> - „Anything we can actually do we can afford.“ (Weber 2026, S. 45) ← Link öffnet das PDF an dieser Stelle

---

## Installieren (einmalig, 2 Minuten)

- Voraussetzung: **Zotero 7 oder neuer** am PC/Mac
- Plugin-Datei herunterladen (immer die neueste Version):
  **[markierungen-md.xpi](https://github.com/benelby/zotero-markierungen-md/raw/main/markierungen-md.xpi)**
  - Im Firefox: Rechtsklick → „Ziel speichern unter …“ (sonst will Firefox es selbst installieren)
- In Zotero: **Werkzeuge → Plugins** → Zahnrad oben rechts → **Install Plugin From File…** → die `.xpi` wählen
- Fertig. **Updates kommen ab jetzt automatisch.**

## Einrichten (optional – alles hat sinnvolle Standardwerte)

- **Werkzeuge → „Markierungen → Markdown: Einstellungen …“**
- **Farben & Überschriften:** jeder Farbe einen Namen geben, z. B. Rot = „Allerwichtigste Punkte“, Grün = „Zentrale Punkte“
  - Reihenfolge mit ↑↓, Häkchen weg = Farbe wird ausgelassen
- **Abschnitte je Farbe:**
  - **Notion** → „Einklappbar – Notion“ (Standard)
  - Obsidian → „Obsidian-Callout“, sonst „Normale Überschriften“
- **Belegstelle:** Format frei wählbar, Standard `({autor} {jahr}, S. {seite})`
- **Links ins PDF:** sind schon fertig eingestellt (Link-Art „Brückenseite“) – funktioniert am PC und auf iPad/iPhone
  - Notion löscht `zotero://`-Links beim Einfügen; die Brückenseite `benelby.github.io/zotero-link` umgeht das.
    Sie leitet nur an *dein eigenes* Zotero weiter und speichert nichts.
  - Nur für Obsidian & Co.: Link-Art „zotero://“ geht auch direkt.

## Benutzen

- **Kopieren:** Rechtsklick auf einen Eintrag (oder mehrere) → **„Markierungen als Markdown kopieren“**
  - oder im geöffneten PDF: **Knopf oben in der Werkzeugleiste**
- In Notion/Obsidian einfach **einfügen** (Strg+V / Cmd+V)
- **Link anklicken:**
  - am PC → Zotero öffnet das PDF genau an der Stelle (Zotero muss laufen)
  - am iPad/iPhone → öffnet die Zotero-App an der Stelle (Bibliothek muss dort synchronisiert sein)

## Extras

- **Markierungen durchsuchen:** *Werkzeuge → „Markierungen durchsuchen …“*
  - Suchseite im Browser über **alle** Markierungen: nach Wort, Farbe, Sammlung, Tag filtern
  - „Kopieren“ = Zitat mit Belegstelle, „In Zotero öffnen“ = springt ins PDF
- **Kapitel:** Einstellungen → „nach Kapiteln gliedern“ – klappt nur, wenn das **PDF gerade geöffnet ist** und ein Inhaltsverzeichnis hat
- **Eigene Kommentare** zu Markierungen: unter der Markierung oder als eigener Abschnitt „Meine Gedanken“
- **Druckseiten:** Hat ein PDF andere Seitenzahlen als das gedruckte Buch → Rechtsklick auf den Eintrag
  → **„Druckseiten festlegen …“**, z. B. `76=55` (PDF-Seite 76 = Buchseite 55)
- **Tag „exportiert“:** wird nach dem Kopieren automatisch gesetzt → im Tag-Filter sieht man, was schon in Notion ist (abschaltbar)

## Gut zu wissen

- Links funktionieren nur **euch selbst** – sie zeigen auf *eure* Zotero-Bibliothek.
  Teilst du eine Notion-Seite, können andere die Links nicht öffnen (außer bei gemeinsamen Zotero-Gruppen).
- Am PC muss **Zotero laufen**, damit Links und Suche funktionieren. 
- Es werden keine Daten irgendwohin geschickt; alles passiert lokal in deinem Zotero.
- Probleme? → mir Bescheid sagen (am besten mit Screenshot der Fehlermeldung). Für Word habe ich das ganze noch  nicht so ausgiebig getestet.
- Wünsche? Gerne melden!
-  
