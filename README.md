# VLAN-Konfiguration und Inter-VLAN-Routing

## Projektbeschreibung

In diesem Projekt wurde ein kleines Unternehmensnetzwerk mit Cisco Packet Tracer simuliert.

Das Netzwerk wurde in drei VLANs unterteilt, um verschiedene Abteilungen logisch voneinander zu trennen. Mithilfe von Inter-VLAN-Routing können die Geräte zwischen den VLANs kommunizieren.

## Verwendete Komponenten

- 1 Cisco 1941 Router
- 1 Cisco 2960 Switch
- 6 PCs
- Cisco Packet Tracer

## Netzwerkstruktur

Das Netzwerk besteht aus drei Abteilungen:

| Abteilung | VLAN | Netzwerk |
|---|---|---|
| Verwaltung | VLAN 10 | 192.168.10.0/24 |
| IT-Abteilung | VLAN 20 | 192.168.20.0/24 |
| Personalabteilung | VLAN 30 | 192.168.30.0/24 |

## Durchgeführte Konfigurationen

- Erstellung und Konfiguration von drei VLANs
- Zuweisung der Switch-Ports zu den jeweiligen VLANs
- Konfiguration einer Trunk-Verbindung zwischen Switch und Router
- Einrichtung von Subinterfaces auf dem Router
- Konfiguration von Inter-VLAN-Routing mit Router-on-a-Stick
- Vergabe statischer IPv4-Adressen
- Überprüfung der Netzwerkverbindungen mit Ping

## Screenshots

Die Screenshots zeigen die Netzwerktopologie

## Verwendete Technologien

- Cisco Packet Tracer
- VLAN
- IPv4
- IEEE 802.1Q
- Trunking
- Inter-VLAN-Routing
- Router-on-a-Stick
- ICMP / Ping

## Projektdatei

Die Packet-Tracer-Datei befindet sich in diesem Repository und kann mit Cisco Packet Tracer geöffnet werden.

## Lernziele

Durch dieses Projekt habe ich praktische Erfahrungen mit der Netzwerksegmentierung durch VLANs, der Konfiguration von Switches und Routern sowie der Kommunikation zwischen verschiedenen VLANs gesammelt.
