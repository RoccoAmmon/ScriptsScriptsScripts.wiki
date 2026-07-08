# ⚙️ Voraussetzungen

Damit alle Skripte reibungslos laufen, solltest du folgendes beachten:

---

## 🖥️ Systemanforderungen

| Anforderung | Details |
|------------|---------|
| **Betriebssystem** | Windows Server 2016 / 2019 / 2022 oder Windows 10 / 11 |
| **PowerShell-Version** | Windows PowerShell **5.1** oder höher (kein PowerShell Core nötig) |
| **Administratorrechte** | Für die meisten Skripte **zwingend erforderlich** |
| **Ausführungsrichtlinie** | `RemoteSigned` oder `Bypass` (`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`) |

---

## 📦 Erforderliche PowerShell-Module

### ActiveDirectory-Modul (für System-Status-Report)

Das `ActiveDirectory`-Modul wird benötigt, um Computer in einer OU zu suchen.

**Installation unter Windows Server:**
```powershell
# RSAT AD-Tools installieren
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

**Installation unter Windows 10/11:**
```powershell
# RSAT AD-Modul aktivieren (optional, je nach Edition)
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0

# Oder über „Windows-Features aktivieren" → RSAT → AD DS-Tools
```

### Citrix PVS-Komponenten (für PVS-Optimierung)

Für die PVS-Optimierung werden **keine** zusätzlichen Citrix-Module benötigt.
Das Skript arbeitet ausschließlich mit nativen Windows-Cmdlets (`Get-NetAdapter`,
`Set-NetAdapterAdvancedProperty`, WMI, Registry).

---

## 🌐 WinRM / Remoting (für System-Status-Report)

Der System-Status-Report greift per **WinRM** auf die Zielserver zu:

```powershell
# WinRM-Status prüfen
Test-WSMan -ComputerName <Server>

# WinRM auf Zielservern aktivieren (falls nicht aktiv)
Enable-PSRemoting -Force
```

> ⚠️ Der ausführende Benutzer benötigt **Leseberechtigung** für die EventLogs der Zielserver.
> In der Regel reichen Mitgliedschaft in „Event Log Readers" oder lokale Administratorrechte.

---

## 📝 Encoding & Dateiformat

> ⚠️ **Skripte immer als UTF-8-BOM speichern!**

Windows PowerShell 5.1 erwartet bei Skripten mit Umlauten oder Sonderzeichen (ä, ö, ü, ß)
eine **UTF-8-Encoding mit BOM** (Byte Order Mark). Ohne BOM werden Umlaute falsch dargestellt.

**In VS Code einstellen:**
1. `Datei → Speichern unter...`
2. Encoding: **UTF-8 with BOM** auswählen

**In PowerShell prüfen:**
```powershell
# Prüfen, ob eine Datei UTF-8-BOM hat
$bytes = Get-Content -Path .\skript.ps1 -Encoding Byte -TotalCount 3
if ($bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF) {
    Write-Host "UTF-8-BOM erkannt" -ForegroundColor Green
} else {
    Write-Host "Kein UTF-8-BOM!" -ForegroundColor Red
}
```

---

## 🔧 PowerShell-Ausführungsrichtlinie

Falls die Skriptausführung blockiert wird:

```powershell
# Aktuelle Richtlinie prüfen
Get-ExecutionPolicy

# Für die aktuelle Session lockern
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

# Dauerhaft für den aktuellen Benutzer
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## 📋 Checkliste vor der ersten Ausführung

- [ ] PowerShell 5.1+ installiert?
- [ ] Als Administrator angemeldet?
- [ ] ActiveDirectory-Modul verfügbar? (für System-Status-Report)
- [ ] WinRM auf Zielservern aktiviert? (für System-Status-Report)
- [ ] Ausführungsrichtlinie gesetzt?
- [ ] Skripte mit UTF-8-BOM gespeichert?
- [ ] Firewall-Regeln für Remote-Events prüfen (Port 5985/5986)

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
