# Företagsnätverk i Cisco Packet Tracer

Ett nätverk för ett litet företag med tre avdelningar (HR, IT och Sälj), byggt och konfigurerat i Cisco Packet Tracer 9.0.

![Topologi](topologi.png)

## Vad nätverket gör

- **VLAN** – varje avdelning har ett eget VLAN så att trafiken hålls isär.
- **Router-on-a-stick** – R1 routar mellan VLAN:en med subinterfaces (802.1Q).
- **DHCP** – R1 delar ut IP-adresser automatiskt till datorerna i varje VLAN.
- **NAT/PAT** – de interna adresserna översätts när trafik går ut mot R2 (WAN).
- **Port forwarding** – R2 skickar vidare HTTPS-trafik (port 443) till webbservern.
- **Säkerhet** – oanvända switchportar är avstängda.

## IP-plan

| Område | Nätadress | Gateway |
|---|---|---|
| VLAN 10 – HR | 10.14.10.0/24 | 10.14.10.1 |
| VLAN 20 – IT | 10.14.20.0/24 | 10.14.20.1 |
| VLAN 30 – Sälj | 10.14.30.0/24 | 10.14.30.1 |
| WAN R1–R2 | 203.0.113.0/30 | R1: .1, R2: .2 |
| LAN B (webbserver) | 172.22.50.0/24 | 172.22.50.1 |

Adresserna .1–.20 i varje VLAN är undantagna från DHCP och används till routrar, switchar och servrar.

## Enheter

| Enhet | IP-adress |
|---|---|
| S1 (central switch) | 10.14.10.2 |
| S10 (HR) | 10.14.10.3 |
| S20 (IT) | 10.14.20.2 |
| S30 (Sälj) | 10.14.30.2 |
| NTP-server | 10.14.10.10 |
| Webbserver | 172.22.50.10 |

## Utrustning

- 2 × Cisco 2911-router (R1, R2)
- 4 × Cisco 2960-switch (S1, S10, S20, S30)
- 9 × laptop (3 per avdelning)
- 2 × server (NTP, webb)

## Filer

- `Cisco-Company-Network.pkt` – öppnas i Cisco Packet Tracer
- `topologi.png` – bild av nätverket
