# 🚀 ScriptsScriptsScripts — Wiki

Willkommen im offiziellen Wiki der **ScriptsScriptsScripts**-Sammlung von **Rocco Ammon**.
Hier findest du umfassend dokumentierte PowerShell-Skripte für die moderne Systemadministration
im Citrix-/Windows-Umfeld.

---

## 🧭 Übersicht

Dieses Repository enthält derzeit **drei Hauptskripte** für unterschiedliche Aufgaben:

| Bereich | Skript | Zweck |
|---------|--------|-------|
| 🖥️ Citrix | `Optimierung_Citrix_PVS.ps1` | Netzwerk- & Windows-Optimierung für PVS Target Devices |
| 📊 Monitoring | `System-Status-Application-Fehler-Report.ps1` | Zentraler Fehler-Report über eine oder mehrere OUs als Live-HTML |
| 🧹 VMware | `VMware_Cleanup_GUI.ps1` | Bereinigung von VMware Tools Restbeständen mit GUI |

---

## ✨ Highlights auf einen Blick

- 🔧 **Vollständiges Rollback** – Jede Optimierung kann rückgängig gemacht werden
- 📡 **Live-Log GUI** mit farbiger Fortschrittsanzeige (WinForms)
- 🟢🟡🔴 **Ampel-Status** für Speicherplatz (C:+D:), VHDX-Größe, RAM, **CPU** & **Pagefile**
- 🖥️ **AD-GUI** – OUs per TreeView mit Checkboxen auswählen (`-ShowOUPicker`)
- 🔄 **Auto-Refresh** des HTML-Reports per `-Interval`-Parameter
- 🎨 **Farbige Hervorhebungen** im HTML-Report (EXE/DLL/Ausnahmecodes)
- 🔍 **Interaktive Filter** im Browser (Server, Quelle, Volltextsuche)
- 🛡️ **3-stufige Methode** zur Deaktivierung der NIC-Energieverwaltung
- 💾 **FSLogix-Dienststatus** live pro Server in der Ampel-Tabelle
- 🧹 **VMware-GUI-Bereinigung** – Dienste, Registry, Dateien, Programme, Treiber & Geräte
- 🛡️ **Hyper-V-Schutz** – Microsoft-Virtualisierungs-Komponenten sind automatisch geschützt
- 📝 **Detailliertes Desktop-Logging** aller Bereinigungsschritte

---

## 📂 Wiki-Seiten

| Seite | Inhalt |
|------|--------|
| [🖥️ Citrix PVS Optimierung →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/Citrix-PVS-Optimierung) | Vollständige Dokumentation des PVS-Optimierungsskripts |
| [📊 System-Status Report →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/System-Status-Report) | Detaillierte Beschreibung des Monitoring-Reports |
| [🧹 VMware-Bereinigung →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/VMware-Bereinigung) | Dokumentation des VMware-Bereinigungs-Tools |
| [⚙️ Voraussetzungen →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/Voraussetzungen) | Systemanforderungen, Module, Encoding |
| [🐛 Fehlerbehebung →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/Fehlerbehebung) | Bekannte Probleme und Lösungen |
| [📜 Changelog →](https://gitlab.com/RoccoAmmon/ScriptsScriptsScripts/-/wikis/Changelog) | Versionshistorie aller Skripte |

---

## 🏗️ Repository-Struktur

```
ScriptsScriptsScripts/
├── Citrix/
│   ├── Optimierung_Citrix_PVS.ps1   # PVS Target Device Optimierung
│   └── System-Status-Application-Fehler-Report.ps1  # HTML-Report
├── VMware/
│   └── VMware_Cleanup_GUI.ps1       # VMware-Reste-Bereinigung mit GUI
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

# 4. Oder mit AD-GUI mehrere OUs auswählen
.\Citrix\System-Status-Application-Fehler-Report.ps1 -ShowOUPicker

# 5. Oder Citrix PVS Optimierung durchführen
.\Citrix\Optimierung_Citrix_PVS.ps1

# 6. Oder VMware-Reste bereinigen (GUI, als Administrator)
.\VMware\VMware_Cleanup_GUI.ps1
```

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
