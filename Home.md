# 🚀 ScriptsScriptsScripts — Wiki

Willkommen im offiziellen Wiki der **ScriptsScriptsScripts**-Sammlung von **Rocco Ammon**.
Hier findest du umfassend dokumentierte PowerShell-Skripte für die moderne Systemadministration
im Citrix-/Windows-Umfeld.

---

## 🧭 Übersicht

Dieses Repository enthält derzeit **zwei Hauptskripte** für unterschiedliche Aufgaben:

| Bereich | Skript | Zweck |
|---------|--------|-------|
| 🖥️ Citrix | `Optimierung_Citrix_PVS.ps1` | Netzwerk- & Windows-Optimierung für PVS Target Devices |
| 📊 Monitoring | `System-Status-Application-Fehler-Report.ps1` | Zentraler Fehler-Report über OU-Server als Live-HTML |

---

## ✨ Highlights auf einen Blick

- 🔧 **Vollständiges Rollback** – Jede Optimierung kann rückgängig gemacht werden
- 📡 **Live-Log GUI** mit farbiger Fortschrittsanzeige (WinForms)
- 🟢🟡🔴 **Ampel-Status** für Speicherplatz, VHDX-Größe & RAM
- 🔄 **Auto-Refresh** des HTML-Reports per `-Interval`-Parameter
- 🎨 **Farbige Hervorhebungen** im HTML-Report (EXE/DLL/Ausnahmecodes)
- 🔍 **Interaktive Filter** im Browser (Server, Quelle, Volltextsuche)
- 🛡️ **3-stufige Methode** zur Deaktivierung der NIC-Energieverwaltung

---

## 📂 Wiki-Seiten

| Seite | Inhalt |
|------|--------|
| [🖥️ Citrix PVS Optimierung →](Citrix-PVS-Optimierung.md) | Vollständige Dokumentation des PVS-Optimierungsskripts |
| [📊 System-Status Report →](System-Status-Report.md) | Detaillierte Beschreibung des Monitoring-Reports |
| [⚙️ Voraussetzungen →](Voraussetzungen.md) | Systemanforderungen, Module, Encoding |
| [🐛 Fehlerbehebung →](Fehlerbehebung.md) | Bekannte Probleme und Lösungen |
| [📜 Changelog →](Changelog.md) | Versionshistorie aller Skripte |

---

## 🏗️ Repository-Struktur

```
ScriptsScriptsScripts/
├── .wiki/                          # Wiki-Dokumentation (Markdown)
│   ├── Home.md
│   ├── Citrix-PVS-Optimierung.md
│   ├── System-Status-Report.md
│   ├── Voraussetzungen.md
│   ├── Fehlerbehebung.md
│   ├── Changelog.md
│   └── _Sidebar.md
├── Citrix/
│   ├── Optimierung_Citrix_PVS.ps1   # PVS Target Device Optimierung
│   └── System-Status-Application-Fehler-Report.ps1  # HTML-Report
├── README.md                        # Projekt-README
├── LICENSE                          # MIT-Lizenz
└── .gitignore
```

---

## 🚀 Schnellstart

```powershell
# 1. Repository klonen
# 2. PowerShell als Administrator starten
# 3. System-Status-Report erstellen
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=domain,DC=local"

# 4. Oder Citrix PVS Optimierung durchführen
.\Citrix\Optimierung_Citrix_PVS.ps1
```

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
