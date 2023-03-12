# Specifikacija softverskih zahtjeva za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo
## 2. OPĆENITI OPIS
### 2.1 Perspektiva proizvoda
Evaluation Manager može biti samostalni sustav, tj. nema potrebe da bude dio nekog većeg sustava. Zahtjevi su specificirani prema procesu evaluacije studenata i zbog toga je ovo samostalno rješenje. Trenutno postoji sličan sustav s tom funkcijom, no taj sustav nije samo za jedan kolegij i ima više funkcija od samo evaluacije studenata. Ovo softversko rješenje nije zamjena za taj sustav, nego samo alat koji će omogućiti profesorima lakšu evaluaciju studenata. Ovo softversko rješenje sadržavati će klijentsku aplikaciju kojom će se korisnik služiti. Zbog unosa studenata u sustav, te unosa njihovih bodova od strane više profesora, potrebno je spremati podatke i za to je potrebna interakcija sa DBMS.   

Evaluation Manager neće imati potrebu izravno koristiti hardver ni komunikacijske tehnologije.
### 2.2 Funkcije proizvoda
Za softversko rješenje očekuje se da ima funkcije:

* Prijave u sustav

* Unosa studenata u sustav

* Unosa bodova

* Prikaza podataka

* Predlaganja ocjene

* Kreiranja izvješća

## 3. FUNKCIONALNI ZAHTJEVI
| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-1 | Sustav će omogućiti pristup samo autoriziranim osobama| Zahtjev postoji jer je potrebno dozvoliti pristup samo određenim osobama. | Prijavimo se kao osoba s pravom pristupa (autorizirana), te se prijavimo kao neautorizrana. Prijavimo se uz valjano korisničko ime i krivom lozinkom. Sustav treba omogućiti pristup samo autoriziranim osobama sa valjanim korisničkim imenom i lozinkom. | 1 | Korisnički zahtjevi |

| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-2 | Sustav će omogućiti unos upisanih studenata u sustav | Zahtjev postoji jer je potrebno unijeti studente koji će se ocjenjivati.  | Unesemo podatke tri različita studenta. Podaci moraju biti ispravni i moraju ostati spremljeni u bazi podataka. | 1 | Korisnički zahtjevi |

| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-3 | Sustav će imati omogućiti unos podataka u evidenciju | Zahtjev postoji jer je potrebno moći unositi bodove iz aktivnosti za studente. | Za određenu aktivnost i određenog studenta unosimo bodove. Bodovi moraju biti ispravni i moraju ostati spremljeni u bazi podataka.| 1 | Korisnički zahtjevi |

| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-4 | Sustav će omogućiti prikaz svih bodovanja za svakog studenta pojedinačno | Zahtjev postoji da se može vidjeti studentov rad na kolegiju i da se može donijeti odluka o ocjeni. | Već unešeni bodovi moraju biti ispravno prikazani za pojedinog studenta.| 1 | Korisnički zahtjevi |

| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-5 | Sustav će omogućiti predlaganje ocjene za studenta| Zahtjev postoji jer sustav na temelju studentovih bodova mora moći predložiti završnu ocjenu, no ne smije samostalno unositi završnu ocjenu | Na temelju studentovih bodova i modela praćenja sustav treba predložiti točnu ocjenu. Usporedbom predložene ocjene i ocjene dobivene ručnom provjerom bodova, one moraju biti iste. | 2 | Korisnički zahtjevi |

| Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo |
| --------------| ------- | ------------ | -------------- | --------------- | --------------- |
|FZ-6 | Sustav će omogućiti izradu izvještaja studenata koji nisu zadovoljili uvjete za potpis | Zahtjev postoji da se odjenom dobe svi studenti koji nisu zadovoljili uvjete za potpis i time se uklanja potreba za ručnim pretraživanjem. | Kreira se izvješće o studentima koji nisu zadovoljili uvjete. Ručnom provjerom se za te studente utrvdi jesu li zadovoljili uvjete ili ne. Svi studenti na izvješću ne bi smjeli imati zadovoljene uvjete za potpis. | 3 | Korisnički zahtjevi |

