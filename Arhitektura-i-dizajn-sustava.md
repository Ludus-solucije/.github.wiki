# Arhitektura sustava
## Opis
Sustav je razvijen prema principu slojevite arhitekture, koja se sastoji od tri glavna dijela: presentation layer (frontend), business logic layer (backend) i data access layer (baza podataka). Ovakva arhitektura omogućuje jasnu podjelu odgovornosti između slojeva, gdje svaki ima precizno definiranu ulogu i način komunikacije s ostalima. Prednost ovog pristupa leži u odvajanju briga (separation of concerns), što doprinosi lakšem održavanju, većoj skalabilnosti i fleksibilnosti sustava.

**Podsustavi:**


- Usluga upravljanjem skladištem: omogućuje praćenje stanja na skladištu i dodavanje/uređivanje vrsta materijala u skladištu.

- Usluga upravljanja korisnicima: upravlja kreiranjem i brisanjem korisničkih profila.

- Usluga kalkulatora: omogućuje izračun pošiljke uz minimalnu materijalnu potrošnju.

- Usluga autentifikacije i autorizacije: upravlja prijavom korisnika, autentifikacijom i autorizacijom pomoću usluge OAuth2 koja koristi JSON Web Token (JWT) za provjeru korisničkih zahtjeva.

**Spremišta podataka:**
Koristi se relacijska baza pokrenuta kroz PostgreSQL.

**Mrežni protokoli:** 
Koristi se samo HTTP protokol.
Kada korisnik na korisničkom sučelju (UI) izvrši neku akciju, primjerice klikne na određeni element, aplikacija šalje API poziv, korišten preko RESTful ahritekture, prema backendu putem HTTP zahtjeva u formatu JSON. Backend zatim prima taj zahtjev, obrađuje ga — izvršava potrebnu poslovnu logiku, pristupa bazi podataka ako je potrebno — te nakon obrade vraća odgovor (response) također u JSON formatu. Nakon što frontend primi taj odgovor, ažurira korisničko sučelje i prikazuje promjene korisniku u stvarnom vremenu.

**Sklopovskoprogramski zahtjevi:**


## Obrazloženje odabira arhitekture

Glavni razlozi za odabir slojevite arhitekture bili su **skalabilnost**, **modularnost** i **odvajanje briga (separation of concerns)**. Budući da je cilj aplikacije pružiti stabilno i dugoročno rješenje koje će se moći prilagođavati različitim korisnicima i budućim funkcionalnostima, bilo je nužno odabrati arhitekturu koja podržava takav rast i fleksibilnost.

U sloju frontend-a, razvijenom u **Reactu**, korisnicima se nudi intuitivno i responzivno sučelje koje omogućuje jednostavnu interakciju s aplikacijom. Sloj backend-a, implementiran u **Kotlinu**, odgovoran je za poslovnu logiku i komunikaciju s bazom podataka. Za data access layer korišten je **PostgreSQL**, koji osigurava pouzdano i učinkovito upravljanje podacima. Komunikacija između slojeva odvija se putem **HTTP zahtjeva** u **JSON** formatu, čime se postiže jasno definiran i standardiziran način razmjene podataka.

Prilikom oblikovanja sustava primijenjeni su ključni principi **softverskog dizajna**:

* **Visoka kohezija** – svaki sloj ima jasno definiranu ulogu i funkcionalnosti usko povezane s njegovom svrhom.
* **Niska povezanost (low coupling)** – slojevi su međusobno neovisni, što omogućuje lakše održavanje i izmjene bez utjecaja na druge dijelove sustava.
* **Fleksibilnost** – sustav je jednostavno moguće nadograditi novim funkcionalnostima ili zamijeniti tehnologiju pojedinog sloja bez većih promjena u ostatku aplikacije.
* **Sigurnost i stabilnost** – backend sloj kontrolira pristup bazi podataka i validaciju zahtjeva, čime se sprječavaju neautorizirani pristupi i osigurava pouzdanost podataka.

##Organizacija sustava na visokoj razini

#### Klijent – poslužitelj

Na klijentskoj strani nalazi se web aplikacija izrađena u **Reactu**, koja korisniku pruža intuitivno i responzivno grafičko sučelje. Kada korisnik izvrši neku akciju (npr. prijavu, unos materijala, pokretanje kalkulatora), frontend šalje **HTTP zahtjev** u formatu **JSON** prema backend poslužitelju.
Poslužitelj, razvijen u **Kotlinu**, prima zahtjev, obrađuje podatke pomoću poslovne logike, po potrebi pristupa bazi podataka te vraća rezultat natrag klijentu u obliku JSON odgovora. Na taj način korisničko sučelje uvijek prikazuje ažurirane informacije.

#### Baza podataka

Za pohranu i upravljanje podacima koristi se relacijska baza podataka PostgreSQL. Baza sadrži sve ključne entitete sustava, poput podataka o materijalima, narudžbama, korisnicima i rezultatima kalkulacija. Relacijski model baze omogućuje pouzdanost, konzistentnost i jednostavno povezivanje podataka, što je ključno za točnost algoritma i stabilnost cijelog sustava.

#### Datotečni sustav

Aplikacija trenutno ne koristi zaseban **datotečni sustav** za pohranu podataka. Svi relevantni podaci pohranjuju se u relacijsku bazu PostgreSQL.

#### Grafičko sučelje

Grafičko korisničko sučelje (GUI) izrađeno je kao web aplikacija pomoću Reacta. Sučelje je jednostavno, pregledno i prilagođeno korisnicima bez tehničkog predznanja. Povezano je s backendom putem RESTful API-ja, čime se omogućuje dvosmjerna komunikacija između klijenta i poslužitelja.
Frontend dinamički prikazuje podatke koje dobiva iz backend-a te reagira na korisničke akcije u stvarnom vremenu, što korisnicima omogućuje brz i intuitivan rad unutar sustava.

## Organizacija aplikacije

