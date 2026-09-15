# 📜 Changelog

Alle relevanten Änderungen an den Skripten in diesem Repository werden hier dokumentiert.

---

## 🖥️ Citrix PVS Optimierung (`Optimierung_Citrix_PVS.ps1`)

### Version 4.8 (aktuell)

- ✨ **3-stufige NIC-Energieverwaltung** (WMI → Registry → Cmdlet-Fallback)
- ✨ **Farbige GUI** mit hellem, freundlichem Farbschema
- ✨ **Live-Log** in RichTextBox mit farbigen Einträgen
- ✨ **Rollback** für alle Einstellungen (Offloads, IPv6, NetBIOS, Energieplan, Ruhezustand)
- ✨ **IdleInWorkingState**-Registry-Wert wird gesichert und zurückgesetzt
- ✨ **Log leeren**-Button in der GUI
- ✨ **Globales TCP Task Offload** wird deaktiviert und zurückgesetzt

### Version 4.0 (Vorgänger)

- ✨ GUI mit WinForms und Live-Log
- ✨ Backup als JSON-Datei
- ✨ Rollback-Funktion für Offload-Einstellungen
- ✨ IPv6- und NetBIOS-Deaktivierung

### Version 3.0

- ✨ Automatische Sicherung vor Änderungen
- ✨ Deaktivierung von IPv4/TCP/UDP Checksum Offload
- ✨ Jumbo Packet auf 1514 setzen

### Version 2.0

- ✨ Unterstützung für mehrere Netzwerkadapter
- ✨ Verbessertes Logging

### Version 1.0

- 🎉 Erste Veröffentlichung
- Basis-Funktionen zur Netzwerkoptimierung

---

## 📊 System-Status Application-Fehler-Report (`System-Status-Application-Fehler-Report.ps1`)

### Version 1.16 (aktuell)

- ✨ **GUI zur OU-Auswahl** – `-ShowOUPicker` öffnet eine WinForms-TreeView mit der gesamten AD-Struktur, Checkboxen für Mehrfachauswahl
- ✨ **Mehrere OUs** – `-SearchBase` akzeptiert jetzt `[string[]]`; mehrere OUs per Semikolon trennbar
- ✨ **C:-Laufwerk-Ampel** – zusätzliche Spalte für freien Speicherplatz auf C:\
- ✨ **Semikolon als Trennzeichen** – vermeidet Konflikte mit Kommas in DistinguishedNames

### Version 1.15

- ✨ **`-SearchBase` auf `[string[]]` geändert** – mehrere OUs als Array oder via PowerShell-Syntax möglich
- ✨ **`-ShowOUPicker`-Switch** – GUI zur Auswahl beliebig vieler OUs aus der AD-Struktur

### Version 1.14

- ✨ **Medico-Tabelle wird bei `$EnableMedicoCheck=$false` komplett übersprungen** (Datenaufbereitung + HTML-Ausgabe)

### Version 1.13

- ✨ **WEM Sync Alterserkennung** – Timestamp >8h alt = rote Ampel 🔴, sonst grün 🟢
- ✨ **Fettschrift (font-weight:700)** in allen Ampeln – bessere Lesbarkeit
- ✨ **WEM Sync als Ampel-Box** – einheitliches Erscheinungsbild mit allen anderen Statusfeldern
- 🐛 **CSS/HTML-Syntax korrigiert** – Escape-Sequenzen und fehlende if/else-Struktur gefixt

- ✨ **WEM Sync Alterserkennung** – Timestamp >8h alt = rote Ampel 🔴, sonst grün 🟢
- ✨ **Fettschrift (font-weight:700)** in allen Ampeln – bessere Lesbarkeit
- ✨ **WEM Sync als Ampel-Box** – einheitliches Erscheinungsbild mit allen anderen Statusfeldern
- 🐛 **CSS/HTML-Syntax korrigiert** – Escape-Sequenzen und fehlende if/else-Struktur gefixt

### Version 1.12

- ✨ **Citrix CVAD Registration** – Registry-Abfrage via `HKLM\SOFTWARE\Citrix\VirtualDesktopAgent\State\Registered` (0=Unregistered, 1=Registering, 2=Registered) als Ampel 🟢🟡🔴
- ✨ **Citrix Wartungsmodus** – Registry-Abfrage via `HKLM\SOFTWARE\Policies\Citrix\DesktopServer\MaintenanceMode` – grün "Nein" / gelb "Wartung"
- ✨ **Kompakte Spaltenköpfe** – `Registriert` | `Wartung` | `Frei D:` | `mcsdif` | `frei RAM` | `CPU %` | `Pagefile`
- ✨ **Keine Broker/Controller-Abfrage nötig** – läuft komplett per Registry auf dem VDA (ideal für Citrix Cloud)

### Version 1.11

- ✨ **Alle Schwellwerte als Variablen** – `$ThresholdDiskFreeRed/Yellow`, `$ThresholdVhdxRed/Yellow`, `$ThresholdMemFreeRed/Yellow`, `$ThresholdCpuRed/Yellow`, `$ThresholdPageFileRed/Yellow`, `$ThresholdSessionRed/Yellow` am Skript-Anfang zur einfachen Anpassung
- ✨ **Medico Update-Version** – liest neueste `medicoupdateservice_update_*.txt` aus `Y:\updateservice.log`, extrahiert Versionsnummer, zeigt Abweichungen zu Server-Höchstversion rot an 🔴
- ✨ **EnableMedicoCheck-Variable** – Medico-Abfrage aktivieren/deaktivieren, blendet bei `$false` auch die Spalte aus
- ✨ **ThrottleLimit-Variable** – parallele Server-Abfragen steuern (default 15, beeinflußt Performance)
- ✨ **Sessions als Ampel-Box** – aktive Sessions farbig dargestellt (0–10 🟢 / 11–13 🟡 / 14+ 🔴)
- ✨ **Weitere Dienste ergänzt** – cyserver (Cortex), WemAgentSvc (WEM), BrokerAgent (Broker) neben FSLogix-Diensten

### Version 1.10

- ✨ **CPU-Auslastung** pro Server – via WMI Win32_Processor.LoadPercentage, Ampelfarben <75% 🟢 / 75–90% 🟡 / ≥90% 🔴
- ✨ **Auslagerungsdatei (Pagefile)** – aktuelle Belegung in MB mit Prozent-Ampel (Win32_PageFileUsage)
- ✨ **FSLogix-Dienststatus** – farbige Anzeige (Running=🟢, Stopped=🔴) für alle FSLogix-Dienste pro Server
- ✨ Ampel-Tabelle um 3 Spalten erweitert (CPU, Pagefile, FSLogix)

### Version 1.9

- ✨ **In-Page-Modal** statt `window.open` – Popup-Blocker-sicher, CSS-Overlay `display: flex/none`
- ✨ **Modal-CSS** ergänzt (fehlte komplett – Overlay wurde nicht dargestellt)
- ✨ **Logging nach `C:\ScriptLog`** – zentrale Logdatei für alle Skript-Durchläufe
- ✨ **System-Account-Filter** – `NT-AUTORITÄT\SYSTEM`, `LOCAL SERVICE`, `NETWORK SERVICE` werden aus Session-RAM gefiltert
- ✨ **Browser-Piepton** bei neuen Einträgen (AudioContext via JavaScript)
- ✨ **Array.isArray-Check** für PS5.1-`ConvertTo-Json`-Bug (Einzel-Elemente wurden als Objekt statt Array serialisiert)
- ✨ **Fehlerbehandlung** in try/catch-Blöcken für alle Remote-Abfragen

### Version 1.8

- ✨ **Verbesserte HTML-Struktur** mit StringBuilder (keine Here-String-Probleme)
- ✨ **Filter-Leiste** für Server und Quelle im HTML-Report

### Version 1.3

- ✨ **Ampel-Anzeige** für freien Arbeitsspeicher (zusätzlich zu Speicherplatz und VHDX)
- ✨ **Farbige Hervorhebungen** für EXE (grün), DLL (rot), Ausnahmecodes (gelb), OOM (rot)
- ✨ **Interaktive Filter** im HTML-Report (Server, Quelle, Volltextsuche)
- ✨ **Spaltensortierung** per Klick auf Überschrift
- ✨ **Countdown** bis zur nächsten Aktualisierung im Intervall-Modus
- ✨ **Level-Farben** in der Tabelle (Error/Warning/Information)
- ✨ **Verbesserte HTML-Struktur** mit StringBuilder (keine Here-String-Probleme)

### Version 1.2

- ✨ Ampel-Anzeige für Speicherplatz D: und mcsdif.vhdx-Größe
- ✨ Auto-Refresh per `-Interval`-Parameter
- ✨ Meta-Refresh-Tag im HTML-Header
- ✨ Service Control Manager und Resource Exhaustion als Quellen

### Version 1.1

- ✨ Unterstützung für Application Error, Application Hang, Application Popup
- ✨ HTML-Export mit CSS-Styling
- ✨ Parameter `-SearchBase`, `-OutputPath`, `-DaysBack`

### Version 1.0

- 🎉 Erste Veröffentlichung
- Basis-Eventlog-Sammlung über mehrere Server

---

## 🧹 VMware-Bereinigung (`VMware_Cleanup_GUI.ps1`)

### Version 2.1 (aktuell)

- ✨ **Kaskadierte Datei-Entfernung** für hartnäckige Verzeichnisse: Besitzübernahme via `takeown`/`icacls` → Beenden sperrender Prozesse → Löschen Datei für Datei → Vormerkung zum Löschen beim Neustart
- ✨ **`Stop-ProcessesLockingPath`** – beendet Prozesse, die DLLs aus dem Zielpfad geladen haben
- ✨ **`Stop-WmiProviderHosts`** – beendet `WmiPrvSE.exe` (VMware hält `vmStatsProvider.dll` dauerhaft geladen)
- ✨ **`Register-DeleteOnReboot`** – trägt gesperrte Pfade in `PendingFileRenameOperations` ein
- ✨ **`SeDebugPrivilege`** wird aktiviert – ohne das liefert `Process.Modules` für SYSTEM-Prozesse keine Treffer
- ✨ **Erkanntes Betriebssystem** inkl. Build-Nummer in GUI und Log
- ✨ **Autor und Versionsnummer** im GUI-Kopf und Fenstertitel
- 🔧 `pnputil /remove-device` wird anhand der Build-Nummer (≥ 19041) statt anhand der Hilfeausgabe ausgewählt – sauberer Ablauf auf Server 2016/2019
- 🐛 `C:\Program Files\VMware` blieb bestehen, weil `vmStatsProvider.dll` von `WmiPrvSE.exe` geladen war
- 🐛 Fehlgeschlagene Datei-Entfernungen wurden fälschlich als „Erfolgreich" geloggt und gezählt

### Version 2.0

- ✨ **Versionsnummer** im Fenstertitel, im Log und im Skript-Header
- ✨ **Kaskadierte Geräte-Entfernung** – pro Gerät werden mehrere Wege nacheinander versucht
- ✨ **Besitzübernahme geschützter Registry-Keys** über `SeTakeOwnershipPrivilege`, `SeRestorePrivilege`, `SeBackupPrivilege` (P/Invoke auf `advapi32.dll`)
- ✨ **Rekursives Löschen der Enum-Keys** inkl. aller Unterschlüssel via `DeleteSubKeyTree`
- ✨ **`reg delete /f`** als letzter Fallback für nicht löschbare Geräte-Keys
- 🔧 `pnputil /remove-device` wird nur noch ab Build 19041 (Server 2022) aufgerufen – Server 2016 (14393) und 2019 (17763) kennen den Schalter nicht
- 🔧 Berechtigungen werden per SID (`S-1-5-32-544`) gesetzt statt per Kontoname – funktioniert auf lokalisierten Systemen
- 🐛 Auf Server 2016/2019 wurden Geräte nicht entfernt (pnputil-Hilfe wurde als Erfolg gewertet)
- 🐛 „Zugriff verweigert" beim Löschen der Enum-Keys (SYSTEM/TrustedInstaller-Besitz)
- 🐛 Fehlgeschlagene Geräte-Entfernungen wurden fälschlich als „Erfolgreich" geloggt

### Version 1.0

- 🎉 Erste Veröffentlichung
- GUI-basierte Erkennung und Entfernung von VMware-Tools-Resten (Dienste, Registry, Dateien, Programme, Treiber, PnP-Geräte)
- Schutz von Hyper-V-/Microsoft-Virtualisierungs-Komponenten (grün markiert, nicht auswählbar)
- Automatischer Neustart mit Administratorrechten (UAC)
- Logging in eine Datei auf dem Desktop

---

## Repository

### 2025

- ✨ Wiki-Dokumentation erstellt (Home, Citrix-PVS-Optimierung, System-Status-Report, Voraussetzungen, Fehlerbehebung, Changelog)
- ✨ README.md mit Badges und Übersicht
- ✨ MIT-Lizenz hinzugefügt
- ✨ .gitignore für PowerShell-Projekte

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>