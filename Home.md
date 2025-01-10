# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallinttaa tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NAT
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`