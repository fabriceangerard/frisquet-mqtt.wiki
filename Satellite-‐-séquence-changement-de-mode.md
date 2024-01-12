Welcome to the frisquet-mqtt wiki!

```mermaid
sequenceDiagram
    participant 08-Satellite
    participant 80-Chaudière
    participant 7E-Connect
    08-Satellite->>80-Chaudière: pour 7E (63) Mode + prog hebdo
    80-Chaudière->>7E-Connect:  pour 08 (63) Mode + prog hebdo
    7E-Connect->>80-Chaudière: (49) Mode + prog hebdo
    08-Satellite->> 80-Chaudière: (23) Températures + mode
    80-Chaudière->> 08-Satellite: (49) Date + Températures + mode +autres ??.

```
`
20240112-133003		80		08		CA	40		7E		17		A1	54	00	15		A1		54	00	18	30	5A	4B	32	05	20	00	00	F0	FF	FF	FF	07	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	E0	FF	FF	FF	07

20240112-133003		7E		80		21	40		08		17		A1	54	00	15		A1		54	00	18	30	5A	4B	32	05	20	00	00	F0	FF	FF	FF	07	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	E0	FF	FF	FF	07

20240112-133003		80		7E		21	40		88		17		2A	5A	4B	32		05		20	00	00	F0	FF	FF	FF	07	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03														

20240112-133004		08		80		CA	40		FE		17		2A	5A	4B	32		05		20	00	00	F0	FF	FF	FF	07	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03	00	F0	81	07	FE	03														

20240112-133012		80		08		CA	44		01		17		A0	29	00	15		A0		2F	00	04	08	00	87	00	7D	00	20	00	00																																								

20240112-133012		08		80		CA	44		81		17		2A	05	0A	00		00		24	01	12	13	30	12	28	05	00	87	00	7D	00	20	00	00	02	15	04	F6	00	00	00	00	00	00	00	00	04	F6	00	00	00	00	00	00	00	00														
`