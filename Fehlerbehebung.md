# 🐛 Fehlerbehebung

**Häufige Probleme und Lösungen** für die Skripte aus der ScriptsScriptsScripts-Sammlung.

---

## ❌ „Get-ADComputer“ wird nicht als Cmdlet erkannt

**Ursache:** Das ActiveDirectory-Modul ist nicht installiert oder geladen.

**Lösung:**
```powershell
# Modul installieren (RSAT)
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0

# Modul manuell laden
Import-Module ActiveDirectory

# Prüfen, ob das Modul verfügbar ist
Get-Module -ListAvailable -Name ActiveDirectory
```

---

## ❌ „Get-WinEvent“ – Zugriff verweigert / Keine Berechtigung

**Ursache:** Der ausführende Benutzer hat keine Leseberechtigung auf den Eventlog des Zielservers.

**Lösung:**
- Benutzer in die lokale Gruppe **„Event Log Readers“** auf den Zielservern aufnehmen
- Oder: Benutzer muss lokaler **Administrator** auf den Zielservern sein
- WinRM-Konfiguration prüfen: `Test-WSMan -ComputerName <Server>`

---

## ❌ „Der RPC-Server ist nicht verfügbar“ / WinRM-Fehler

**Ursache:** WinRM ist auf dem Zielserver nicht aktiviert oder wird von der Firewall blockiert.

**Lösung:**
```powershell
# WinRM auf dem Zielserver aktivieren (vor Ort oder per GPO)
Enable-PSRemoting -Force

# Firewall-Regel prüfen
netsh advfirewall firewall show rule name="Windows Remote Management (HTTP-In)"

# Verbindung testen
Test-WSMan -ComputerName <Server>
```

---

## ❌ Skript wird nicht ausgeführt – „Ausführung von Skripten ist deaktiviert“

**Ursache:** Die PowerShell-Ausführungsrichtlinie blockiert die Skriptausführung.

**Lösung:**
```powershell
# Für die aktuelle Session
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

# Dauerhaft für den aktuellen Benutzer
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## ❌ Umlaute werden falsch dargestellt (ä, ö, ü, ß)

**Ursache:** Die Datei wurde ohne UTF-8-BOM gespeichert.

**Lösung:**
- In VS Code: `Datei → Speichern unter...` → Encoding: **UTF-8 with BOM**
- Oder per PowerShell konvertieren:
```powershell
$content = Get-Content -Path .\skript.ps1 -Raw
[System.IO.File]::WriteAllText((Resolve-Path .\skript.ps1), $content, [System.Text.UTF8Encoding]::new($true))
```

---

## ❌ PVS-Optimierung: „Keine physischen Netzwerkadapter gefunden“

**Ursache:** Das Skript erwartet mindestens einen physischen, aktiven Netzwerkadapter.

**Lösung:**
- Prüfen, ob der Adapter physisch ist: `Get-NetAdapter -Physical`
- Prüfen, ob der Adapter aktiv ist (Status = Up): `Get-NetAdapter -Physical | Where-Object Status -eq Up`
- Bei virtuellen Maschinen: Den VM-Netzwerkadapter prüfen

---

## ❌ Rollback: „Keine Sicherungsdatei gefunden“

**Ursache:** Die Backup-Datei `C:\ScriptLog\PVS2507_Backup.json` existiert nicht.

**Lösung:**
- Prüfen, ob das Skript zuvor erfolgreich durchgelaufen ist
- Prüfen, ob das Verzeichnis `C:\ScriptLog` existiert
- Manuell prüfen: `Test-Path C:\ScriptLog\PVS2507_Backup.json`

---

## ❌ System-Status-Report: „Keine Computer in der OU gefunden“

**Ursache:** Die angegebene `-SearchBase` enthält keine Computer oder der DN ist falsch.

**Lösung:**
```powershell
# Prüfen, ob Computer in der OU existieren
Get-ADComputer -Filter 'enabled -eq "true"' -SearchBase "OU=Servers,DC=domain,DC=local" | Select-Object Name

# OU-Struktur anzeigen
Get-ADOrganizationalUnit -Filter * -Properties DistinguishedName | Select-Object DistinguishedName
```

---

## ❌ HTML-Report wird nicht automatisch geöffnet

**Ursache:** Der Standardbrowser ist nicht richtig konfiguriert oder die Datei ist blockiert.

**Lösung:**
- HTML-Datei manuell öffnen: `.\SystemStatusReport.html`
- Bei blockierten HTML-Dateien: Rechtsklick → Eigenschaften → **„Zulassen“** (Zone-Identifier entfernen)
- Oder per PowerShell: `Unblock-File -Path .\SystemStatusReport.html`

---

## ❌ „Add-Type: Die Assembly ‚System.Windows.Forms‘ wurde nicht gefunden“

**Ursache:** Das Skript läuft in PowerShell Core (v7+), wo Windows Forms nicht verfügbar ist.

**Lösung:**
- Das Skript **zwingend in Windows PowerShell 5.1** ausführen
- Prüfen: `$PSVersionTable.PSVersion`
- Windows PowerShell starten: `powershell.exe` (nicht `pwsh.exe`)

---

## 📞 Support

Bei weiteren Problemen bitte ein **Issue** im GitLab-Repository eröffnen mit:
1. Fehlerbeschreibung
2. PowerShell-Version (`$PSVersionTable.PSVersion`)
2. Betriebssystem
3. Fehlermeldung (möglichst vollständig)
4. Ausgeführte Befehle

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>