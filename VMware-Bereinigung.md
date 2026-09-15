# 🧹 VMware-Bereinigung

Das **VMware-Bereinigungs-Tool** (`VMware_Cleanup_GUI.ps1`, **v2.1**) entfernt
hinterlassene VMware Tools Komponenten von einem Windows-System – ideal vor oder
nach einer Migration von VMware zu Hyper-V.

> **Autor:** Rocco Ammon · **Stand:** 2026-09-14 · **Getestet:** Windows Server 2016, 2019, 2022

---

## 🚀 Schnellstart

```powershell
# Als Administrator ausführen (startet sich bei Bedarf automatisch mit UAC neu)
.\VMware\VMware_Cleanup_GUI.ps1
```

---

## 🔍 Was wird gefunden?

Das Tool durchsucht das System nach folgenden VMware-Komponenten:

| Typ | Beschreibung |
|-----|-------------|
| **Dienste** | VMTools, VMwareToolsService, VGAuthService, VMwareCAF, vmvss, vm3dservice, … |
| **Registry** | `HKLM:\SOFTWARE\VMware, Inc.`, Installer-Reste, Uninstall-Einträge |
| **Dateien** | `C:\Program Files\VMware`, `Common Files\VMware`, `ProgramData\VMware` |
| **Programme** | Uninstall-Einträge inkl. MSI-Installer-Reste (Products/Features/UserData) |
| **Treiber** | Alle Treiber im Treiberspeicher (`pnputil /enum-drivers`), deren Hersteller VMware ist |
| **Geräte** | PnP-Geräte wie "VMware SVGA 3D", "vmxnet3", etc. (inkl. Ghost-Geräte über Enum-Registry-Scan) |

---

## 🖥️ Betriebssystem-Erkennung

Das Tool erkennt beim Start das Betriebssystem inkl. Build-Nummer und zeigt es in
GUI und Log an. Davon hängt die Geräte-Entfernung ab:

| Build | Server | `pnputil /remove-device` |
|-------|--------|--------------------------|
| ≥ 19041 | Server 2022 | ✅ verfügbar |
| 17763 | Server 2019 | ❌ nicht verfügbar → Registry-Weg |
| 14393 | Server 2016 | ❌ nicht verfügbar → Registry-Weg |

---

## 🗑️ Geräte-Entfernung (versionsabhängige Kaskade)

Pro Gerät werden mehrere Wege nacheinander versucht, bis einer greift:

1. **`pnputil /remove-device`** – nur ab Build 19041 (Server 2022); Server 2016/2019 kennen den Schalter nicht
2. **`Disable-PnpDevice`** – deaktiviert noch vorhandene Geräte, damit der Enum-Key freigegeben wird
3. **Enum-Registry-Key** – für Ghost-Geräte und Server 2016/2019. Die Keys unter `HKLM\SYSTEM\CurrentControlSet\Enum` gehören SYSTEM/TrustedInstaller → Besitzübernahme per `SeTakeOwnershipPrivilege`, dann rekursives Löschen
4. **`reg delete /f`** – letzter Fallback

---

## 📁 Datei-Entfernung (Kaskade)

1. **`Remove-Item`** – normaler Löschversuch
2. **`takeown` + `icacls`** – Besitzübernahme per SID, danach erneut löschen
3. **Prozesse beenden** – Prozesse, die DLLs aus dem Pfad geladen haben (z.B. `WmiPrvSE` mit `vmStatsProvider.dll`); erfordert `SeDebugPrivilege`
4. **Datei für Datei** – tiefste Pfade zuerst, jeweils mit Besitzübernahme
5. **`PendingFileRenameOperations`** – verbleibende gesperrte Dateien werden zum Löschen beim nächsten Neustart vorgemerkt

---

## 🛡️ Hyper-V-Schutz

**Hyper-V / Microsoft-Virtualisierungs-Komponenten werden automatisch erkannt und geschützt.**

- Geschützte Komponenten werden in der GUI **grün** markiert
- Sie können **nicht** ausgewählt oder gelöscht werden
- Die Schutzliste umfasst u.a.: `vmms`, `vmcompute`, `vmic*`, `HvHost`, `vmbus`, `storvsp`, `Hyper-V`, `Microsoft Virtual`, `VHD`, …

---

## 🖱️ Bedienung

1. **GUI starten** – alle VMware-Komponenten werden automatisch gesucht und aufgelistet
2. **Auswahl treffen** – nicht geschützte Komponenten sind standardmäßig vorausgewählt
   - „Alle auswählen" / „Auswahl aufheben" Buttons
3. **„Ausgewählte löschen"** klicken – die Bereinigung startet sofort (ohne Rückfrage)
4. **Ergebnis** – Zusammenfassung mit Anzahl gelöschter/fehlgeschlagener Komponenten

---

## 📝 Logging

Jede Ausführung erzeugt eine detaillierte Log-Datei auf dem **Desktop**:

```
VMware_Cleanup_yyyyMMdd_HHmmss.log
```

Das Log protokolliert:
- Alle gefundenen Komponenten (mit Status, Starttyp, Klasse)
- Jeden Löschvorgang einzeln (Erfolg/Fehler)
- Beendete VMware-Prozesse (z.B. `vmtoolsd.exe`)
- Fehlgeschlagene Dateien (z.B. gesperrte DLLs)

---

## ⚙️ Voraussetzungen

| Anforderung | Details |
|------------|---------|
| **PowerShell** | Windows PowerShell 5.1 oder höher |
| **Rechte** | Administratorrechte (Auto-UAC-Neustart eingebaut) |
| **System** | Windows 10/11, Windows Server 2016, 2019, 2022 |

---

## ⚠️ Hinweise

- VMware Tools sollte idealerweise vorher über **„Programme und Features"** deinstalliert werden
- Dieses Tool beseitigt ausschließlich die **hinterlassenen Reste**
- Nach der Bereinigung wird ein **Neustart** empfohlen, damit Windows entfernte Ghost-Geräte endgültig aus dem Geräte-Manager austrägt
- Gesperrte Dateien (z.B. durch laufende Prozesse) werden zum Löschen beim nächsten Neustart vorgemerkt und im Log vermerkt

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
