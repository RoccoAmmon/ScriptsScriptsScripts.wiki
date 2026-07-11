# 📧 Outlook-Mail-Explorer

**Skript:** `Outlook/Outlook-Mail-Explorer.ps1`  
**Version:** 1.2 · **Autor:** Rocco Ammon · **Datum:** 2026-07-12

---

## 📋 Übersicht

Der **Outlook-Mail-Explorer** ist eine grafische Windows-Anwendung (WinForms) zum
Durchsuchen von Outlook-Postfächern. Er durchsucht ein oder mehrere Postfächer
nach Mails mit bestimmten Suchworten, Datumsbereichen und Anhang-Filter.

Die Treffer werden in einer übersichtlichen Liste dargestellt. Pro Mail können
Vorschau angezeigt, Anhänge geöffnet/gespeichert und Mails weitergeleitet werden.

---

## 🚀 Funktionen

| Funktion | Beschreibung |
|----------|-------------|
| **Postfach-Suche** | Alle oder beliebig ausgewählte Postfächer durchsuchen |
| **Suchwort-Filter** | Sucht in Betreff **und** Text der E-Mail (Groß-/Kleinschreibung egal) |
| **Datumsbereich** | Zeitraum frei wählbar (von/bis) |
| **Anhang-Filter** | Nur Mails mit Anhängen anzeigen |
| **Sortierbare Liste** | Klick auf eine Spaltenüberschrift sortiert die Treffer (Datum intelligent, Text, Zahlen) |
| **Mehrfachauswahl** | Strg+Klick für mehrere Mails – gemeinsame Weiterleitung |
| **Postfach-Spalte** | Zeigt an, in welchem Postfach die Mail gefunden wurde |
| **Vorschau** | Mail-Inhalt per Klick anzeigen |
| **Anhänge öffnen** | Doppelklick oder Button – speichert Anhang temporär und öffnet ihn |
| **Weiterleitung** | Ganze Mail oder nur Anhänge an eine E-Mail-Adresse weiterleiten |
| **PDF-Filter** | Optional nur PDF-Anhänge weiterleiten (in Kombination mit „Nur Anhang") |
| **Navigation (▲/▼)** | Vorherige/nächste Mail in der Trefferliste per Knopfdruck |
| **Weiterleitungs-Historie** | JSON-Datei merkt sich, welche Mail wann an wen weitergeleitet wurde |
| **Weiterleitungs-Status** | Spalte zeigt „Ja" wenn Mail bereits an die eingetragene Adresse gesendet wurde |
| **Suchabbruch** | Jederzeit per Knopf abbrechbar |
| **Fortschrittsanzeige** | Fortschrittsbalken und Status-Text während der Suche |
| **Logging** | Alles wird in `C:\ScriptLog\Outlook_Mailsuche.log` mitgeschrieben |

---

## 🖥️ Bedienung

### 1. Postfächer auswählen
Im oberen Bereich alle gewünschten Postfächer anhaken oder „Alle Postfächer" wählen.

### 2. Suchparameter einstellen
- **Suchwort** – wird in Betreff und Text gesucht (Standard: "Rechnung")
- **Datumsbereich** – Zeitraum eingrenzen
- **Nur mit Anhang** – Checkbox filtert auf Mails mit Attachment

### 3. Suche starten
Klick auf **„Suche starten"** – die Liste füllt sich mit Treffern.
Mit **„Abbrechen"** kann die Suche jederzeit gestoppt werden.

### 4. Ergebnisse durchgehen
- **Klick auf eine Mail** → Vorschau des Inhalts unten rechts
- **Doppelklick auf eine Mail** → gleiche Funktion
- **Klick auf einen Anhang** in der Anhangsliste → öffnet die Datei
- **Spaltenklick** → sortiert die Liste auf-/absteigend
- **▲/▼-Buttons** → blättern vor/zurück in der Trefferliste

### 5. Weiterleitung
1. Zieladresse in das Textfeld eingeben
2. Checkbox **„Nur Anhang weiterleiten"** optional setzen
3. Bei Bedarf **„Nur PDF-Anhänge"** aktivieren (filtert auf PDF-Dateien)
4. Eine oder mehrere Mails auswählen (Strg+Klick)
5. **„Ausgewählte weiterleiten"** klicken

Die Weiterleitungs-Historie wird automatisch gepflegt. Bereits gesendete Mails
werden erkannt und gemeldet.

---

## ⚙️ Konfiguration

Alle relevanten Einstellungen stehen am Anfang des Skripts als Variablen:

| Variable | Standard | Beschreibung |
|----------|----------|-------------|
| `$LogVerzeichnis` | `C:\ScriptLog` | Ablage für Log- und JSON-Dateien |
| `$StandardSuchwort` | `Rechnung` | Vorbelegung des Suchfelds |
| `$StandardWeiterleitung` | `empfaenger@firma.de` | Vorbelegung der Weiterleitungsadresse |
| `$UpdateIntervall` | `25` | GUI-Update alle X Mails während der Suche |
| `$TempAnhangPfad` | `%TEMP%\OutlookMailsuche_Anhaenge` | Temporäre Ablage für geöffnete Anhänge |
| `$FensterSkalierung` | `0.85` | 85 % der Bildschirmgröße |

---

## 📁 Dateien

Das Skript erzeugt folgende Dateien:

| Datei | Zweck |
|-------|-------|
| `C:\ScriptLog\Outlook_Mailsuche.log` | Ausführliches Logging aller Aktionen |
| `C:\ScriptLog\Outlook_Weiterleitungen.json` | Historie der weitergeleiteten Mails |
| `%TEMP%\OutlookMailsuche_Weiterleitung\` | Temporäre Anhänge beim Weiterleiten (wird bereinigt) |

---

## 🔧 Voraussetzungen

- **Microsoft Outlook** (lokal installiert und mit Postfach verbunden)
- **Windows PowerShell 5.1** oder höher
- Ausführungsskripte erlaubt (`Set-ExecutionPolicy RemoteSigned` oder `Bypass`)
- Keine administrativen Rechte nötig

---

## 📝 Changelog

### v1.2 (2026-07-12)
- PDF-Filter: optional nur PDF-Anhänge bei Weiterleitung
- Navigations-Buttons (▲/▼) zum Durchblättern der Trefferliste
- Layoutfix: mehr Abstand zwischen Ergebnisliste und Anhang-Bereich
- Schrift optimiert auf Tahoma 10pt (schärfere Darstellung)
- AutoScaleMode = Font für bessere HiDPI-Unterstützung
- Outlook-Icon entfernt (rechtliche Gründe)
- Label „Anhänge:" fett und besser positioniert

### v1.1 (2026-07-11)
- Spaltensortierung per Klick auf Spaltenüberschrift
- Mehrfachauswahl (Strg+Klick) für Sammel-Weiterleitung
- Postfach-Spalte in der Ergebnisliste
- Auto-Update der Weiterl.-Spalte nach dem Senden
- Diverse Historie- und Stabilitäts-Fixes

### v1.0 (2026-07-11)
- Erste Veröffentlichung
- Postfach-Suche mit Suchwort-, Datums- und Anhang-Filter
- Vorschau und Anhänge öffnen
- Weiterleitung (ganze Mail oder nur Anhänge)
- Weiterleitungs-Historie mit Duplikatserkennung
