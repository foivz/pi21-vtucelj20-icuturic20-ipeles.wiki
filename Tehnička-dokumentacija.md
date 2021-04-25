# 1. Specifikacija korisničkih zahtjeva
## 1.1. Namjena dokumenta
Dokument je namijenjen članovima tima, mentorima, ali i budućim korisnicima aplikacije kako bi shvatili sve mogućnosti koje im aplikacija nudi. Dokument obuhvaća sve funkcionalne i nefunkcionalne korisničke zahtjeve kako bi se kasnije mogao koristiti kao pomoć prilikom same implementacije rješenja.
## 1.2. Korisnici aplikacije
Zamišljeno je da aplikacija ima 4 tipa korisnika. To su sljedeći, redom od uloge najviše razine prema ulozi najniže razine:
* **Superadmin** - najviša uloga u aplikaciji, ima sve ovlasti. Najbitnija zadaća ove uloge jest kreiranje novih škola i dodjeljivanje admina svakoj novokreiranoj školi.
* **Admin** - uloga koja je zapravo predstavnik pojedine škole. Najbitnije zadaće ove uloge jesu dodavanje novih nastavnika i učenika, pritom im se kreira korisničko ime i lozinka koje svaki novi korisnik dobiva mailom.
* **Nastavnik** - osoba koja pripada određenoj školi i ima dodijeljene razrede i predmete za koje je zadužena te za njih može kreirati nove kvizove, pratiti rad učenika koji pripadaju razredima i predmetima za koje je zadužena. Također može dodavati nove učenike, nove cjeline i nove kvizove. Ima pregled svih svojih kvizova i mogućnost ispravljanja ili pitanja ili odgovora. Isto tako ima pregled statistike pojedinog učenika.
* **Učenik** - osoba čija je glavna zadaća odabrati razred, predmet, cjelinu i kviz te potom rješavati kviz odgovaranjem na pitanja. Ima mogućnost prijave krivog pitanja ukoliko smatra da je pitanje krivo postavljeno ili su ponuđeni odgovori krivi.

Svaka od uloga ima sve ovlasti uloga koje su niže razine.
## 1.3. Funkcionalni zahtjevi
Oznaka | Naziv | Kratki opis 
------ | ----- | ----------- 
F01 | Prijava | Kod samog ulaska u aplikaciju potrebno je prijaviti se svojim korisnički imenom i lozinkom. Aplikacija sama prepoznaje da li se radi o učeniku, nastavniku, adminu pojedine škole ili superadminu i sukladno tome im se otvara odgovarajuće sučelje.
F02 | Odabir razreda, predmeta i cjeline za rješavanje kviza | Učeniku se otvara sučelje za odabir razreda, predmeta iz tog razreda, cjeline tog predmeta i kviza. Po završetku odabira učenik može krenuti s rješavanjem kviza.
F03 | Rješavanje kviza | Otvara se pitanje po pitanje na kojima je potrebno odabrati jedan točan odgovor od 4 ponuđena. Svako pitanje nosi 1 bod ako je točno odgovoreno ili 0 ako je netočno. Nakon što učenik riješi kviz, oboje i učitelj i učenik dobiju mailom PDF datoteku sa svim pitanjima, odgovorima i rezultatima kviza.
F04 | Dodavanje/brisanje učenika | Nastavnik ima mogućnost dodavanja novih učenika, on im dodjeljuje korisničko ime i lozinku koje dobivaju mailom.
F05 | Dodavanje novih pitanja | Nastavnik ima mogućnost dodavanja nove cjeline  za pojedini predmet nekog razreda te potom i novih pitanja i odgovora. Isto tako može i samo odabrati već postojeću cjelinu i dodati nova pitanja i odgovore za odabranu. 
F06 | Pregled pitanja i odgovora uz mogućnost brisanja | Nastavnik može pogledati sva pitanja za pojedinu cjelinu (zajedno sa ponuđenim odgovorima i točnim odgovorima) te po potrebi može izbrisati ili izmijeniti neko pitanje ukoliko je krivo, isto tako i odgovore. 
F07 | Dodavanje/brisanje nastavnika/admina pojedine škole | Superadmin može kreirati školu i njezinog admina i šalje svakom dodanom korisniku mail sa pristupnim podacima. Admin pojedine škole ima mogućnost dodavanja ili brisanja nastavnika. 
F08 | Pregled statistike | Nastavnik ima uvid u uspjeh pojedinog učenika ili cijelog razreda za neku cjelinu u obliku tablica, grafova i sa mogućnosti izvoza datoteke u PDF-u. 
F09 | Prijava krivog pitanja | Učenik na svakom pitanju ima mogućnost prijave krivo postavljenog pitanja ili krivo ponuđenih odgovora. 
## 1.4. Nefunkcionalni zahtjevi
Uz funkcionalne zahtjeve koji opisuju kako aplikacija radi bitno je navesti i nefunkcionalne zahtjeve koji pokrivaju osobine sustava koje nisu navedene u funkcijskim zahtjevima, a bitne su za pravilno izvođenje aplikacije.<br/><br/>
**Sigurnost**
* svaki korisnik(osim superadmina) ima pristup samo onim korisnicima koji pripadaju istoj školi<br/>

**Dizajn**
* svako sučelje dizajnirano je na način da korisnik ima što jednostavnije i intuitivno korištenje
* postoji pomoć korisnicima kojoj je moguće pristupiti u svakom koraku<br/>

**Skalabilnost**
* sustav treba moći zadovoljavati sve zahtjeve i u slučaju povećanja broja korisnika<br/>

**Dostupnost**
* aplikacija je korisnicima dostupna bez prekida
* aplikacija je razvijena za Windows operacijske sustave<br/>

**Performanse**
* kratko vrijeme reagiranja na korisničku radnju
* kod testiranja potrebno mjeriti vrijeme reagiranja<br/>

# Specifikacija dizajna proizvoda
## 2.1. Namjena aplikacije(Valentina Tucelj)
## 2.2. Namjena dokumenta(Valentina Tucelj)
## 2.3. Opseg projekta(Valentina Tucelj)
## 2.4. Pohrana podataka aplikacije(Valentina Tucelj)
## 2.5. ERA model
Sljedeća tablica ukratko opisuje entitete iz ERA modela danog u nastavku.
Entitet | Opis
------- | -------
tipovi_korisnika | 
korisnici | 
skole | 
razredi | 
predmeti | 
pripada | 
zaduzen_za | 
cjeline | 
ispiti | 
pitanja | 
ponudeni_odgovori | 
izabrao | 
dani_odgovori | 

Sljedeća slika prikazuje ERA model i sve entitete sa pripadnim vezama koje je potrebno u bazi podataka kreirati da bi aplikacija funkcionirala na način na koji je zamišljeno.<br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/era_model.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/era_model.png" />
</a>
## 2.6. Arhitektura sustava(Valentina Tucelj)
