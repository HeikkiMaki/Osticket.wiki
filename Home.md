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

![hd7MOui4Yk](https://github.com/user-attachments/assets/2d66132e-cf30-48fa-b17f-d8c2f892ef67)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto (2)(3) ja painetaan next

![mmc_F5Kmw0ckCR](https://github.com/user-attachments/assets/dc6e6737-9f34-4d51-bc51-8dea6fe883d0)

Nykyaikaiset kättöjärjestelmät kannttaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2)

![image](https://github.com/user-attachments/assets/9bb7c399-a702-4ea6-9338-d401f50d9acc)

Määritellään tarvittava keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minivaatimukset tai suositukset. 