# 🖥️ Citrix PVS Optimierung

**Skript:** `Citrix/Optimierung_Citrix_PVS.ps1`  
**Version:** 4.8 · **Autor:** Rocco Ammon

---

## 📋 Übersicht

Dieses Skript führt eine umfassende Netzwerk- und Windows-Optimierung für **Citrix PVS Target Devices**
durch. Es ist speziell für PVS-Umgebungen konzipiert, in denen Target Devices im RAM-Cache-Modus
betrieben werden und eine minimale Netzwerk- und Systemlatenz entscheidend ist.

Das Skript ist mit einer modernen **WinForms-GUI** ausgestattet, die ein farbiges Live-Log anzeigt,
erstellt vorab eine vollständige Sicherung des Ausgangszustands und bietet einen **vollständigen
Rollback** – alle Änderungen können mit einem Klick rückgängig gemacht werden.

---

## ⚙️ Detaillierte Funktionen

### 1. 🔌 Netzwerkadapter-Optimierung

Deaktiviert folgende Offload-Features auf allen **physischen, aktiven** Netzwerkadaptern:

| Feature | Effekt |
|---------|--------|
| **IPv4 Checksum Offload** | Verhindert Hardware-Checksummen-Fehler in PVS-Umgebungen |
| **TCP Checksum Offload (IPv4)** | Reduziert Netzwerkprobleme bei hoher I/O-Last |
| **TCP Checksum Offload (IPv6)** | Gleicher Grund – auch für IPv6-Verbindungen |
| **UDP Checksum Offload (IPv4)** | Wichtig für PVS-Streaming (UDP-basiert) |
| **UDP Checksum Offload (IPv6)** | Auch für IPv6-UDP |
| **Jumbo Packet** | Wird auf Standard-MTU (1514) zurückgesetzt, um Fragmentierungsprobleme zu vermeiden |

### 2. 💤 NIC-Energieverwaltung deaktivieren (3-stufig)

Das Skript verwendet eine **robuste 3-Stufen-Strategie**, um die Energieverwaltung des
Netzwerkadapters zu deaktivieren – falls eine Methode fehlschlägt, wird automatisch die
nächste versucht:

| Stufe | Methode | Neustart nötig? |
|------|---------|:---:|
| 1 | **WMI** `MSPower_DeviceEnable` → `Enable = false` | ❌ Nein |
| 2 | **Registry** `IdleInWorkingState = 0` | ✅ Ja |
| 3 | **Cmdlet** `Disable-NetAdapterPowerManagement` | ❌ Nein |

### 3. 🌐 IPv6 deaktivieren

Deaktiviert die **TCP/IPv6-Bindung** (`ms_tcpip6`) auf allen aktiven Adaptern.
In den meisten PVS-Umgebungen wird IPv6 nicht benötigt und kann Störungen verursachen.

### 4. 🏷️ NetBIOS über TCP/IP deaktivieren

Setzt `TcpipNetbiosOptions = 2` (deaktiviert). Reduziert Broadcast-Verkehr und
verbessert die Netzwerksicherheit.

### 5. 🌍 Globales TCP Task Offload deaktivieren

```powershell
Set-NetOffloadGlobalSetting -TaskOffload Disabled
```
Deaktiviert hardwaregestütztes Task Offload auf Systemebene.

### 6. ⚡ Energieplan auf Höchstleistung

```powershell
powercfg /setactive SCHEME_MIN
```
Stellt sicher, dass keine Energiesparmaßnahmen die Performance beeinträchtigen.

### 7. 💤 Ruhezustand deaktivieren

```powershell
powercfg /hibernate off
```
Verhindert unerwartete Ruhezustands-Ereignisse auf Servern.

---

## 🖼️ GUI-Beschreibung

Die grafische Oberfläche wird mit **Windows Forms** erstellt und bietet:

| Element | Beschreibung |
|---------|-------------|
| **▶ Optimierung starten** | Grüner Button – startet die Optimierung |
| **↺ Rollback** | Oranger Button – stellt den Originalzustand aus dem Backup wieder her |
| **Log leeren** | Weißer Button – leert das Live-Log |
| **Live-Changelog** | Farbige `RichTextBox` mit Echtzeit-Logging |

**Farbcodierung im Log:**
- 🟢 Grün = Erfolg (`SUCCESS`)
- 🟠 Orange = Warnung (`WARN`)
- 🔴 Rot = Fehler (`ERROR`)
- 🔵 Dunkelgrau = Info (`INFO`)

---

## 🚀 Verwendung

```powershell
# Als Administrator ausführen!
.\Citrix\Optimierung_Citrix_PVS.ps1
```

> ⚠️ **Wichtig:** Das Skript muss zwingend als **Administrator** gestartet werden.
> IP, Domäne und Servername sind bereits vorkonfiguriert und müssen nicht angepasst werden.

---

## 📁 Log- & Backup-Dateien

| Datei | Pfad | Zweck |
|-------|------|-------|
| Log | `C:\ScriptLog\PVS2507_Optimierung.log` | Ausführliches Log aller Schritte |
| Backup | `C:\ScriptLog\PVS2507_Backup.json` | JSON-Sicherung aller Originalwerte (für Rollback) |

Das Log-Verzeichnis `C:\ScriptLog` wird automatisch erstellt, falls es nicht existiert.

---

## ↩️ Rollback

Der Rollback stellt **alle** geänderten Einstellungen wieder her:

- ✅ Offload-Eigenschaften (Originalwerte)
- ✅ IPv6-Bindung (wieder aktiviert, falls vorher aktiv)
- ✅ NetBIOS-Einstellungen
- ✅ NIC-Energieverwaltung (WMI)
- ✅ Registry `IdleInWorkingState` (Originalwert oder entfernt)
- ✅ TCP Task Offload (global)
- ✅ Energieplan (Originalplan)
- ✅ Ruhezustand (wieder aktiviert)

> ℹ️ **Hinweis:** Für einige Registry-Änderungen ist ein **Neustart** erforderlich.
> Das Skript weist im Log darauf hin.

---

## 🔧 Technische Details

### Backup-Struktur (JSON)

```json
{
  "Zeitstempel": "2025-07-09 14:30:00",
  "Computername": "PVS-TARGET-01",
  "Adapter": {
    "Adapter-Name": {
      "Offloads": {
        "IPv4 Checksum Offload": "Enabled"
      },
      "IPv6": true,
      "NetBIOS": 0
    }
  },
  "TCP_TaskOffload": "Enabled",
  "Energieplan": "GUID-des-Originalplans",
  "Ruhezustand": true
}
```

---

<sub>© Rocco Ammon · MIT-Lizenz</sub>
