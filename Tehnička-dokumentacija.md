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
### 1.3.1. Detaljna specifikacija za F03 - rješavanje kviza
Da bi učenik mogao krenuti s rješavanjem kviza potrebno je pomoću funkcionalnosti F02 odabrati željeni kviz i klikom na gumb Kreni potvrditi da je to kviz za koji se želi provjeriti svoje znanje. Sljedeća slika prikazuje ekrane koji su realizacija funkcionalnosti F02 i F03 te slijed koji je potrebno pratiti da bi se pokrenuo određen kviz. Nakon što se kviz pokrenut na svakom pitanju omogućena je prijava krivog pitanja ukoliko se uoči neka nelogičnost u pitanju ili ponuđenim odgovorima.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/odabirIKvizDizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/odabirIKvizDizajn.PNG" />
</a><br/><br/>
Kviz se rješava na način da je na svako pitanje potrebno ponuditi jedan odgovor kao točan i nakon toga kliknuti na gumb Sljedeće pitanje. Kada se riješi cijeli kviz, tj. kad se dođe do zadnjeg pitanja i klikne se Sljedeće pitanje otvara se nova forma s prikazom svih pitanja, danih odgovora i konačnim rezultatom. Nakon pregleda potrebno je kliknuti na gumb Završi kojim se forme(Rješavanje kviza, pregled rezultat) zatvaraju i automatski se učeniku i zaduženom nastavniku šalje mail s prethodnim prikaz rezultat u obliku pdf-a. Sljedeća slika prikazuje rješavanje kviza, klik na Sljedeće pitanje kada se dođe do zadnjeg pitanja i otvaranje forme za pregled rezultata.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/zadnjePitanjeIPdfDizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/zadnjePitanjeIPdfDizajn.PNG" />
</a><br/><br/>
Svi podaci potrebni za realizaciju slučaja _Rješavanje kviza_ prikazani su sljedećim isječkom ERA modela. Prikazane su samo tablice iz baze podataka koje su potrebne kod implementacije _Rješavanja kviza_. Podaci o ulogiranom korisniku i odabranom kvizu proslijeđeni su iz prethodnih formi.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/era_model_rjesavanje.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/era_model_rjesavanje.png" />
</a><br/><br/>
### 1.3.2. Detaljna specifikacija za F04 - dodavanje/brisanje učenika
Funkcionalnost dodavanja ili brisanja učenika dio je slučaja korištenja _Pregledavanje učenika_. Pogled za pregled svih učenika za koje je prijavljen nastavnik zadužen omogućuje direktno brisanje učenika odabirom s popisa ili dodavanje novog učenika klikom na gumb Dodaj učenika prilikom čega se otvara novi pogled za dodavanje novog učenika. Sljedeća slika prikazuje ekrane koji su realizacija funkcionalnosti F04 te slijed koji je potrebno pratiti da bi se pokrenuo pogled za dodavanje novog učenika.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/popisPlusDodajDizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/popisPlusDodajDizajn.PNG" />
</a><br/><br/>
Za dodavanje novog učenika potrebno je ispuniti sva polja na formi. Za kreiranje korisničkog imena i lozinke mogu se koristiti gumbovi Generiraj korisničko ime ili Generiraj lozinku koji generiraju korisničko ime ili lozinku te popunjavanju polja u kojima je potrebno upisati te podatke. Korisničko ime i lozinku moguće je i samostalno osmisliti i ručno upisati u tražena polja. Klikom na gumb Dodaj, učenik se dodaje u bazu te nastavnik prima poruku o (ne)uspješnom dodavanju. Sljedeća slika prikazuje dodavanje novog učenika, klik na Dodaj  i ispis poruke o uspješnom dodavanju.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodavanjePlusUspjesnoDizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/dodavanjePlusUspjesnoDizajn.PNG" />
</a><br/><br/>
Svi podaci potrebni za realizaciju slučaja _Pregledavanje učenika_ prikazani su sljedećim isječkom ERA modela. Prikazane su samo tablice iz baze podataka koje su potrebne kod implementacije _Pregledavanja učenika_. Podaci o ulogiranom korisniku proslijeđeni su iz prethodnih formi.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/era_model_pregledavanje_ucenika.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/era_model_pregledavanje_ucenika.png" />
</a><br/><br/>
### 1.3.3. Detaljna specifikacija za F06 - pregledavanje pitanja i odgovora za pojedini kviz
Pregledavanje pitanja i odgovora za pojedini kviz omogućuje brisanje nekog pitanja zajedno s odgovorima, ažuriranje pitanja i dodavanje novog pitanja.  Za pregled pitanja potrebno je najprije odabrati kviz za koji se pitanja žele pregledati. Sljedeća slika prikazuje ekrane koji su realizacija funkcionalnosti F06 te slijed koji je potrebno pratiti da bi se pokrenuo pregled pitanja i odgovora.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/pitanjaIOdgovoriDizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/pitanjaIOdgovoriDizajn.PNG" />
</a><br/><br/>
Pitanje zajedno sa odgovorima moguće je obrisati na način da se odabere pitanje i klikne na gumb Obriši pitanje. Ažuriranje i dodavanje pitanja su zapravo funkcionalnost F05 te klik na Ažuriraj pitanje ili Dodaj novo pitanje vode na formu za dodavanje pitanja pri čemu se podaci popune automatski ukoliko je odabrano Ažuriraj pitanje.<br/><br/>
Svi podaci potrebni za realizaciju slučaja _Pregledavanje pitanja i odgovora_ prikazani su sljedećim isječkom ERA modela. Prikazane su samo tablice iz baze podataka koje su potrebne kod implementacije _Pregledavanja pitanja i odgovora_. Podaci o ulogiranom korisniku, odabranom kvizu i nazivu odabrane cjeline proslijeđeni su iz prethodnih formi.
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/era_model_pregled_pitanja.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/era_model_pregled_pitanja.png" />
</a><br/><br/>
## 1.4. Nefunkcionalni zahtjevi
Uz funkcionalne zahtjeve koji opisuju kako aplikacija radi bitno je navesti i nefunkcionalne zahtjeve koji pokrivaju osobine sustava koje nisu navedene u funkcijskim zahtjevima, a bitne su za pravilno izvođenje aplikacije.<br/><br/>
**Sigurnost**
* svaki korisnik(osim superadmina) ima pristup samo onim korisnicima koji pripadaju istoj školi<br/>
U našem slučaju sigurnost se odnosi na pristup. Osigurano je da unutar aplikacije korisnici imaju pristup samo elementima aplikacije koji su za njih namijenjeni. Unutar aplikacije postoje četiri vrste uloga: superadmin, admin, nastavnik i učenik. 

**Dizajn**
* svako sučelje dizajnirano je na način da korisnik ima što jednostavnije i intuitivno korištenje<br/>
Korisničko sučelje za učenika razlikuje se od korisničkog sučelja za ostale uloge u aplikaciji. Svako sučelje sadrži izbornik s opcijama koje korisnika razumno vode kroz aplikaciju na način na koji je i zamišljeno. Boje i fontovi su prihvatljivog tipa.<br/>
* postoji pomoć korisnicima kojoj je moguće pristupiti u svakom koraku<br/>
U svakom koraku korisnicima je dostupna pomoć pritiskom na tipku F1 gdje može dobiti dodatne informacije o radu i korištenju aplikacije.

**Skalabilnost**
* sustav treba moći zadovoljavati sve zahtjeve i u slučaju povećanja broja korisnika<br/>
Ukoliko dođe do toga da sustav namjerava koristiti veći broj ljudi, aplikacija i dalje mora svima omogućiti nesmetan rad.

**Dostupnost**
* aplikacija je korisnicima dostupna bez prekida<br/>
Aplikacija je dostupna uvijek, što znači da se može koristiti 24/7 svaki dan u godini. Ukoliko dođe do greške, isporučitelj se istu obvezuje ispraviti u najkraćem mogućem roku.
* aplikacija je razvijena za Windows operacijske sustave<br/>

**Performanse**
* kratko vrijeme reagiranja na korisničku radnju<br/>
Aplikacija mora izvršavati određene korisničke zahtjeve očekivanom brzinom i bez velikog kašnjenja koje bi kočilo korisnika u radu i korištenju aplikacije. Poruke poslane mailom ne smiju imati preveliko kašnjenje.
* kod testiranja potrebno mjeriti vrijeme reagiranja<br/>

# 2. Specifikacija dizajna proizvoda
## 2.1. Namjena aplikacije(Valentina Tucelj)
Ova aplikacija namijenjena je učenicima viših razreda osnovnih škola i njihovim nastavnicima za lakšu i moderniju provjeru usvojenog znanja, a istovremeno i učenje ili ponavljanje gradiva kroz rješavanje raznih kvizova pripremljenih od strane nastavnika. S obzirom na trenutnu epidemiološku situaciju u cijelom svijetu, korištenje tehnologije više nije opcionalno nego je postalo nužno. Svrha aplikacije je olakšati nastavnicima pripremu kvizova za provjeru znanja, a učenicima kroz moderan i jednostavan dizajn omogućiti ponavljanje gradiva rješavajući kvizove.
## 2.2. Namjena dokumenta(Valentina Tucelj)
Namjena dokumenta je što detaljnije razraditi i opisati svaku od ranije navedenih funkcionalnosti koje aplikacija podržava. S ciljem da ovaj dokument kasnije bude od pomoći programerima i onima koji će nastaviti s implementacijom aplikacije i njezinih dijelova, dokument će obuhvatiti sve bitne aspekte svake funkcionalnosti
## 2.3. Opseg projekta(Valentina Tucelj)
Kako je već nekoliko puta navedeno, glavna funkcionalnost aplikacije jest rješavanje kviza za provjeru znanja od strane učenika. Nastavnicima je omogućeno dodavanje novih cjelina, ispita i pitanja, također mogu pratiti statistike učenika i njihovih pokušaja rješavanja. Za svaku školu postoji jedan admin koji je za tu školu zadužen i može toj školi dodavati nove nastavnike ili učenike. Također postoji i superadmin koji može kreirati nove škole i njihove admine tako da se aplikacija može koristi na više strana. Aplikacija će imati 4 različita početna korisnička sučelja, ovisno o tome da li se ulogirao superadmin, admin, nastavnik ili učenik. Sustav će se bazirati na centraliziranoj, relacijskoj bazi podataka.
## 2.4. Pohrana podataka aplikacije(Valentina Tucelj)
Podaci će biti pohranjeni i centraliziranoj, relacijskoj bazi podataka koja će se nalaziti na serveru kolegija, PI server.
## 2.5. Specifični zahtjevi
### 2.5.1. ERA model(Valentina Tucelj)
Sljedeća tablica ukratko opisuje entitete iz ERA modela danog u nastavku.
Entitet | Opis
------- | -------
tipovi_korisnika | Tablica tipovi_korisnika sadrži nazive svih uloga koje su u aplikaciji dozvoljene, to su superadmin, admin, nastavnik i učenik. Svaki od naziva ima pripadajući id.
korisnici | Tablica korisnici sadrži podatke o svim korisnicima aplikacije: primarni ključ - id, korisničko ime, lozinku, ime , prezime, mail, adresu, poštanski broj, status (aktivan - 1 ili neaktivan - 0), obavezan vanjski ključ tip_id na tablicu tipovi_korisnika i neobavezan vanjski ključ razred_id na tablicu razredi. Zadnji vanjski ključ je obavezno popuniti samo za korisnike koji su tipa učenik. 
skole | Tablica skole sadrži popis svih škola na kojima je aplikacija instalirana i koristi se. Atributi su: primarni ključ - id, naziv škole, adresa škole i obavezan vanjski ključ zaduzen_korisnik_admin na tablicu korisnici, to je admin pojedine škole. 
razredi | Popis svih razreda pojedine škole: primarni ključ - id, naziv razreda i vanjski ključ na tablicu škole da bi se moglo znati kojoj školi razred pripada.
predmeti | Tablica predmeti sadrži popis svih premeta koji se mogu pojaviti u višim razredima osnovnih škola: primarni ključ - id i naziv predmeta.
pripada | Slabi entitet za realizaciju veze više:više između tablica razredi i predmeti. Sadrži složeni primarni ključ koji se sastoji od vanjskog ključa razred_id na tablicu razredi i vanjskog ključa predmet_id na tablicu predmeti.
zaduzen_za | Slabi entitet za realizaciju veze više:više:više između tablica korisnici, razredi i predmeti. Odnosi se na korisnike koji su tipa nastavnik jer jedan nastavnik može biti zadužen za više razreda, ali i više predmeta isto tako za jedan razred može biti zaduženo više nastavnika, ovisno o predmetu.
cjeline | Tablica cjeline sadrži popis svih cjelina pojedinog razreda i predmeta: primarni ključ - id, naziv cjeline, dva vanjska ključa na tablice razredi i predmeti.
ispiti | Tablica ispita sadrži popis svih ispita koji su dostupni za rješavanje u pojedinoj cjelini: primarni ključ - id, naziv ispita i vanjski ključ na tablicu cjeline. 
pitanja | Tablica pitanja sadrži popis svih pitanja pojedinog ispita: primarni ključ - id, tekst pitanja te dva vanjska ključa na tablice ispiti i korisnici. Drugi vanjski ključ na tablicu korisnici bitan je iz razloga što želimo znati koji korisnik je kreirao pitanje.
ponudeni_odgovori | Tablica ponuđenih odgovora sadrži sve ponuđene odgovore na bilo koje pitanje, a pomoću vanjskog ključa na tablicu pitanja može se odrediti kojem točno pitanju su odgovori namijenjeni. Tablica sadrži sljedeće atribute: primarni ključ - id, tekst odgovora, boolean da li je odgovor točan ili ne i jedan vanjski ključ.
izabrao | Slabi entitet za realizaciju veze više:više između tablica korisnici i ispiti, prvenstveno namijenjena korisnicima tipa učenik. Sastoji se od složenog primarnog ključa i atributa datum i vrijeme početka rješavanja nekog kviza, datum i vrijeme završetka te atributa rezultat koji je po defaultu postavljen na 0.
dani_odgovori | Slabi entitet za realizaciju veze više:više između tablica korisnici i ponudeni_odgovori u kojoj se pamte svi dani odgovori pojedinog korisnika. Osim složenog primarnog ključa sadrži i atribut datum i vrijeme danog odgovora koji služi za utvrđivanje rezultata pojedinog pokušaja rješavanja kviza za provjeru znanja.

Sljedeća slika prikazuje ERA model i sve entitete sa pripadnim vezama koje je potrebno u bazi podataka kreirati da bi aplikacija funkcionirala na način na koji je zamišljeno.<br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/era_model.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/era_model.png" />
</a>
### 2.5.2. Okidači u bazi podataka(Valentina Tucelj)
U bazi podataka biti će kreiran okidač nad tablicom dani_odgovori koji se aktivirana nakon svakog dodavanja novog zapisa u tablicu i na temelju danog odgovora (koji može biti točan +1 bod ili netočan +0 bodova) izračunava i ažurira rezultat iz tablice izabrao za pokušaj rješavanja kviza koji je trenutno u tijeku.
## 2.6. Arhitektura sustava(Valentina Tucelj)
Sljedeća slika prikazuje arhitekturu sustava što uključuje osnovne komponente sustava i njihovu međusobnu povezanost. Internetska veza, točnije PC ili laptop spojen na internetsku vezu su bitni da se aplikacija može povezivati i pristupati bazi koja se nalazi na udaljenom serveru. Aplikacija je dostupna na PC - osobnom računalu ili laptopu, nije podržana na mobitelima.<br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/arhitektura.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/arhitektura.png" />
</a>
## 2.7. Korištenje aplikacije(Valentina Tucelj)
Aplikacija podržava četiri različita tipa korisnika i svaki od njih ima pristup određenim funkcionalnostima stoga je u nastavku pomoću dijagrama slučajeva korištenja za svaki tip korisnika prikazano kako bi koristio aplikaciju da postigne određeni cilj ili obavi neki posao koji je za njega predviđen. Dijagram slučajeva korištenja opisuje što sustav radi, ali s motrišta vanjskog promatrača i nije bitno kako sustav funkcionira iznutra. Svi dijagrami korištenja izrađeni su u online alatu Visual Paradigm.
### 2.7.1. Korištenje aplikacije - učenik
Učesnik _Učenik_ može aktivirati tri različita slučaja korištenja. Aktiviranjem slučaja korištenja _Prijava_ učesnik ima mogućnost prijave u sustav čime mu se omogućava aktivacija preostala dva slučaja korištenja. Prilikom prijave kontrola se predaje slučaju korištenja _Provjera podataka_ koja zatim u interakciji sa sporednim učesnikom _KvizDB_ koji je zapravo baza podataka na serveru, provjerava podatke koje je učesnik unio i na temelju njih ga prijavljuje s određenim tipom korisnika. Aktiviranje slučaja _Odabir kviza_ učesnik može odabrati razred, potom predmet, pa cjelinu i konačno kviz koji želi rješavati. Prilikom svakog od prije navedenih odabira kontrola se predaje slučaju korištenja _Ažuriraj popis_ koji zatim u interakciji sa sporednim učesnikom _KvizDB_ ažurira popis sljedećeg mogućeg odabira s obzirom na trenutni odabir. Zadnji slučaj koji učesnik _Učenik_ može aktivirati jest _Rješavanje kviza_. Rješavanje uključuje slučaj _Sljedeće pitanje_ budući da nakon svakog odgovorenog pitanja prelazi na sljedeće. _Prijava krivog pitanja_ je proširenje slučaja _Rješavanje kviza_ jer učesnik može prijaviti krivo pitanje ukoliko smatra da je to potrebno.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/ucenikusecase.vpd.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/ucenikusecase.vpd.png" />
</a>
### 2.7.2. Korištenje aplikacije - nastavnik
Učesnik _Nastavnik_ može aktivirati šest različitih slučajeva korištenja. Prva tri slučaja korištenja: _Prijava_, _Odabir kviza_ i _Rješavanje kviza_ identičnog su toka kao i kod učesnika _Učenik_. Slučaj korištenja _Pregled pitanja i odgovora_ uključuje slučaj _Odaberi cjelinu_ budući da je potrebno definirati za koju cjelinu i koji kviz se žele pogledati pitanja te ima tri proširenja _Dodaj pitanja i odgovore_, _Ažuriraj pitanja i odgovore_ i _Obriši pitanje_. Učesnik _Nastavnik_ ima mogućnost pregleda svih pitanja te može i dodavati nova pitanja zajedno sa ponuđenim odgovorima, ukoliko primijeti greške može ažurirati pitanja ili odgovore, ali isto tako može i obrisati kompletno pitanje. Sljedeći slučaj korištenja koji učesnik _Nastavnik_ može aktivirati jest _Pregledaj statistiku_ koji ima proširenje _Izvezi PDF_ jer nastavnik osim mogućnosti pregleda statistike za pojedinog učenika ili cijeli razred ima i mogućnost izvoza svih grafika i tablica u obliku PDF-a. Zadnji slučaj korištenja kojeg učesnik _Nastavnik_ može aktivirati je slučaj _Popis učenika_ gdje nastavnik ima popis svih svojih učenika te može dodati novog učenika (pri čemu mu nastavnik dodjeljuje korisničko ime i lozinku te ih učenik dobiva na mail) ili obrisati postojećeg učenika. _Dodaj učenika_ i _Izbriši učenika_ su zapravo proširenja slučaja _Popis učenika_. <br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/nastavnikusecase.vpd.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/nastavnikusecase.vpd.png" />
</a>
### 2.7.3. Korištenje aplikacije - admin
Učesnik _Admin_ može aktivirati sedam različita slučaja korištenja. Aktiviranjem slučaja korištenja _Prijava_ učesnik ima mogućnost prijave u sustav čime mu se omogućava aktivacija preostalih slučajeva korištenja. Prilikom prijave kontrola se predaje slučaju korištenja _Provjera podataka_ koja zatim u interakciji sa sporednim učesnikom _KvizDB_ koji je zapravo baza podataka na serveru, provjerava podatke koje je učesnik unio i na temelju njih ga prijavljuje s određenim tipom korisnika. Aktiviranje slučaja _Odabir kviza_ učesnik može odabrati razred, potom predmet, pa cjelinu i konačno kviz koji želi rješavati. Prilikom svakog od prije navedenih odabira kontrola se predaje slučaju korištenja _Ažuriraj popis_ koji zatim u interakciji sa sporednim učesnikom _KvizDB_ ažurira popis sljedećeg mogućeg odabira s obzirom na trenutni odabir. Učesnik _Admin_ jošmože aktivirati _Rješavanje kviza_. Rješavanje uključuje slučaj _Sljedeće pitanje_ budući da nakon svakog odgovorenog pitanja prelazi na sljedeće. _Prijava krivog pitanja_ je proširenje slučaja _Rješavanje kviza_ jer učesnik može prijaviti krivo pitanje ukoliko smatra da je to potrebno. Slučaj korištenja _Pregled pitanja i odgovora_ uključuje slučaj _Odaberi cjelinu_ budući da je potrebno definirati za koju cjelinu i koji kviz se žele pogledati pitanja te ima tri proširenja _Dodaj pitanja i odgovore_, _Ažuriraj pitanja i odgovore_ i _Obriši pitanje_. Učesnik _Admin_ ima mogućnost pregleda svih pitanja te može i dodavati nova pitanja zajedno sa ponuđenim odgovorima, ukoliko primijeti greške može ažurirati pitanja ili odgovore, ali isto tako može i obrisati kompletno pitanje. Sljedeći slučaj korištenja koji učesnik _Admin_ može aktivirati jest _Pregledaj statistiku_ koji ima proširenje _Izvezi PDF_ jer admin osim mogućnosti pregleda statistike za pojedinog učenika ili cijeli razred ima i mogućnost izvoza svih grafika i tablica u obliku PDF-a. Predzadnji slučaj korištenja kojeg učesnik _Admin_ može aktivirati je slučaj _Popis učenika_ gdje nastavnik ima popis svih svojih učenika te može dodati novog učenika (pri čemu mu dodjeljuje korisničko ime i lozinku te ih učenik dobiva na mail) ili obrisati postojećeg učenika. _Dodaj učenika_ i _Izbriši učenika_ su zapravo proširenja slučaja _Popis učenika_. Zadnji slučaj korištenja za admina je _Popis nastavnika_ i to je ujedno slučaj koji admin najviše koristi budući da je sve prethodno zapravo isto kao i kod nastavnika. Učesnik _Admin_ ima više prava nego _Nastavnik_ pa on uz sve funkcionalnosti nastavnika može i dodavati nove nastavnike ili brisati postojeće. Time su _Dodaj nastavnika_ i _Izbriši nastavnika_ proširenja slučaja _Popis nastavnika_.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/adminusecase.vpd.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/adminusecase.vpd.png" />
</a>
### 2.7.4. Korištenje aplikacije - superadmin
Učesnik _Superadmin_ najviša je razina uloge u aplikaciji. Uza sve funkcionalnosti prethodnih učesnika, za učesnika _Superadmin_ postoji još slučaj korištenja _Dodaj školu_. _Superadmin_ dodavanjem nove škole i njezinog admina u sustav zapravo omogućuje da se aplikacija koristi u novoj školi pa samim time u više škola, a ne samo jednoj. Slučaj korištenja _Dodaj školu_ predaje kontrolu slučaju _Dodijeli admina_ koji je uključen u prvi slučaj korištenja jer svaka škola mora imati jednog zaduženog admina koji onda za tu školu dodaje nastavnike. Ukoliko u bazi još ne postoji korisnik koji će postati admin potrebno je dodati novog nastavnika koji će promjenom tipa korisnika postati admin, stoga je _Dodaj nastavnika_ proširenje slučaja _Dodijeli admina_<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/superadminusecase.vpd.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/superadminusecase.vpd.png" />
</a>
## 2.8. Detaljna specifikacija rješavanja kviza(Valentina Tucelj)
U ovom dijelu bit će detaljno razrađen slučaj korištenja _Rješavanje kviza_ koji je prikazan na svim dijagramima slučajeva korištenja.
### 2.8.1. Naziv
UC1. _Rješavanje kviza_
### 2.8.2. Opis
Slučaj korištenja _Rješavanje kviza_ mogu aktivirati svi učesnici, ali predviđeno je da ga najviše koriste učesnici _Učenik_, ostalima je ovaj slučaj dostupan više iz razloga provjere da li sve radi kako bi trebalo. Nakon što _Učenik_ aktivira slučaj korištenja _Rješavanje kviza_ ima mogućnost **prijave krivog pitanja** na svakom pitanju koje mu je ponuđeno ukoliko smatra da pitanje nije dobro. Slučaj korištenja _Rješavanje kviza_ jednako se ponaša nakon aktivacije kod svih tipova učesnika.
### 2.8.3. Scenarij _Rješavanje kviza_
1. Korisnik pristupa formi za rješavanje kviza
2. Sustav prikazuje prvo pitanje iz baze za odabran kviz
3. Korisnik ima mogućnost odabira jednog točnog odgovora i prelaska na sljedeće pitanje pritiskom na gumb _Sljedeće pitanje_
4. Sustav nakon svakog pritiska na gumb _Sljedeće pitanje_ prikazuje novo(sljedeće) pitanje iz baze za odabran kviz dok se ne dođe do kraja
5. Ukoliko se dođe do zadnjeg pitanja nakon pritiska na gumb _Sljedeće pitanje_ korisnik dobiva prikaz sa svojim rezultatom
6. Na svakom pitanju korisniku je omogućena prijava krivog pitanja

Iznimke:<br/>
* Ukoliko korisnik ne odabere nijedan od ponuđenih odgovora, a pritisne na gumb _Sljedeće pitanje_ sustav prikazuje poruku greške.

Najprije ćemo još jednom prikazati kako je učesnik(u ovom slučaju bilo koji tip korisnika budući da svi imaju mogućnost aktivacije ovoj slučaja korištenja) u interakciji sa slučajem korištenja _Rješavanje kviza_. Učesnik nakon aktivacije slučaja korištenja ima mogućnost prijave krivog putanja i pregled danih odgovora sa slanjem rezultata u obliku PDF-a na mail i učeniku i zaduženom nastavniku.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/rjesavanjekvizausecase.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/rjesavanjekvizausecase.png" />
</a><br/><br/>

Inicijalna verzija dizajna forme za _Rješavanje kviza_ prikazana je sljedećom slikom. Za svako novo dohvaćeno pitanje forma se ne mijenja već samo vrijednosti labele za pitanje i radiobuttona za odgovore.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/rje%C5%A1avanjekvizaform.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/rje%C5%A1avanjekvizaform.PNG" />
</a><br/><br/>

Sljedeći dijagram aktivnosti opisuje unutarnju logiku slučaja korištenja _Rješavanje kviza_ i odnos između korisnika, desktop aplikacije i baze podataka.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/rje%C5%A1avanjekvizaaktivnost.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/rje%C5%A1avanjekvizaaktivnost.png" />
</a><br/><br/>

Za još bolje shvaćanje unutarnje logike slučaja korištenja _Rješavanje kviza_ dan je i dijagram slijeda za ovaj slučaj korištenja.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/rjesavanjekvizaslijed%20(2).png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/rjesavanjekvizaslijed%20(2).png" />
</a><br/><br/>

Dijagram klasa za ovaj slučaj korištenja prikazan je na sljedećoj slici.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/rjesavanjekvizaclass.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/rjesavanjekvizaclass.png" />
</a><br/><br/>
## 2.9. Detaljna specifikacija popis učenika - dodavanje/brisanje učenika(Valentina Tucelj)
U ovom dijelu bit će detaljno razrađen slučaj korištenja _Popis učenika_ koji je prikazan na dijagramima slučajeva korištenja za sve tipove korisnika osim za tip učenik.
### 2.9.1. Naziv
UC2. _Popis učenika_
### 2.9.2. Opis
Slučaj korištenja _Popis učenika_ mogu aktivirati svi učesnici osim učesnika _Učenik_, ali predviđeno je da ga najviše koriste učesnici _Nastavnik_, ostalima je ovaj slučaj dostupan više iz razloga provjere da li sve radi kako bi trebalo. Nakon što _Nastavnik_ aktivira slučaj korištenja _Popis učenika_ vidi popis svih učenika te ima mogućnost **dodavanja učenika** i **brisanja učenika**. Slučaj korištenja _Popis učenika_ jednako se ponaša nakon aktivacije kod svih tipova učesnika koji mogu aktivirati ovaj slučaj korištenja.
### 2.9.3. Scenarij _Popis učenika_
1. Korisnik pristupa formi sa popisom učenika
2. Sustav prikazuje sve učenike
3. Korisnik ima mogućnost dodavanja novog učenika ili brisanja postojećeg tako da ga odabere
4. Ako korisnik želi dodati novog učenika otvara mu se forma za dodavanje novog učenika

Iznimke:<br/>
* Ukoliko korisnik ne odabere nijednog učenika, a pritisne gumb _Obriši učenika_ sustav prikazuje poruku greške.

Najprije ćemo još jednom prikazati kako je učesnik(u ovom slučaju bilo koji tip korisnika osim učenika) u interakciji sa slučajem korištenja _Popis učenika_. Učesnik nakon aktivacije slučaja korištenja ima mogućnost dodavanja novog učenika ili brisanja postojećeg.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/popisucenikausecase.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/popisucenikausecase.png" />
</a><br/><br/>

Inicijalna verzija dizajna forme za _Popis učenika_ prikazana je sljedećom slikom.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/popisucenikadizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/popisucenikadizajn.PNG" />
</a><br/><br/>

Inicijalna verzija dizajna forme za _Dodaj novog učenika_ prikazana je sljedećom slikom.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodajnovogucenikadizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/dodajnovogucenikadizajn.PNG" />
</a><br/><br/>

Sljedeći dijagram aktivnosti opisuje unutarnju logiku slučaja korištenja _Popis učenika_ i odnos između korisnika, desktop aplikacije i baze podataka.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/popisucenikaaktivnost.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/popisucenikaaktivnost.png" />
</a><br/><br/>

Za još bolje shvaćanje unutarnje logike slučaja korištenja _Dodaj novog učenika_ dan je i dijagram slijeda za ovaj slučaj korištenja.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodajucenikaslijed.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/dodajucenikaslijed.png" />
</a><br/><br/>

Dijagram klasa za slučaj korištenja _Dodaj novog učenika_ prikazan je na sljedećoj slici.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodajucenikaclass.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/dodajucenikaclass.png" />
</a><br/><br/>
## 2.10. Detaljna specifikacija pregled pitanja i odgovora(Valentina Tucelj)
U ovom dijelu bit će detaljno razrađen slučaj korištenja _Pregled pitanja i odgovora_ koji je prikazan na dijagramima slučajeva korištenja za sve tipove korisnika osim za tip učenik.
### 2.10.1. Naziv
UC2. _Pregled pitanja i odgovora_
### 2.10.2. Opis
Slučaj korištenja _Pregled pitanja i odgovora_ mogu aktivirati svi učesnici osim učesnika _Učenik_, ali predviđeno je da ga najviše koriste učesnici _Nastavnik_, ostalima je ovaj slučaj dostupan više iz razloga provjere da li sve radi kako bi trebalo. Nakon što _Nastavnik_ aktivira slučaj korištenja _Pregled pitanja i odgovora_ vidi popis svih pitanja cjeline koju je prethodno odabrao te ima mogućnost **dodavanja pitanja i odgovora**, **ažuriranja pitanja i odgovora** i **brisanja pitanja** pa se time obrišu i pripadni ponuđeni odgovori. Slučaj korištenja _Pregled pitanja i odgovora_ jednako se ponaša nakon aktivacije kod svih tipova učesnika koji mogu aktivirati ovaj slučaj korištenja.
### 2.10.3. Scenarij _Pregled pitanja i odgovora_
1. Korisnik bira cjelinu za koju želi pogledati pitanja
2. Korisniku se prikazuje forma s popisom pitanja i odgovora
3. Korisnik ima mogućnost dodavanja novog pitanja, brisanja ili ažuriranja postojećeg tako da ga odabere
4. Ako korisnik želi dodati novo pitanje otvara mu se forma za dodavanje novog pitanja i odgovora

Iznimke:<br/>
* Ukoliko korisnik ne odabere nijedno pitanje, a pritisne gumb _Obriši pitanje_ sustav prikazuje poruku greške.

Najprije ćemo još jednom prikazati kako je učesnik(u ovom slučaju bilo koji tip korisnika osim učenika) u interakciji sa slučajem korištenja _Pregled pitanja i odgovora_. Učesnik nakon aktivacije slučaja korištenja ima mogućnost dodavanja novog pitanja, ažuriranja ili brisanja postojećeg.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/pregledpitanjaiodgovorausecase.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/pregledpitanjaiodgovorausecase.png" />
</a><br/><br/>

Inicijalna verzija dizajna forme za _Pregled pitanja i odgovora_ prikazana je sljedećom slikom.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/pregledpitanjadizajn.PNG" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/pregledpitanjadizajn.PNG" />
</a><br/><br/>

Sljedeći dijagram aktivnosti opisuje unutarnju logiku slučaja korištenja _Pregled pitanja i odgovora_ i odnos između korisnika, desktop aplikacije i baze podataka.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/pegledpitanjaaktivnost.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/pegledpitanjaaktivnost.png" />
</a><br/><br/>

Dijagram klasa za slučaj korištenja _Pregled pitanja i odgovora_ prikazan je na sljedećoj slici.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/pregledpitanjaclass.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/master/Documentation/pregledpitanjaclass.png" />
</a><br/><br/>




## 2.11. Detaljna specifikacija dodaj školu - dodavanje/brisanje moderatora/admina škole  
(Irena Peleš)
U nastavku će biti prikazan detaljno razrađen slučaj korištenja Dodaj školu koji je namijenjen učesniku Superadmin.
### 2.11.1. Naziv
_Dodaj školu_
### 2.11.2. Opis
Slučaj korištenja _Dodaj školu_ može aktivirati samo učesnik _Superadmin_ koji ima najvišu razinu uloge u aplikaciji. _Superadmin_ ima mogućnost dodavanja nove škole i njezinog admina u sustav čime je omogućeno da sustav koristi više škola. Slučaj korištenja _Dodaj školu_ veže se na slučaj _Dodaj admina_ koji je uključen u prvi slučaj korištenja. To znači da svaka škola koju _Superadmin_ doda mora imati pripadnog _Admina_ koji je zadužen za tu školu. _Admin_ potom dodaje _Nastavnike_. Ukoliko u bazi još ne postoji korisnik koji će postati _Admin_, potrebno je dodati novog _Nastavnika_ koji će promjenom tipa korisnika postati _Admin_, stoga je _Dodaj nastavnika_ proširenje slučaja _Dodijeli admina_.
### 2.11.3. Scenarij _Dodaj školu_
1. Korisnik (Superadmin) pristupa formi _Dodaj školu_
2. Sustav prikazuje sve škole
3. Korisnik ima mogućnost dodavanja nove škole ili brisanje postojeće odabirom na nju
4. Ako korisnik želi dodati novu školu otvara mu se forma za dodavanje nove škole
5. Superadmin školi dodjeljuje admina ili nastavnika kojeg kasnije mijenja u admina


Najprije ćemo prikazati odnos učesnika (u  ovom slučaju to je Superadmin) i slučaja korištenja Dodaj školu. Učesnik nakon aktivacije slučaja korištenja ima mogućnost dodavanja nove škole i admina pripadne škole.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodajskoluusecase.vpd.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/c7c2c3b97c18dc7c79fe62b471a4f53d6b15e39d/Documentation/dodajskoluusecase.vpd.png"/>
</a><br/><br/>  

Dijagram klasa za ovaj slučaj korištenja prikazan je na sljedećoj slici.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/dodajskoluclass.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/4d7569a698196e406707f2531d6e8ce33811a547/Documentation/dodajskoluclass.png" />
</a><br/><br/>




## 2.12. Detaljna specifikacija rješavanje kviza - Prijava krivog pitanja 
(Irena Peleš)
U nastavku će biti prikazan detaljno razrađen slučaj korištenja _Prijava krivog pitanja_ koji je namijenjen učesniku _Učenik_.
### 2.12.1. Naziv
_Prijava krivog pitanja_
### 2.12.2. Opis
Zadnji slučaj koji učesnik _Učenik_ može aktivirati jest _Rješavanje kviza_. Rješavanje uključuje slučaj _Sljedeće pitanje_ budući da nakon svakog odgovorenog pitanja prelazi na sljedeće. _Prijava krivog pitanja_ je proširenje slučaja _Rješavanje kviza_ jer učesnik može prijaviti krivo pitanje ili ponuđene odgovore ukoliko smatra da je to potrebno.
### 2.12.3. Scenarij _Prijavi krivo pitanje_
1. Učenik pristupa formi _Rješavanje kviza_
2. Sustav prikazuje kviz koji je trenutno dostupan za rješavanje i sve do sad riješene kvizove
3. _Učenik_ ima mogućnost prelaska na sljedeće pitanje, prijave krivog pitanja i slanje PDF-a
4. Ako _Učenik_ želi prijaviti krivo pitanje, otvara mu se forma za prijavu krivog pitanja


Najprije ćemo prikazati odnos učesnika (u  ovom slučaju to je _Učenik_) i slučaja korištenja _Prijavi krivo pitanje_. Učesnik nakon aktivacije slučaja korištenja ima mogućnost prijave krivog pitanja koje šalje _Nastavniku_.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/prijavakrivogpitanjausecase.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/24dfe03c261f37f76bf1eb5e308a9cbd86fb1308/Documentation/prijavakrivogpitanjausecase.png"/>
</a><br/><br/>  

Dijagram klasa za ovaj slučaj korištenja prikazan je na sljedećoj slici.<br/><br/>
<a href="https://raw.githubusercontent.com/foivz/pi21-vtucelj20-icuturic20-ipeles/master/Documentation/prijavakrivogpitanjaclass.png" target="_blank">
  <img src="https://github.com/foivz/pi21-vtucelj20-icuturic20-ipeles/blob/e73a5b04b04b67eee00cd88a9269ddf27b8b7f36/Documentation/prijavakrivogpitanjaclass.png" />
</a><br/><br/>
