# Reverse Engineering Results

[Google Spreadsheets Parameter Table](https://docs.google.com/spreadsheets/d/1W-oVek6CUZ5GJo_8_TkeF2YykQjmGvg-QrWh0w_4kFQ/edit?usp=sharing)

## Beobachtungen bei manueller Verstellung

```

Beobachtetet Rückgaben der Heizung bei manueller Eingabe an der Heizung
(mit installiertem Mischermodul FM 241)
Stand 10-01-2023 (qs)

Einstellung Frost ab = 4
Parameter 0x0015: (Data: 6, 0x03 01 04 65 00 05 )
Parameter 0x0031: (Data: 6, 0x65 65 65 00 00 04 )
Parameter 0x004D: (Data: 6, 0x03 00 04 65 01 05 )
Parameter 0x0069: (Data: 6, 0x65 65 65 04 00 04 )
Einstellung Frost ab = 5
Parameter 0x0015: (Data: 6, 0x03 01 05 65 00 05 )
Parameter 0x0031: (Data: 6, 0x65 65 65 00 00 05 )
Parameter 0x004D: (Data: 6, 0x03 00 05 65 01 05 )
Parameter 0x0069: (Data: 6, 0x65 65 65 04 00 05 )

Gebäude = 2
Parameter 0x0070: (Data: 6, 0xF6 65 01 06 65 65 )
Gebäude = 3
Parameter 0x0070: (Data: 6, 0xF6 65 02 06 65 65 )

Pumpenlogik = 40
Parameter 0x00A1: (Data: 6, 0x28 05 65 65 65 09 )
Pumpenlogik = 20
Parameter 0x00A1: (Data: 6, 0x14 05 65 65 65 09 )

Max_Aus = 75
Parameter 0x009A: (Data: 6, 0x65 01 65 4B 05 0C )
Max_Aus = 80
Parameter 0x009A: (Data: 6, 0x65 01 65 50 05 0C )

Abgas = 50
Parameter 0x00A1: (Data: 6, 0x14 05 65 65 65 0A )
'Fehler Abgasfuehler': Sending state ON
Parameter 0xAA42: (Data: 1, 0x01 )
'Alarm HK2 Vorlauffuehler': Sending state OFF
'Alarm Brenner': Sending state OFF
'Alarm Kesselvorlauffuehler': Sending state OFF
'Alarm Abgasfuehler': Sending state ON
Parameter 0x0300: (Data: 7, 0x37 13 23 00 FF FF FF )
Parameter 0x0307: (Data: 7, 0x00 FF FF FF FF FF FF )
Parameter 0x030E: (Data: 7, 0x00 FF FF FF FF FF FF )
Parameter 0x0315: (Data: 7, 0x00 FF FF FF FF FF FF )

Abgas = AUS
Parameter 0x00A1: (Data: 6, 0x14 05 65 65 65 09 )
Parameter 0x8830: (Data: 1, 0x00 )
'Fehler Abgasfuehler': Sending state OFF
Parameter 0xAA42: (Data: 1, 0x00 )
'Alarm Abgasfuehler': Sending state OFF
Parameter 0x0300: (Data: 7, 0x37 13 23 00 13 25 00 )
Parameter 0x0307: (Data: 7, 0x00 FF FF FF FF FF FF )
Parameter 0x030E: (Data: 7, 0x00 FF FF FF FF FF FF )
Parameter 0x0315: (Data: 7, 0x00 FF FF FF FF FF FF )

HK1 Heizsystem = Heizkörper
Parameter 0x001C: (Data: 6, 0x0C 03 01 65 65 65 )
HK1 Heizsystem = Keins
Parameter 0x001C: (Data: 6, 0x0C 03 00 65 65 65 )

HK1 Auslegung = 76
Parameter 0x000E: (Data: 6, 0x01 04 5A 05 4C 65 )
HK1 Auslegung = 75
Parameter 0x000E: (Data: 6, 0x01 04 5A 05 4B 65 )

HK1 Fernb = AN
Parameter 0x0031: (Data: 6, 0x65 65 65 00 01 05 )
HK1 Fernb = AUS
Parameter 0x0031: (Data: 6, 0x65 65 65 00 00 05 )

HK1 Absenkart = Reduziert
Parameter 0x001C: (Data: 6, 0x0C 01 01 65 65 65 )
HK1 Absenkart = Aussenhalt
Parameter 0x001C: (Data: 6, 0x0C 03 01 65 65 65 )

HK1 Offset = 2
Parameter 0x0031: (Data: 6, 0x65 65 65 04 00 05 )
HK1 Offset = 1
Parameter 0x0031: (Data: 6, 0x65 65 65 02 00 05 )
HK1 Offset = 0
Parameter 0x0031: (Data: 6, 0x65 65 65 00 00 05 )
HK1 Offset = -1
Parameter 0x0031: (Data: 6, 0x65 65 65 FE 00 05 )

HK2 Heizsystem = Fußboden
Parameter 0x0046: (Data: 6, 0x01 04 32 05 2D 65 )
Parameter 0x0054: (Data: 6, 0x0C 03 03 65 65 65 )
HK2 Heizsystem = Heizkörper
Parameter 0x0046: (Data: 6, 0x01 04 5A 05 4B 65 )
Parameter 0x0054: (Data: 6, 0x0C 03 01 65 65 65 )

HK2 Auslegung = 56
Parameter 0x0046: (Data: 6, 0x01 04 5A 05 38 65 )
HK2 Auslegung = 55
Parameter 0x0046: (Data: 6, 0x01 04 5A 05 37 65 )

HK2 WW-Vorrang = An
Parameter 0x004D: (Data: 6, 0x03 01 05 65 01 05 )
HK2 WW-Vorrang = Aus
Parameter 0x004D: (Data: 6, 0x03 00 05 65 01 05 )

HK2 Max-Temp = 89
Parameter 0x0046: (Data: 6, 0x01 04 59 05 37 65 )
HK2 Max-Temp = 90
Parameter 0x0046: (Data: 6, 0x01 04 5A 05 37 65 )

HK2 Fernb = AN
arameter 0x0069: (Data: 6, 0x65 65 65 04 01 05 )
HK2 Fernb = AUS
Parameter 0x0069: (Data: 6, 0x65 65 65 04 00 05 )

HK2 Absenkart = Reduziert
Parameter 0x0054: (Data: 6, 0x0C 01 01 65 65 65 )
HK2 Absenkart = Aussenhalt
Parameter 0x0054: (Data: 6, 0x0C 03 01 65 65 65 )
HK2 Absenkart = Abschalt
Parameter 0x0054: (Data: 6, 0x0C 00 01 65 65 65 )

HK2 Offset = 2
Parameter 0x0069: (Data: 6, 0x65 65 65 04 00 05 )
HK2 Offset = 0
Parameter 0x0069: (Data: 6, 0x65 65 65 00 00 05 )

HK2 WW = AN
Parameter 0x0085: (Data: 6, 0x01 65 65 01 65 00 )
HK2 WW = Aus
Parameter 0x0085: (Data: 6, 0x01 65 65 00 65 00 )

Uhrzeit Offset = 1
Parameter 0x01E0: (Data: 6, 0x02 01 65 65 65 65 )
Uhrzeit Offset = 0
Parameter 0x01E0: (Data: 6, 0x02 00 65 65 65 65 )
Uhrzeit Offset = -1
Parameter 0x01E0: (Data: 6, 0x02 FF 65 65 65 65 )

Tagestemp = 21
Parameter 0x0000: (Data: 6, 0x65 11 1E 2A 02 22 )
Parameter 0x0038: (Data: 6, 0x65 11 1E 2A 02 22 )

Tagestemp = 20
Parameter 0x0000: (Data: 6, 0x65 11 1E 28 02 22 )
'Heizkreis 1 Betriebsmodus': Sending state Auto (index 2)
Parameter 0x0038: (Data: 6, 0x65 11 1E 28 02 22 )

WW = 51
Parameter 0x007E: (Data: 6, 0x65 FB 28 33 3C 65 )
'Warmwassersolltemperatur Tag': Sending state 51.000000
WW = 52
Parameter 0x007E: (Data: 6, 0x65 FB 28 34 3C 65 )
'Warmwassersolltemperatur Tag': Sending state 52.000000

Sommer ab = 16
Parameter 0x0000: (Data: 6, 0x65 10 1E 28 02 22 )
'Heizkreis 1 Betriebsmodus': Sending state Auto (index 2)
Parameter 0x0038: (Data: 6, 0x65 10 1E 28 02 22 )

Sommer ab = 17
Parameter 0x0000: (Data: 6, 0x65 11 1E 28 02 22 )
'Heizkreis 1 Betriebsmodus': Sending state Auto (index 2)
Parameter 0x0038: (Data: 6, 0x65 11 1E 28 02 22 )


Urlaub = 01
Parameter 0x0100: (Data: 6, 0x00 FF FF 01 FF FF )
Parameter 0x0169: (Data: 6, 0x00 FF FF 01 FF FF )

Urlaub = 00
Parameter 0x0100: (Data: 6, 0x00 FF FF 00 FF FF )
Parameter 0x0169: (Data: 6, 0x00 FF FF 00 FF FF )

Nachtmodus
Parameter 0x0000: (Data: 6, 0x65 11 1E 28 00 22 )
'Heizkreis 1 Betriebsmodus': Sending state Nacht (index 0)
Parameter 0x0038: (Data: 6, 0x65 11 1E 28 00 22 )

Automodus
Parameter 0x0000: (Data: 6, 0x65 11 1E 28 02 22 )
'Heizkreis 1 Betriebsmodus': Sending state Auto (index 2)
Parameter 0x0038: (Data: 6, 0x65 11 1E 28 02 22 )
```