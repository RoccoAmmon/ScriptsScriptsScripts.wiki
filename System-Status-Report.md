# 📊 System-Status Application-Fehler-Report

**Skript:** `Citrix/System-Status-Application-Fehler-Report.ps1`  
**Version:** 1.16 · **Autor:** Rocco Ammon

---

## 📋 Übersicht

Dieses Skript sammelt von **allen Servern einer oder mehrerer Active Directory OUs** die
relevanten Eventlog-Einträge und exportiert sie als übersichtliche, **interaktive HTML-Datei**.

Die OUs können entweder per Kommandozeile (`-SearchBase`, mehrere mit Semikolon getrennt) oder
über eine **grafische AD-Auswahl** (`-ShowOUPicker`) angegeben werden.

Optional läuft das Skript im **Intervall-Modus** (`-Interval`) und aktualisiert die Seite
automatisch im Browser – ideal für **Dashboards** oder **Monitoring-Walls**.

---

## 🔍 Erfasste Eventlog-Quellen

Das Skript durchsucht zwei Haupt-Logs nach mehreren Quellen:

| Logname | Quelle(n) | EventIDs | Beschreibung |
|---------|-----------|----------|--------------|
| **Application** | `Application Error` | – | Abstürze von Anwendungen (z. B. Winword.exe) |
| **Application** | `Application Hang` | – | Nicht reagierende Anwendungen (Hangs) |
| **System** | `Application Popup` | – | System-Popup-Fehlermeldungen |
| **System** | `Service Control Manager` | 7031, 7032, 7034, 7000, 7009 | Dienstabstürze und -fehler |
| **System** | `Windows Resource Exhaustion` | 2001, 2004, 2005, 2006, 2020 | Speichermangel / Auslagerungsdatei |

---

## 🟢🟡🔴 Ampel-Anzeigen (Statusübersicht)

Für jeden Server werden mehrere Metriken als **Ampel** dargestellt. **Alle Schwellwerte sind am Anfang des Skripts als Variablen definiert** und können jederzeit angepasst werden:

| Metrik | Quelle | Standard-Schwellwerte | Variable |
|--------|--------|----------------------|----------|
| **Freier Speicherplatz C:** | WMI `Win32_LogicalDisk` | 🟢 ≥20% · 🟡 10–20% · 🔴 <10% | `$ThresholdDiskFreeRed`, `$ThresholdDiskFreeYellow` |
| **Freier Speicherplatz D:** | WMI `Win32_LogicalDisk` | 🟢 ≥20% · 🟡 10–20% · 🔴 <10% | `$ThresholdDiskFreeRed`, `$ThresholdDiskFreeYellow` |
| **Größe `mcsdif.vhdx`** | Dateisystem (Invoke-Command) | 🟢 ≤20 GB · 🟡 20–30 GB · 🔴 >30 GB | `$ThresholdVhdxRed`, `$ThresholdVhdxYellow` |
| **Freier Arbeitsspeicher** | WMI `Win32_OperatingSystem` | 🟢 ≥20% · 🟡 10–20% · 🔴 <10% | `$ThresholdMemFreeRed`, `$ThresholdMemFreeYellow` |
| **CPU-Auslastung** | WMI `Win32_Processor` (LoadPercentage) | 🟢 <75% · 🟡 75–90% · 🔴 ≥90% | `$ThresholdCpuRed`, `$ThresholdCpuYellow` |
| **Auslagerungsdatei** | WMI `Win32_PageFileUsage` | 🟢 <75% · 🟡 75–90% · 🔴 ≥90% | `$ThresholdPageFileRed`, `$ThresholdPageFileYellow` |
| **Aktive Sessions** | `Get-Process explorer.exe` / `query user` | 🟢 0–10 · 🟡 11–13 · 🔴 ≥14 | `$ThresholdSessionRed`, `$ThresholdSessionYellow` |
| **FSLogix-Dienste** | `Get-Service` (DisplayName *FSLogix*) | 🟢 Running · 🔴 Stopped | – |
| **Citrix CVAD Registration** | Registry `HKLM\SOFTWARE\Citrix\VirtualDesktopAgent\State` (Value `Registered`) | 🟢 Registered · 🟡 Registering · 🔴 Unregistered | – |
| **Citrix Wartungsmodus** | Registry `HKLM\SOFTWARE\Policies\Citrix\DesktopServer` (Value `MaintenanceMode`) | 🟢 Nein · 🟡 Wartung | – |
| **WEM Sync** | WEM Agent Service Event 6007 (`TimeCreated`) | 🟢 ≤8h · 🔴 >8h | – |
| **Medico Update-Version** | `Y:\updateservice.log` (neueste Datei) | 🟢 aktuell · 🔴 veraltet | `$EnableMedicoCheck` (ein/aus) |

> 💡 Alle Ampeln verwenden **Fettschrift (font-weight:700)** für bessere Lesbarkeit.

> 💡 Die `mcsdif.vhdx` ist die Write-Cache-Datei von Citrix PVS. Eine stark wachsende Datei
> deutet auf viele Schreibzugriffe hin – möglicherweise ein Hinweis auf ein Problem.

---

## 🛡️ FSLogix-Dienste & weitere Dienste

Das Skript überwacht folgende Dienste mit farbigen Ampeln (Running=🟢, Stopped=🔴):

| Dienst | Abkürzung | Name in Windows |
|--------|-----------|-------------||
| **Cortex** | Cortex | `cyserver` |
| **FSLogix VHD** | FSL VHD | `frxccds` |
| **FSLogix App** | FSL App | `frxsvc` |
| **WEM** | WEM | `WemAgentSvc` |
| **Broker** | Broker | `BrokerAgent` |

---

## 📦 Medico Update-Version

Das Skript liest die **neueste `medicoupdateservice_update_*.txt`** aus dem Ordner `Y:\updateservice.log` pro Server und extrahiert die Versionsnummer (Format: `20260709_060000000`).

- **Grüne Ampel:** Server hat die aktuelle Version
- **Rote Ampel:** Server hat eine veraltete Version (älter als die höchste im Netzwerk)
- **Deaktivierbar:** `$EnableMedicoCheck = $false` deaktiviert die Abfrage und blendet die Spalte aus

---

## 🎨 Farbige Hervorhebungen im HTML-Report

Der Report verwendet **farbige Markierungen** in der Fehlermeldungsspalte:

| Element | Farbe | Beispiel |
|---------|-------|---------|
| **EXE-Pfade** | 🟢 Grün (`#d4edda`) | `WINWORD.EXE`, `C:\Program Files\...\app.exe` |
| **DLL-Pfade** | 🔴 Rot (`#f8d7da`) | `KERNELBASE.dll`, `ntdll.dll` |
| **Ausnahmecodes** | 🟡 Gelb (`#fff3cd`) | `0xc0000005`, `0xe0000008` |
| **OOM-Meldungen** | 🔴 Hellrot (`#f8d7da`, fett) | „Nicht genügend virtueller Speicher" |

---

## 🔍 Interaktive HTML-Features

Die generierte HTML-Datei enthält **Client-seitiges JavaScript** für:

| Feature | Beschreibung |
|---------|-------------|
| **🔎 Volltextsuche** | Suchfeld durchsucht alle Spalten in Echtzeit |
| **📋 Filter nach Server** | Dropdown-Filter für Server-Name |
| **📋 Filter nach Quelle** | Dropdown-Filter für Event-Quelle |
| **↕ Spaltensortierung** | Klick auf Spaltenüberschrift sortiert auf-/absteigend |
| **🖱️ In-Page-Modal** | Klick auf Prozess-Anzahl öffnet Prozessliste als Overlay (kein Popup) |
| **🟢 CPU-Ampel** | CPU-Auslastung pro Server mit Ampel (grün/gelb/rot) |
| **💾 Pagefile-Ampel** | Auslagerungsdatei-Belegung mit Ampel |
| **📊 Sessions-Box** | Aktive Sessions als Ampel-Box (grün/gelb/rot) |
| **🛡️ FSLogix-Status** | Dienststatus farbig (Running=grün, Stopped=rot) |
| **📦 Medico-Version** | Update-Version mit Rot-Markierung bei älteren Versionen |
| **⏰ WEM Sync** | Letzter Sync-Timestamp mit Alterserkennung (>8h = rot) |
| **🔇 Browser-Piepton** | Audio-Benachrichtigung bei neuen Event-Einträgen |
| **⏱ Countdown** | Im Intervall-Modus: Anzeige der Zeit bis zur nächsten Aktualisierung |
| **🔄 Auto-Refresh** | Meta-Refresh-Tag aktualisiert die Seite automatisch |
| **🔤 Fettschrift** | Alle Ampel-Werte in font-weight:700 für bessere Lesbarkeit |

---

## 🚀 Verwendung

### Einmaliger Report (letzte 7 Tage)

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=domain,DC=local"
```

### Mehrere OUs per Semikolon

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=dom,DC=local;OU=VDI,DC=dom,DC=local"
```

### AD-Struktur-GUI zur Auswahl

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 -ShowOUPicker
```

### Automatische Aktualisierung alle 30 Minuten

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=domain,DC=local" -Interval 30
```

### Benutzerdefinierter Ausgabepfad und Zeitraum

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=domain,DC=local" `
    -OutputPath "C:\Reports\SystemStatus.html" `
    -DaysBack 14
```

---

## 📋 Parameter im Detail

| Parameter | Pflicht | Typ | Standard | Beschreibung |
|-----------|:-------:|:---:|:--------:|--------------|
| `-SearchBase` | ❌ | `string[]` | – | Eine oder mehrere OUs (Semikolon getrennt: `"OU=A,DC=dom;OU=B,DC=dom"`) |
| `-ShowOUPicker` | ❌ | `switch` | – | Öffnet eine GUI mit AD-TreeView zur Mehrfachauswahl (überschreibt `-SearchBase`) |
| `-OutputPath` | ❌ | `string` | `SystemStatusReport.html` | Vollständiger Pfad zur Ausgabe-HTML |
| `-DaysBack` | ❌ | `int` | `7` | Nur Einträge der letzten X Tage |
| `-Interval` | ❌ | `int` | `0` | Intervall in Minuten (0 = einmalig, >0 = Dauerbetrieb) |

---
## ⚙️ Konfiguration: Schwellwerte anpassen

Am **Anfang des Skripts** (ab ca. Zeile 74) sind alle Schwellwerte und Feature-Flags als Variablen definiert:

```powershell
# --- Schwellwerte Ampeln (anpassbar) ---
$ThresholdDiskFreeRed    = 10   # Frei Speicher D: unter X% = rot
$ThresholdDiskFreeYellow = 20   # Frei Speicher D: unter X% = gelb
$ThresholdVhdxRed        = 30   # mcsdif.vhdx über X GB = rot
$ThresholdVhdxYellow     = 20   # mcsdif.vhdx über X GB = gelb
$ThresholdMemFreeRed     = 10   # Freier RAM unter X% = rot
$ThresholdMemFreeYellow  = 20   # Freier RAM unter X% = gelb
$ThresholdCpuRed         = 90   # CPU-Auslastung über X% = rot
$ThresholdCpuYellow      = 75   # CPU-Auslastung über X% = gelb
$ThresholdPageFileRed    = 90   # Pagefile-Auslastung über X% = rot
$ThresholdPageFileYellow = 75   # Pagefile-Auslastung über X% = gelb
$ThresholdSessionRed     = 14   # Sessions über X = rot
$ThresholdSessionYellow  = 11   # Sessions über X = gelb
$EnableMedicoCheck       = $true     # Medico-Abfrage ein/aus
$ThrottleLimit           = 20        # Parallele Server-Abfragen (1–32 empfohlen)
```

**Einfach die Zahlen anpassen und das Skript erneut ausführen!**

### Beispiel: Strengere CPU-Schwelle

```powershell
$ThresholdCpuYellow = 60   # 🟡 ab 60% gelb statt 75%
$ThresholdCpuRed    = 80   # 🔴 ab 80% rot statt 90%
```

### Beispiel: Medico deaktivieren

```powershell
$EnableMedicoCheck = $false   # Medico-Abfrage wird übersprungen, Spalte ausgeblendet
```

### Beispiel: Mehr parallele Server-Abfragen

```powershell
$ThrottleLimit = 25   # Parallel 25 Server statt 15 (bei leistungsstarkem Computer)
```

---
## 🏗️ Technischer Ablauf

```mermaid
flowchart TD
    A[Start] --> B[AD-Abfrage: Computer in OU]
    B --> C{Für jeden Server parallel}
    C --> D[Get-WinEvent: Application Error/Hang]
    C --> E[Get-WinEvent: Application Popup]
    C --> F[Get-WinEvent: Service Control Manager]
    C --> G[Get-WinEvent: Resource Exhaustion]
    C --> H[WMI: Speicherplatz D:]
    C --> I[Invoke-Command: mcsdif.vhdx + Medico]
    C --> J[WMI: Arbeitsspeicher]
    C --> K[WMI: CPU-Auslastung]
    C --> L[WMI: Pagefile]
    C --> M[Get-Service: FSLogix-Dienste]
    D & E & F & G & H & I & J & K & L & M --> N[Ergebnisse sammeln]
    N --> O[HTML generieren]
    O --> P[Datei schreiben + Browser öffnen]
    P --> Q{Interval > 0?}
    Q -->|Ja| R[Sleep Interval Min.]
    R --> C
    Q -->|Nein| S[Ende]
```

---

## ⚠️ Bekannte Einschränkungen

- **WinRM / Remoting** muss auf den Zielservern aktiviert sein (für `Get-WinEvent` und `Invoke-Command`)
- Der ausführende Benutzer benötigt **Leseberechtigung** für die Eventlogs der Zielserver
- Bei Firewall-blockierten Servern erscheint eine Warnung, der Report wird trotzdem erstellt
- Die `mcsdif.vhdx`-Abfrage setzt voraus, dass die Datei unter `D:\mcsdif.vhdx` liegt
- Medico-Abfrage: `Y:\updateservice.log` muss existieren; kann per `$EnableMedicoCheck = $false` ausgeschaltet werden

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
