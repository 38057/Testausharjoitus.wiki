# Yleinen testausympäristö 
Testausympäristö on virtualisoitu Windows 10 työasemna. Virtuaalikoneen asetukset on tässä taulukossa:

| Asetus | Arvo |
|---|---|
| VMware versio | 15.5 |
| Keskusmuisti | 2 GB |
| Prossessori määrä | 2 |
| Levytila | 60 GB |
| Verkko | NAT 192.168.196.0/24 |

## NAT verkon asetukset:
Testauksessa tarvittavat palvelimet käyttävät osotteita `192.168.196.0/24`. NAT-verkon IP-osoite voidaan muuttaa VMwaren `Edit`- valikosta avaamalla `Network Editor`.

![Kuvassa näkyy Virtual Networkin asetus ikkuna](https://github.com/38057/Testausharjoitus/blob/master/Docs/Pictures/VirtualNetworkEditor.png.png)

Verkon IP-osoitteen vaihtamiseen tarvitaam pääkäyttöoikeudet.

## Käyttöjärjestelmä:
Windows 10 Pro Edition 2004 versio.


![Kuvassa näkyy IP-osoitteen asetus](https://github.com/38057/Testausharjoitus/blob/master/Docs/Pictures/Verkkoasetukset.png.png)

