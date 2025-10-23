# Obrasci uporabe

<img width="582" height="402" alt="Screenshot 2025-10-23 at 01 55 17" src="https://github.com/user-attachments/assets/361252fc-5486-4ee7-a44c-f5aace3ec59e" />

## Opis obrazaca uporabe

### **UC1 – Ulogiraj se u sustav**

**Glavni sudionik:** Korisnik
**Cilj:** Omogućiti korisniku pristup sustavu i njegovom profilu.
**Sudionici:** Servis za login, Baza podataka
**Preduvjet:** Korisnik postoji u bazi podataka i ima valjane pristupne podatke.

**Opis osnovnog tijeka:**

1. Korisnik pritisne gumb “Prijavi se”. (F-009)
2. Sustav otvara login formu i traži unos korisničkih podataka.
3. Korisnik unosi email i lozinku te potvrđuje unos.
4. Sustav šalje podatke Servisu za login radi autentifikacije.
5. Ako su podaci točni, korisniku se otvara glavno sučelje aplikacije.

**Opis mogućih odstupanja:**
a) Korisnik unese netočne podatke → prikazuje se poruka o pogrešnom unosu, vraća se na korak 2.
b) Servis za login nije dostupan → korisniku se prikazuje poruka o nemogućnosti prijave, proces završava.

---

### **UC2 – Pregledaj tablicu stanja**

**Glavni sudionik:** Korisnik
**Cilj:** Pregledati trenutno stanje materijala u sustavu.
**Sudionici:** Baza podataka
**Preduvjet:** Korisnik mora biti prijavljen u sustav.

**Opis osnovnog tijeka:**

1. Korisnik odabire opciju “Tablica stanja”. (F-008)
2. Sustav dohvaća podatke o materijalima iz baze.
3. Sustav prikazuje tablicu sa svim materijalima i njihovim količinama.

**Opis mogućih odstupanja:**
a) Baza podataka nije dostupna → prikazuje se poruka “Trenutno nije moguće dohvatiti podatke”.
b) Nema unesenih materijala → prikazuje se prazna tablica uz poruku “Nema dostupnih materijala”.

---

### **UC3 – Otvori te računaj s Ludus kalkulatorom**

**Glavni sudionik:** Korisnik
**Cilj:** Izračunati optimalan plan rezanja koristeći Ludus kalkulator.
**Sudionici:** OptiCutter, Baza podataka
**Preduvjet:** Uneseni su materijali i dijelovi.

**Opis osnovnog tijeka:**

1. Korisnik odabire opciju “Izračunaj s Ludus kalkulatorom”. (F-003)
2. Sustav šalje podatke o materijalima i dijelovima OptiCutter modulu.
3. OptiCutter generira plan rezanja s minimalnim otpadom.
4. Sustav prikazuje rezultate na ekranu korisnika.

**Opis mogućih odstupanja:**
a) Nedovoljno materijala → sustav prikazuje poruku “Nedovoljno materijala” (F-006).
b) Došlo je do greške u izračunu → prikazuje se obavijest i korisnik može ponoviti proces.

---

### **UC4 – Usporedi sa Ludus kalkulatorom**

**Glavni sudionik:** Korisnik
**Cilj:** Usporediti rezultate vlastitog plana s rezultatima Ludus kalkulatora.
**Sudionici:** Ludus kalkulator, OptiCutter, Baza podataka
**Preduvjet:** Oba plana moraju biti prethodno generirana.

**Opis osnovnog tijeka:**

1. Korisnik odabire opciju “Usporedi s Ludus kalkulatorom”. (F-005)
2. Sustav dohvaća planove iz baze.
3. Sustav uspoređuje postotak iskorištenosti i prikazuje razliku.

**Opis mogućih odstupanja:**
a) Jedan od planova nije dostupan → prikazuje se poruka “Nedostaje podatak za usporedbu”.

---

### **UC5 – Upravljaj računima**

**Glavni sudionik:** Administrator
**Cilj:** Dodavati, brisati i uređivati korisničke račune.
**Sudionici:** Baza podataka
**Preduvjet:** Administrator mora biti prijavljen u sustav.

**Opis osnovnog tijeka:**

1. Administrator otvara izbornik “Upravljanje računima”. (F-011)
2. Odabire akciju (dodavanje, brisanje ili izmjena korisnika).
3. Sustav prikazuje formu prema odabranoj akciji.
4. Administrator unosi ili potvrđuje promjene.
5. Sustav ažurira bazu i prikazuje poruku o uspjehu.

**Opis mogućih odstupanja:**
a) Administrator unese neispravne podatke → prikazuje se poruka o pogrešci i proces se vraća na korak 3.
b) Baza nije dostupna → prikazuje se poruka o nemogućnosti spremanja promjena.

