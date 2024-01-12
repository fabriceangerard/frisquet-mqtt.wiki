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




















































































