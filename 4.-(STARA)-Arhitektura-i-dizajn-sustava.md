Za izradu naše aplikacije koristimo slojevitu arhitekturu koja nam omogućava samostalan rad na različitim slojevima aplikacije, što ujedno olakšava razvoj, testiranje i održavanje aplikacije.
 
Na najvišoj razini, arhitektura aplikacije prati model klijent-poslužitelj. Klijent, razvijen u Reactu, predstavlja korisničko sučelje i osigurava interakciju s korisnicima. Klijent komunicira s poslužiteljem putem HTTP protokola, šaljući zahtjeve za potrebne podatke ili akcije. Poslužitelj, implementiran u Spring Bootu, ima zadatak obraditi sve zahtjeve korisnika, rukovati poslovnom logikom i komunikacijom s bazom podataka. Baza podataka, PostgreSQL, služi kao centralizirani sustav pohrane svih podataka potrebnih za rad aplikacije, uključujući korisničke informacije, oglase, događaje i druge relevantne entitete.

Organizacija aplikacije prati MVC strukturu, gdje se frontend razvijen u Reactu smatra kao ,,View" sloj. Ovaj sloj prikazuje podatke korisnicima i omogućuje im interakciju s aplikacijom, šaljući zahtjeve prema backendu. Backend, razvijen u Spring Bootu, ima ulogu ,,Controllera", gdje se zahtjevi s frontenda obrađuju, pokreću se potrebni servisi te se korisniku kao odgovor šalju obrađeni podatci. Servisi primjenjuju poslovnu logiku aplikacije; omogućuju obradu i manipulaciju podataka te njihovo prosljeđivanje prema bazi podataka. Konačno, ,,Model" predstavlja sloj baze podataka, gdje se podaci trajno pohranjuju i čuvaju na PostgreSQL poslužitelju.

Sustav je podijeljen u tri glavna podsustava: frontend, backend i baza podataka. Frontend podsustav osigurava sučelje za korisnike, omogućujući im interakciju s aplikacijom i slanje zahtjeva za podatke. Backend podsustav obrađuje ove zahtjeve koristeći poslovnu logiku i vraća obrađene podatke na frontend. Baza podataka kao treći podsustav osigurava centralizirano pohranjivanje podataka. Time je omogućena stabilna i sigurna pohrana podataka, poput informacija o korisnicima, oglasima i događajima.

# Baza podataka
Baza podataka temelji se na relacijskom modelu izvedenom u PostgreSQL-u. Relacijski model je odabran zbog učinkovitog i jednostavnog upravljanje srednje velikom količinom podataka, koju bi sustav namijenjen velikom broju korisnika trebao generirati. Zadaća tablice je pohrana, umetanje, izmjena te dohvat podataka. Također je idejno zamišljeno da baza obavlja veći dio ,,sustavskih" promjena podataka kroz okidače. Glavna namjena sustava je omogućavanje prodaje i zamjene ulaznica za razne događaje te je stoga naglasak sustava na upravljanju oglasima sa ulaznicama. Baza podataka uključuje sljedeće tablice:
  * tipDog
  * jeTip _(nastao zbog veze N na N tablica oglas i tipDog)_
  * oglas
  * voliOglas _(nastao zbog veze, označavanja oglasa koji se korisniku ne sviđaju, N na N tablica oglas i korisnik)_
  * korisnik
  * jeUključen _(nastao zbog veze, jer više korisnika treba odobriti jednu transakciju, N na N tablica korisnik i transakcija)_
  * nadtransakcija
  * transakcija
  * seMijenja  _(nastao zbog veze, jer moguće je zamijeniti jednu "vrjedniju" kartu za više "manje vrijednih", N na N tablica ulaznica i transakcija)_
  * ulaznica
  * spor
  * deaktiviranOglas


## Opis tablica
### tipDog
**tipDog:** tablica koja sadrži podatke o tipu događaja (koncert, rock, izložba, ...) te odgovarajuću šifru za tip događaja.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| idDog (PK)     | INT            | Jedinstveni identifikator tipa događaja           |
| nazivtipa      | VARCHAR(100)   | Naziv tipa događaja                               |
|                |                |                                                   |

### korisnik
**korisnik:** tablica koja sadrži podatke o svim korisnicima, koji su potrebi za prijavu (za administratore i kupce), postavljanje oglasa te provođenje transakcije. 

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| email (PK)     | VARCHAR(50)    | Jedinstveni identifikator korisnika               |
| username       | VARCHAR(50)    | Jedinstveno ime korisnika u sustavu               |
| idKorisnik     | INT            | Jedinstveni identifikator korisnika iz vanjskog servisa za autentifikaciju i prijavu |
|   uloga |INT            |   Uloga unutar stranice koju korisnik ima (korisnik ili administrator)        |
|       koristi |INT            | Je li korisnik deaktiviran ili ima pravo punog pristupa                        |
|                |                |                                                   |

### oglas
**oglas:** tablica koja sadrži sve potrebne podatke o oglasu (osim karata koje su predmet oglasa). Povezana je N na 1 s tablicom korisnik preko email-a.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| idOglas (PK)   | INT            | Jedinstveni identifikator oglasa                  |
| datum          | TIMESTAMP      | Datum i vrijeme održavanja događaja iz oglasa     |
| ulica          | VARCHAR(50)    | Ulica održavanja događaja iz oglasa               |
| grad           | VARCHAR(50)    | Grad održavanja događaja iz oglasa                |
| kucnibr        | VARCHAR(50)    | Kućni broj održavanja događaja iz oglasa          |
| opis           | VARCHAR(1000)  | Opis događaja u oglasu                            |
| aktivan        | INT            | Indikator aktivnosti oglasa                       |
| tipOglas       | INT            | Indikator radi li se o zamjeni ili prodaji        |
| opisZamjene    | VARCHAR(1000)  | Opis prihvatljivih oglasa za zamjenu, ako je odabrana zamjena |
| email (FK)     | VARCHAR(50)    | Jedinstveni identifikator korisnika               |
|                |                |                                                   |

### nadtransakcija
**nadtransakcija:** tablica koja sadrži podatak o nadtransakciji izvedenoj nad nekim lancem razmjene.

| Atribut            | Tip podatka    | Opis varijable                                    |
| :------------------| :------------- | :------------------------------------------------ |
| idNadtransakcije (PK) | INT            | Jedinstveni identifikator nadtransakcije             |
| ukupno | INT            | Indikator izvršenja događaja iz transakcije       |
| dvNadPocetak          | TIMESTAMP      | Datum i vrijeme pokretanja nadtransakcije     |
|                    |                |                                                   |

### transakcija
**transakcija:** tablica koja sadrži podatak o transakciji izvedenoj nad nekom ulaznicom koja je dio oglasa. Povezana je N na 1 s tablicom ulaznica preko idUlaznice. Povezana je N na 1 s tablicom nadtransakcije preko idNadtransakcije. 

| Atribut            | Tip podatka    | Opis varijable                                    |
| :------------------| :------------- | :------------------------------------------------ |
| idTransakcije (PK) | INT            | Jedinstveni identifikator transakcije             |
| uspjesna           | INT            | Indikator izvršenja događaja iz transakcije       |
| dvPocetka          | TIMESTAMP      | Datum i vrijeme pokretanja transakcije     |
| idUlaznice (FK)    | INT            | Jedinstveni identifikator ulaznice                |
| idNadtransakcije (FK) | INT         | Jedinstveni identifikator nadtransakcije
|                    |                |                                                   |

### ulaznica
**ulaznica:** tablica sadrži podatke o ulaznici, (bez same adrese i vremena održavanja koncerta koji su navedeni u oglasu). Omogućuje da više korisnika može kupiti karte iz jednog oglasa (primjerice osoba A prvu kartu, osoba B 2 i 3 kartu, ako se u jednom oglasu prodaju 3 karte). Povezana je s tablicom oglas N na 1 preko idOglas.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| idUlaznice (PK)| INT            | Jedinstveni identifikator ulaznice                |
| red            | INT            | Red mjesta u prostoru održavanja događaja         |
| broj           | INT            | Broj mjesta u prostoru održavanja događaja        |
| vrstaUlaznice  | INT            | Šifra vrste ulaznice (VIP, obična, …)             |
| cijena         | FLOAT          | Cijena događaja u €                               |
| idOglas (FK)   | INT            | Jedinstveni identifikator oglasa kojem ulaznica pripada |
|                |                |                                                   |


### jeTip
**jeTip:** tablica koja omogućuje da jedan oglas može biti više različitih tipova (npr. rock i koncert, ili rock i opera,...). Povezana je N na 1 s tablicom događaj preko idOglas , te N na 1 s tablicom tipDog preko idDog.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| idDog  (PK)(FK) | INT            | Jedinstveni identifikator tipa događaja           |
| idOglas (PK)(FK) | INT            | Jedinstveni identifikator oglasa                  |
|                |                |                                                   |

### voliOglas
**voliOglas:** tablica koja omogućuje da jedan korisnik može (ne)voljeti i (ne)željeti da mu se prikazuju više specifičnih oglasa. Povezana je N na 1 s tablicom događaj preko idOglas , te N na 1 s tablicom korisnik preko email.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| email  (PK)(FK)        | VARCHAR(50)    | Jedinstveni identifikator korisnika               |
| idOglas (PK)(FK)       | INT            | Jedinstveni identifikator oglasa                  |
| voli           | INT            | Atribut za iskazivanje (ne)naklonosti prema oglasu|
|                |                |                                                   |


### jeUkljucen
**jeUkljucen:** tablica koja omogućuje postojanje lanca razmijene, kada više od 2 korisnika treba potvrditi zamjenu kako bi se transakcija obavila. Povezana je N na 1 s tablicom transakcija preko idTransakcije, te N na 1 s tablicom korisnik preko email.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| email (PK)(FK)         | VARCHAR(50)    | Jedinstveni identifikator korisnika               |
| idTransakcije (PK)(FK)  | INT            | Jedinstveni identifikator transakcije             |
| odluka         | INT            | Indikator prihvaćanja transakcije                 |
|                |                |                                                   |


### seMijenja
**seMijenja:** tablica koja omogućuje razmjenu ulaznice u transakciji razmjene. Povezana je N na 1 s tablicom transakcija preko idTransakcije, te N na 1 s tablicom ulaznica preko idUlaznice.

| Atribut        | Tip podatka    | Opis varijable                                    |
| :------------- | :------------- | :------------------------------------------------ |
| idUlaznice  (PK)(FK)   | INT            | Jedinstveni identifikator ulaznice                |
| idTransakcije (PK)(FK) | INT            | Jedinstveni identifikator transakcije             |
|                |                |                                                   |


### spor
**spor:** tablica koja omogućuje podnošenje spora protiv korisnika, koji krši neku odrednicu korištenja aplikacije. Povezana je 1 na 1 s tablicom korisnik preko tuzioEmail, te 1 na 1 s tablicom korisnik preko tuzenEmail.

| Atribut          | Tip podatka    | Opis varijable                                     |
| :--------------- | :------------- | :------------------------------------------------ |
| idSpor (PK)      | INT            | Jedinstveni identifikator spora                   |
| opisSpor         | VARCHAR(1000)  | Detaljan opis spora koji popunjava korisnik koji tuži                             |
| dvSpor           | TIMESTAMP      | Datum i vrijeme kreiranja spoja            |
| odlukaSpor       | INT            | Odluka administratora o sporu     |
| obrazlozenje     | VARCHAR(1000)  | Obrazloženje administratora o odluci spora                      |
| tuzioEmail (FK)  | VARCHAR(50)    | Email korisnika koji je podnio spor               |
| tuzenEmail (FK)  | VARCHAR(50)    | Email korisnika protiv kojeg je podnesen spor     |
|                |                |                                                   |


### deaktiviranOglas
**deaktiviranOglas:** tablica koja omogućuje privremenu deaktivaciju oglasa (do n dana), prije čijeg je isteka moguće reaktivirati oglas i ponovno ga ponuditi na tržištu. Povezana je 1 na 1 s tablicom oglas preko idOglas.

| Atribut             | Tip podatka    | Opis varijable                                     |
| :------------------ | :------------- | :------------------------------------------------ |
| idOglas (PK, FK)    | INT            | Jedinstveni identifikator oglasa                  |
| dvDeaktivacije      | TIMESTAMP      | Datum i vrijeme deaktivacije oglasa               |
|                |                |                                                   |


## Dijagram baze podataka

![image](https://github.com/user-attachments/assets/e0a29ee5-e7b6-4a5f-bd4c-e0e2398fa16f)

Slika 4.1: Relacijski dijagram baze podataka 




![image](https://github.com/user-attachments/assets/49dedde8-4fc2-47a8-bdac-fd5b62b5823a)

Slika 4.2: Shema baze podataka 

# Dijagram razreda

Ključni razred ovog dijagrama je **oglas** koji omogućuje realizaciju najvažnijih funkcijskih zahtjeva, tj. zamjenu ili prodaju ulaznica. Svaki* od prikazanih razreda dijagrama preslikava se u točno jedan entitet u bazi podataka. 

*Razred **korisnik** je u bazi podataka spremljen kao jedan entitet, jer korisnik može u jednoj transakciji biti kupac, a u drugoj korisnik te stoga nije potrebno jasno razdvajati te funkcije. Administrator sustava je planiran u sljedećoj iteraciji sustava te će se za njega stvoriti novi entitet u tablici, koji će omogućiti da se administratorima dopuste sve tražene vrijednosti.

Razred **transakcija** opisuje proces kupnje ili zamjene ulaznice. Kako u obje radnje sudjeluje jedan kupac i točno jedan prodavatelj, potrebni su im podatci o korisnicima (prodavatelju i kupcu) koji sudjeluju u transakciji. 

Razred **ulaznica** opisuje svojstva ulaznice koja je uključena unutar oglasa, te njena svojstva.

Enum **tipDog** sadržava kategorije događaja kojima oglas može pripadati. 



![image](https://github.com/user-attachments/assets/671381fa-6184-4d58-8f20-a478a0f53b77)

Slika 4.3: Dijagram razreda 



# Dijagram stanja

Korisnik ulaskom na početnu stranicu može odabrati pregledavanje oglasa, upravljanje oglasima, povijest svojih transakcija te prijavu zlonamjernih oglasa. Prijava je uvjet za sva stanja osim za pregledavanje oglasa koje može obaviti i neregistrirani korisnik. Unutar pregleda oglasa može svoje rezultate prilagoditi tako da izabere želi li vidjeti oglase zamjene i/ili kupnje. Ako se odluči za zamjenu daje prijedlog zamjene, te ovisno o odgovoru osobe kojoj je zamjenu predložio, nastavlja sa postupkom ili u slučaju odbijanja transakcija se zapisuje a korisnik nastavlja svoje daljnje pregledavanje stranice. Ako korisnik tijekom pregledavanja vidi sumnjivi oglas može ga prijaviti kao potencijalno zlonamjeran (ili neistinit oglas). Ako se korisnik odluči za pregled povijesti transakcija, prikazati će mu se sve prošle i trenutne transakcije neovisno o uspješnosti istih. Odabirom na upravljanje oglasa, korisnik može odabrati stvaranje novog oglasa, deaktiviranje postojećeg, prijavom za sumnjive oglase ili pregled ponuda za oglase u kojima je označio da je zainteresiran za zamijene. Kada korisnik deaktivira oglas nudi mu se dodatna mogućnost brisanja oglasa ukoliko isto smatra potrebnim. 

![image](https://github.com/user-attachments/assets/b04afd01-3fca-4e6d-becf-17d7af5a8daf)

Slika 4.4: Dijagram stanja


# Dijagram aktivnosti

Dijagram aktivnosti prikazuje proces korištenja stranice za razmjenu ili prodaju karata za razne događaje. Korisnik korištenje započinje prijavom kako bi mogao dobiti punu funkcionalnost sustava, koju ako ne provede može provesti samo pregledavanje tuđih oglasa. Podatci korisnika za prijavu se prosljeđuju Google autentifikatoru koji provjerava ispravnost istih. Ako su podatci ispravni korisniku se dopušta puni pristup stranici. Takav pristup omogućuje pregledavanje oglasa, kupovinu, prodaju i razmjenu ulaznica. Sve navedene radnje uzrokuju promjenu u bazi podataka koja se sprema i ažurira. Kraj korištenja se događa u trenutku izlaska iz web-aplikacije. 

![image](https://github.com/user-attachments/assets/bb52c4ef-0a41-4ab2-bdd8-4c15554af63d)

Slika 4.5: Dijagram aktivnosti

# Dijagram komponenti

_dio 2. revizije_

Potrebno je priložiti dijagram komponenti s pripadajućim opisom. Dijagram komponenti
treba prikazivati strukturu cijele aplikacije.




