# 📊 System-Status Application-Fehler-Report

**Skript:** `Citrix/System-Status-Application-Fehler-Report.ps1`  
**Version:** 1.10 · **Autor:** Rocco Ammon

---

## 📋 Übersicht

Dieses Skript sammelt von **allen Servern einer Active Directory OU** die relevanten
Eventlog-Einträge und exportiert sie als übersichtliche, **interaktive HTML-Datei**.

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

Für jeden Server werden drei Metriken als **Ampel** dargestellt:

| Metrik | Quelle | Ampel-Schwellwerte |
|--------|--------|-------------------|
| **Freier Speicherplatz D:** | WMI `Win32_LogicalDisk` | 🟢 ≥20% · 🟡 10–20% · 🔴 <10% |
| **Größe `mcsdif.vhdx`** | Dateisystem (Invoke-Command) | 🟢 ≤20 GB · 🟡 20–30 GB · 🔴 >30 GB |
| **Freier Arbeitsspeicher** | WMI `Win32_OperatingSystem` | 🟢 ≥20% · 🟡 10–20% · 🔴 <10% |
| **CPU-Auslastung** | WMI `Win32_Processor` (LoadPercentage) | 🟢 <75% · 🟡 75–90% · 🔴 ≥90% |
| **Auslagerungsdatei** | WMI `Win32_PageFileUsage` | 🟢 <75% · 🟡 75–90% · 🔴 ≥90% |
| **FSLogix-Dienste** | `Get-Service` (DisplayName *FSLogix*) | 🟢 Running · 🔴 Stopped |

> 💡 Die `mcsdif.vhdx` ist die Write-Cache-Datei von Citrix PVS. Eine stark wachsende Datei
> deutet auf viele Schreibzugriffe hin – möglicherweise ein Hinweis auf ein Problem.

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
| **� CPU-Ampel** | CPU-Auslastung pro Server mit Ampel (grün/gelb/rot) |
| **💾 Pagefile-Ampel** | Auslagerungsdatei-Belegung mit Ampel |
| **🛡️ FSLogix-Status** | Dienststatus farbig (Running=grün, Stopped=rot) |
| **�🔇 Browser-Piepton** | Audio-Benachrichtigung bei neuen Event-Einträgen |
| **⏱ Countdown** | Im Intervall-Modus: Anzeige der Zeit bis zur nächsten Aktualisierung |
| **🔄 Auto-Refresh** | Meta-Refresh-Tag aktualisiert die Seite automatisch |

---

## 🚀 Verwendung

### Einmaliger Report (letzte 7 Tage)

```powershell
.\Citrix\System-Status-Application-Fehler-Report.ps1 `
    -SearchBase "OU=Servers,DC=domain,DC=local"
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
| `-SearchBase` | ✅ | `string` | – | DistinguishedName der OU (z. B. `OU=Servers,DC=domain,DC=local`) |
| `-OutputPath` | ❌ | `string` | `SystemStatusReport.html` | Vollständiger Pfad zur Ausgabe-HTML |
| `-DaysBack` | ❌ | `int` | `7` | Nur Einträge der letzten X Tage |
| `-Interval` | ❌ | `int` | `0` | Intervall in Minuten (0 = einmalig, >0 = Dauerbetrieb) |

---

## 🏗️ Technischer Ablauf

```mermaid
flowchart TD
    A[Start] --> B[AD-Abfrage: Computer in OU]
    B --> C{Für jeden Server}
    C --> D[Get-WinEvent: Application Error/Hang]
    C --> E[Get-WinEvent: Application Popup]
    C --> F[Get-WinEvent: Service Control Manager]
    C --> G[Get-WinEvent: Resource Exhaustion]
    C --> H[WMI: Speicherplatz D:]
    C --> I[Invoke-Command: mcsdif.vhdx]
    C --> J[WMI: Arbeitsspeicher]
    D & E & F & G & H & I & J --> K[HTML generieren]
    K --> L[Datei schreiben + Browser öffnen]
    L --> M{Interval > 0?}
    M -->|Ja| N[Sleep Interval Min.]
    N --> C
    M -->|Nein| O[Ende]
```

---

## ⚠️ Bekannte Einschränkungen

- **WinRM / Remoting** muss auf den Zielservern aktiviert sein (für `Get-WinEvent` und `Invoke-Command`)
- Der ausführende Benutzer benötigt **Leseberechtigung** für die Eventlogs der Zielserver
- Bei Firewall-blockierten Servern erscheint eine Warnung, der Report wird trotzdem erstellt
- Die `mcsdif.vhdx`-Abfrage setzt voraus, dass die Datei unter `D:\mcsdif.vhdx` liegt

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
