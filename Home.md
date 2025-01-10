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

![mmc_F5Kmw0ckCR](https://github.com/user-attachments/assets/903ba4ba-e087-4cfc-a370-dd6257527779)

Valitaan tarkoitukseen soveltuva virtuualikytkin. `Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneelle on jokin muu kuin oikean verkon IP-osoite. Kun liikennöi Internettiin, sen IP-osoiteteen tilalle annetaa oikean koneen IP-osoite. `Default Switch`-asetuksesta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internettiin. 

![image](https://github.com/user-attachments/assets/952dc654-779c-4a08-9147-8c68c7c25739)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luodan samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3). 

> :warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicketille voi olla esim 20GB.

![image](https://github.com/user-attachments/assets/2f1b7290-7cac-4a38-87a0-77d3a34f1403)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmä asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuma asennus (1). Asennuksen voi tehdä myös oikealta CD-asemalta tai ISO tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4). 

```Name: helpdesktesti
Generation: Generation 2
Memory: 4096 MB
Network: Default Switch
Hard Disk: D:\Hyper-V\helpdesktesti\helpdesktesti\Virtual Hard Disks\helpdesktesti.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso
```

## Asetusten korjaaminen

![image](https://github.com/user-attachments/assets/bcffc865-5cf1-4601-8c17-384512b93e63)

![image](https://github.com/user-attachments/assets/036c7c87-7775-4c16-bd12-5c770df6def4)


