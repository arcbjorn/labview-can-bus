# LabVIEW CAN Bus Toolkit

CAN Bus Kommunikations-Bibliothek für Automotive und Industrie-Anwendungen.

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- CAN 2.0A und 2.0B Unterstützung
- Standard und Extended Identifier
- Flexible Baudrate (bis 1 Mbit/s)
- Nachrichten-Filterung
- Fehlerbehandlung und Diagnose

## Unterstützte Hardware

- NI-CAN Hardware (PCI/PCIe/USB)
- PEAK PCAN-USB
- Vector CANcaseXL
- Kvaser Interfaces
- IXXAT USB-to-CAN

## VIs

### CAN_Init.vi
Initialisiert CAN-Schnittstelle

**Eingänge:**
- Interface Name
- Baudrate (125k, 250k, 500k, 1000k)
- ID-Typ (Standard 11-bit / Extended 29-bit)

**Ausgänge:**
- Session Handle
- Error

### CAN_Send.vi
Sendet CAN-Nachricht

**Eingänge:**
- Session Handle
- Identifier (Hex)
- Daten (bis 8 Bytes)
- RTR Flag

**Ausgänge:**
- Timestamp
- Error

### CAN_Receive.vi
Empfängt CAN-Nachrichten

**Eingänge:**
- Session Handle
- Timeout (ms)
- Filter (optional)

**Ausgänge:**
- Identifier
- Daten
- DLC (Data Length Code)
- Timestamp
- Error

### CAN_Filter.vi
Konfiguriert Nachrichtenfilter

**Eingänge:**
- Session Handle
- Filter-ID
- Filter-Maske
- Filter aktivieren

## CAN Frame-Format

### Standard-Frame (CAN 2.0A)
```
┌────────┬────┬───┬───┬──────┬─────┐
│11-bit  │RTR │IDE│r0 │ DLC  │Data │
│Identifier│  │   │   │0-8   │0-8B │
└────────┴────┴───┴───┴──────┴─────┘
```

### Extended-Frame (CAN 2.0B)
```
┌────────┬────┬───┬───┬──────┬─────┐
│29-bit  │RTR │IDE│r0 │ DLC  │Data │
│Identifier│  │   │r1 │0-8   │0-8B │
└────────┴────┴───┴───┴──────┴─────┘
```

## Baudrate-Tabellen

| Baudrate | Verwendung |
|----------|------------|
| 10 kbit/s | Legacy, lange Leitungen |
| 20 kbit/s | Legacy |
| 50 kbit/s | Nutzfahrzeuge |
| 125 kbit/s| Automotive Standard |
| 250 kbit/s| Maschinen, Robotik |
| 500 kbit/s| Automotive High-Speed |
| 1000 kbit/s| Automotive, maximale Geschwindigkeit |

## Verwendung

### Einfaches Senden
```
1. CAN_Init.vi
   - Interface: "CAN0"
   - Baudrate: 500 kbit/s

2. CAN_Send.vi
   - ID: 0x123
   - Daten: [0x01, 0x02, 0x03]
```

### Empfangen mit Filter
```
1. CAN_Init.vi

2. CAN_Filter.vi
   - Filter-ID: 0x100
   - Maske: 0x700 (nur IDs 0x100-0x1FF)

3. CAN_Receive.vi (in Schleife)
   - Timeout: 1000 ms
```

## Identifier-Bereiche

### Standard (11-bit)
- Bereich: 0x000 - 0x7FF (0-2047)
- Beispiel: 0x123 (Motor-Drehzahl)

### Extended (29-bit)
- Bereich: 0x00000000 - 0x1FFFFFFF
- Beispiel: 0x18FF1234 (J1939 PGN)

## Filter und Masken

### Maskierung
```
Filter-ID:   0x100
Maske:       0x700
Akzeptiert:  0x100 - 0x1FF

Berechnung:
  (Empfangene ID & Maske) == (Filter-ID & Maske)
```

### Mehrere Filter
- Bis zu 32 Filter pro Interface
- UND-Verknüpfung möglich
- ODER-Verknüpfung möglich

## Fehlerbehandlung

### CAN Errors
- **Bus Off**: Zu viele Fehler, Bus deaktiviert
- **Error Warning**: Fehler-Counter erhöht
- **Error Passive**: Reduzierte Sendepriorität
- **ACK Error**: Keine Bestätigung vom Bus

### Recovery
```
Fehler erkannt → Bus Off
↓
Warte 128 * 11 Bit-Zeiten
↓
Automatischer Neustart
```

## Diagnose

### Error Counters
- Transmit Error Counter (TEC)
- Receive Error Counter (REC)
- Bus Load (%)

### Statistiken
- Gesendete Nachrichten
- Empfangene Nachrichten
- Verlorene Nachrichten
- Error-Frames

## CAN Higher Layer Protocols

### CANopen
- Device Profile
- Object Dictionary
- SDO/PDO

### J1939
- Nutzfahrzeuge
- 29-bit Extended IDs
- Parameter Group Numbers (PGN)

### DeviceNet
- Industrie-Automation
- Predefined Master/Slave Sets

## Performance

- **Maximale Nachrichten/s**: 8000 @ 1 Mbit/s
- **Bus-Load**: bis 80% empfohlen
- **Latenz**: < 1 ms typisch
- **Jitter**: < 100 µs

## Systemanforderungen

- LabVIEW 2017 oder höher
- NI-CAN Treiber (für NI Hardware)
- Kompatible CAN-Hardware
- Windows 7/8/10

## Anwendungen

### Automotive
- ECU-Entwicklung
- Fahrzeugdiagnose (OBD-II)
- HIL-Testing
- Gateway-Entwicklung

### Industrie
- Maschinen-Steuerung
- Roboter-Kommunikation
- Sensor-Netzwerke
- Gebäudeautomation

## Troubleshooting

- **Keine Kommunikation**: Baudrate, Termierung prüfen
- **Bus Off**: Verkabelung, Termination checken
- **Viele Errors**: Baudrate-Einstellung, Clock-Synchronisation
- **ACK Errors**: Mindestens 2 Knoten am Bus erforderlich

## Best Practices

### Termination
- 120Ω Widerstände an beiden Bus-Enden
- Maximale Buslänge beachten (40m @ 1Mbit/s)

### Nachrichtenpriorität
- Niedrige ID = höhere Priorität
- Kritische Nachrichten: niedrige IDs (0x000-0x0FF)

### Error Handling
- Error Cluster durchreichen
- Retry-Mechanismus implementieren
- Logging von Fehlern

## Erweiterungen

- DBC-Datei Import
- Signal-Mapping
- Trace-Aufzeichnung
- Replay-Funktionalität
- CAN FD Unterstützung
