# CISC i RISC modeli procesora

## Nastavna cjelina: Mikroprocesor

## 1. Uvod

Mikroprocesor je središnji dio računala koji izvršava instrukcije programa. Način na koji je skup instrukcija organiziran i kako ih procesor izvršava važan je za brzinu rada, potrošnju energije i područje primjene procesora. Dva osnovna pristupa projektiranju procesora su:

- **CISC** (*Complex Instruction Set Computer*)
- **RISC** (*Reduced Instruction Set Computer*)

Ova dva modela ne predstavljaju "bolji" i "lošiji" pristup, nego dva različita načina rješavanja istog problema: kako što učinkovitije izvršavati programske naredbe.

## 2. CISC model procesora

### Što znači CISC?

CISC je model procesora koji koristi **velik i složen skup instrukcija**. Jedna instrukcija može obaviti više operacija odjednom, na primjer dohvat podataka iz memorije, obradu i spremanje rezultata.

### Glavne karakteristike CISC modela

- velik broj instrukcija
- instrukcije mogu biti različite duljine
- podržano je više načina adresiranja
- jedna instrukcija često obavlja složeniji zadatak
- procesor ima složeniju upravljačku logiku
- program može imati manji broj instrukcija za isti zadatak

### Prednosti CISC modela

- složene operacije mogu se zapisati s manje instrukcija
- programski kod često zauzima manje memorije
- dobra kompatibilnost sa starijim programima i sustavima
- pogodan za opću namjenu i rad s velikim brojem postojećih aplikacija

### Nedostaci CISC modela

- složenije dekodiranje instrukcija
- veća složenost hardvera
- veća potrošnja energije u odnosu na jednostavnije modele
- teže je postići potpuno jednoliko i vrlo brzo izvođenje svake instrukcije

### Tipični primjeri CISC arhitekture

- Intel x86
- AMD x86-64

### Primjena CISC modela i važna svojstva za tu primjenu

| Primjena | Zašto je CISC prikladan? | Istaknuta svojstva |
|---|---|---|
| Stolna računala i prijenosnici | Važna je kompatibilnost s velikim brojem programa i operacijskih sustava. | široka softverska podrška, velika kompatibilnost, dobra opća namjena |
| Poslužitelji | Pokreću složene operacijske sustave, baze podataka i poslovne aplikacije. | snažna podrška za složen softver, kompatibilnost, visoke performanse za opće zadatke |
| Radne stanice | Koriste profesionalne programe koji ovise o dugogodišnjoj softverskoj podršci. | stabilnost platforme, podrška za postojeće aplikacije, jaka procesorska obrada |

## 3. RISC model procesora

### Što znači RISC?

RISC je model procesora koji koristi **manji i jednostavniji skup instrukcija**. Svaka instrukcija obično obavlja jednostavan zadatak i može se izvršiti vrlo brzo. Osnovna ideja je da se jednostavne instrukcije izvode učinkovito i ujednačeno.

### Glavne karakteristike RISC modela

- manji broj osnovnih instrukcija
- instrukcije su najčešće jednake ili vrlo slične duljine
- naglasak je na brzom izvođenju jednostavnih naredbi
- koristi se veći broj registara
- pristup memoriji je često organiziran po načelu **load/store**
- jednostavnija upravljačka logika olakšava cjevovodnu obradu (*pipeline*)

### Prednosti RISC modela

- manja potrošnja energije
- jednostavniji dizajn procesora
- vrlo dobra učinkovitost po vatu potrošene energije
- pogodan za visoke brzine rada i cjevovodnu obradu
- odličan za ugrađene i prijenosne uređaje

### Nedostaci RISC modela

- za isti zadatak ponekad je potrebno više instrukcija
- programski kod može biti veći nego kod CISC modela
- učinkovitost snažno ovisi o kvaliteti prevoditelja i optimizacije koda

### Tipični primjeri RISC arhitekture

- ARM
- RISC-V
- MIPS

### Primjena RISC modela i važna svojstva za tu primjenu

| Primjena | Zašto je RISC prikladan? | Istaknuta svojstva |
|---|---|---|
| Pametni telefoni i tableti | Uređaji rade na bateriju i trebaju štedjeti energiju. | mala potrošnja, manje zagrijavanje, dobra učinkovitost po vatu |
| Mikroupravljači i ugrađeni sustavi | Sustavi obavljaju točno određene zadatke i traže pouzdan rad. | jednostavnost, predvidivo izvođenje, mala potrošnja, niža cijena izvedbe |
| IoT uređaji | Potrebno je dugotrajno napajanje i mala potrošnja resursa. | energetska učinkovitost, mali fizički prostor, mogućnost rada s ograničenim napajanjem |
| Automobilska i industrijska elektronika | Važni su pouzdanost, stalnost rada i optimirana potrošnja. | stabilan rad, učinkovitost, dobra integracija u specijalizirane sustave |

## 4. Istaknute razlike između CISC i RISC modela

| Značajka | CISC | RISC |
|---|---|---|
| Značenje naziva | složen skup instrukcija | smanjen skup instrukcija |
| Broj instrukcija | velik | manji |
| Složenost instrukcija | veća, jedna instrukcija može obaviti više koraka | manja, instrukcije su jednostavne |
| Duljina instrukcija | često promjenjiva | često jednaka ili vrlo slična |
| Pristup memoriji | više instrukcija može raditi izravno s memorijom | tipično load/store pristup |
| Broj registara | obično manji | obično veći |
| Upravljanje procesorom | složenije | jednostavnije |
| Potrošnja energije | u pravilu veća | u pravilu manja |
| Veličina programskog koda | često manja | može biti veća |
| Tipična primjena | računala i poslužitelji opće namjene | mobilni, ugrađeni i energetski učinkoviti sustavi |

## 5. Pojednostavljeno objašnjenje razlike

Može se reći da CISC pokušava riješiti više posla unutar jedne instrukcije, dok RISC isti posao dijeli na više jednostavnih instrukcija koje se izvršavaju vrlo brzo.

- **CISC pristup:** "jedna instrukcija neka obavi više posla"
- **RISC pristup:** "više jednostavnih instrukcija neka se izvodi vrlo brzo"

## 6. Stvarni primjer složene CISC instrukcije

### Primjer iz stvarne arhitekture x86

Jedan stvarni primjer složenog CISC pristupa iz arhitekture **x86/x86-64** je oblik **`REP MOVSB`**. On služi za prijenos niza bajtova iz jednog dijela memorije u drugi.

U pojednostavljenom obliku vrijedi:

- `RSI` pokazuje na početak izvornog bloka podataka
- `RDI` pokazuje na početak odredišnog bloka podataka
- `RCX` sadrži broj bajtova koje treba kopirati

Instrukcija **`REP MOVSB`** zatim ponavlja operaciju kopiranja dok brojač ne dođe do nule. To znači da u pozadini obavlja više radnji:

- čita bajt s adrese na koju pokazuje `RSI`
- zapisuje taj bajt na adresu na koju pokazuje `RDI`
- pomiče `RSI` na sljedeći bajt
- pomiče `RDI` na sljedeći bajt
- smanjuje `RCX`
- provjerava treba li ponoviti postupak

To je dobar primjer CISC filozofije, jer se iz perspektive programera mnogo posla obavlja jednom složenom naredbom.

Primjer zapisa:

```asm
REP MOVSB
```

### Kako bi sličan posao izgledao u RISC pristupu?

U RISC pristupu isti se posao obično razlaže na više jednostavnih instrukcija. Pojednostavljen primjer u stilu **RISC-V** može izgledati ovako:

```asm
petlja:
	lbu t0, 0(a0)
	sb  t0, 0(a1)
	addi a0, a0, 1
	addi a1, a1, 1
	addi a2, a2, -1
	bne a2, x0, petlja
```

Za učenike koji se prvi put susreću s ovakvim zapisom, korisno je pročitati ga ovako:

- `petlja:` je oznaka mjesta u programu na koje se procesor može vratiti
- `a0`, `a1`, `a2` i `t0` su nazivi registara, odnosno vrlo malih i vrlo brzih memorijskih mjesta unutar procesora
- `x0` je poseban registar koji uvijek ima vrijednost `0`

Zato posljednji redak:

```asm
bne a2, x0, petlja
```

znači: **ako `a2` nije jednak nuli, vrati se na početak petlje**.

To se može razumjeti i potpuno običnim jezikom:

- uzmi jedan bajt iz izvora
- spremi ga na odredište
- pomakni se na sljedeći bajt
- smanji brojač za 1
- ako još ima bajtova za kopiranje, ponovi postupak

Značenje registara u ovom primjeru je:

- `a0` sadrži adresu izvornog podatka
- `a1` sadrži adresu odredišta
- `a2` sadrži broj bajtova koje još treba kopirati
- `t0` privremeno prima jedan učitani bajt

U tom se slijedu svaka instrukcija bavi samo jednim jednostavnim zadatkom:

- `lbu` učita jedan bajt iz memorije
- `sb` spremi jedan bajt u memoriju
- `addi` poveća adresu ili smanji brojač
- `bne` provjeri treba li se petlja ponoviti

Ovdje se jasno vidi razlika:

- kod **CISC** pristupa jedna složena instrukcija opisuje cijeli postupak kopiranja
- kod **RISC** pristupa isti se posao sastavlja od više jednostavnih koraka

### Veza s vanjskim sabirnicama

Bez obzira na stil instrukcija, prijenos podataka se i dalje mora ostvariti preko sabirnica:

- adresna sabirnica najprije nosi adresu izvornog bajta, a zatim adresu odredišnog bajta
- podatkovna sabirnica prenosi bajt koji se kopira
- upravljačka sabirnica određuje trenutak čitanja i trenutak pisanja

Kod instrukcije **`REP MOVSB`** ti se koraci ponavljaju više puta automatski, dok se kod RISC pristupa isto ponavljanje vidi izravno u programu kroz petlju.

### Uloga pipelininga

**Pipelining** ili **cjevovodna obrada** znači da procesor pokušava preklopiti faze rada više instrukcija. Umjesto da jednu instrukciju potpuno završi pa tek onda započne sljedeću, procesor radi kao proizvodna traka.

Važno je naglasiti sljedeće: tijekom **jednog takta** procesor ne vodi **istu instrukciju** kroz više faza odjednom. Umjesto toga, **više različitih instrukcija** istodobno se nalazi u različitim fazama rada.

Na primjer, u istom taktu može vrijediti:

- jedna instrukcija se dohvaća iz memorije
- druga se dekodira
- treća se izvršava u ALU
- četvrta pristupa memoriji
- peta upisuje rezultat

To je moguće zato što su faze cjevovoda izvedene kao odvojeni dijelovi sklopa. Na kraju svakog takta međuspremnici između faza predaju rezultate u sljedeću fazu.

Tipične faze mogu biti:

- **IF** (*Instruction Fetch*) - dohvat instrukcije
- **ID** (*Instruction Decode*) - dekodiranje instrukcije
- **EX** (*Execute*) - izvođenje operacije
- **MEM** (*Memory Access*) - pristup memoriji
- **WB** (*Write Back*) - upis rezultata

Pojednostavljen prikaz preklapanja instrukcija:

| Takt | Instrukcija 1 | Instrukcija 2 | Instrukcija 3 |
|---|---|---|---|
| 1 | IF |  |  |
| 2 | ID | IF |  |
| 3 | EX | ID | IF |
| 4 | MEM | EX | ID |
| 5 | WB | MEM | EX |
| 6 |  | WB | MEM |
| 7 |  |  | WB |

Ovaj prikaz je **pojednostavljen, ali ispravan** za objašnjenje osnovne ideje cjevovoda. On pokazuje kako se nakon početnog "punjenja" cjevovoda više instrukcija obrađuje paralelno po fazama. U idealnom slučaju, nakon što se cjevovod napuni, procesor može dovršavati približno **jednu instrukciju po taktu**.

Treba ipak znati da stvarni procesori mogu imati odstupanja:

- neke instrukcije ne koriste sve faze na isti način
- grananja mogu uzrokovati zastoj ili pražnjenje dijela cjevovoda
- pristup memoriji može trajati dulje od očekivanog

Zato tablica ne prikazuje sve složenosti stvarnog procesora, nego osnovni školski model koji služi za razumijevanje principa rada.

RISC pristup je vrlo pogodan za pipelining zato što su instrukcije jednostavne, slične duljine i imaju pravilniji tijek izvođenja. Zato procesor lakše raspoređuje više instrukcija kroz različite faze cjevovoda.

Kod CISC pristupa instrukcije mogu biti složenije i različite duljine, pa je njihovo dekodiranje i raspoređivanje teže. Zbog toga moderni x86 procesori često interno prevode složene CISC instrukcije u više jednostavnijih **mikrooperacija**, koje se zatim mogu učinkovitije obrađivati u cjevovodu.

Važna nastavna poruka je sljedeća:

- **CISC** skraćuje program s gledišta programera
- **RISC** pojednostavnjuje izvođenje s gledišta unutarnje organizacije procesora
- **pipelining** posebno dobro iskorištava pravilne i jednostavne instrukcije

## 7. Važna napomena za suvremene procesore

Današnja podjela nije uvijek potpuno stroga. Moderni procesori često kombiniraju ideje oba pristupa.

- Moderni **x86** procesori pripadaju CISC skupini, ali unutar procesora složene instrukcije često prevode u jednostavnije mikrooperacije.
- Moderni **ARM** procesori pripadaju RISC skupini, ali mogu sadržavati dodatna proširenja i optimizacije koje ih čine vrlo moćnima.

Zato je danas ispravnije govoriti o **dizajnerskoj filozofiji** nego o potpuno odvojenim i nepromjenjivim skupinama.

## 8. Izvođenje programa

### Put od izvornog koda do rada procesora

Kada učenik ili programer napiše program, procesor ne može izravno razumjeti tekst zapisan u programskom jeziku kao što su C, C++ ili Python. Da bi se program mogao izvršiti, prolazi kroz nekoliko koraka.

1. **Pisanje izvornog koda** - program se zapisuje u programskom jeziku razumljivom čovjeku.
2. **Prevođenje programa** - prevoditelj (*compiler*) ili asembler pretvara program u strojni kod, odnosno u niz binarnih instrukcija koje procesor razumije.
3. **Pohrana programa u memoriju** - operacijski sustav učitava program iz vanjske memorije u glavnu memoriju RAM.
4. **Dohvat instrukcije** - procesor iz memorije dohvaća sljedeću instrukciju.
5. **Dekodiranje instrukcije** - upravljačka jedinica određuje što ta instrukcija znači.
6. **Izvršenje instrukcije** - ALU ili drugi dijelovi procesora obavljaju traženu operaciju.
7. **Spremanje rezultata** - rezultat se sprema u registar, memoriju ili se šalje ulazno-izlaznom uređaju.

Taj se postupak stalno ponavlja i naziva se **ciklus instrukcije**: dohvat, dekodiranje i izvođenje.

### Primjer jednostavnog programa

Primjer u jeziku C:

```c
int a = 5;
int b = 3;
int zbroj = a + b;
```

Značenje programa je jednostavno: u memoriji postoje dvije vrijednosti, 5 i 3, a procesor treba izračunati njihov zbroj i spremiti rezultat.

Na strojnoj razini to se može pojednostavljeno opisati ovako:

1. procesor dohvaća vrijednost varijable `a` iz memorije
2. procesor dohvaća vrijednost varijable `b` iz memorije
3. ALU zbraja te dvije vrijednosti
4. rezultat se sprema na memorijsku lokaciju varijable `zbroj`

Kod **RISC** procesora to se često izvodi kroz više jednostavnih instrukcija tipa učitaj, zbroji, spremi. Kod **CISC** procesora isti se posao može izvesti s manjim brojem složenijih instrukcija. Upravo se tu vidi osnovna razlika između ta dva pristupa.

### Što se događa u procesoru tijekom izvođenja?

Važni dijelovi procesora u ovom postupku su:

- **programsko brojilo (PC)** - čuva adresu sljedeće instrukcije
- **upravljačka jedinica** - upravlja redoslijedom rada procesora
- **registri** - privremeno pohranjuju podatke i adrese
- **ALU** - izvodi aritmetičke i logičke operacije

Pojednostavljeni tijek rada izgleda ovako:

1. PC sadrži adresu prve instrukcije.
2. Ta adresa se šalje u memoriju.
3. Memorija vraća instrukciju procesoru.
4. Procesor prepoznaje radi li se o čitanju podatka, zbrajanju, skoku ili spremanju rezultata.
5. Ako je potreban podatak iz memorije, procesor dohvaća i njega.
6. ALU obavlja računsku operaciju.
7. Rezultat se sprema.
8. PC prelazi na sljedeću instrukciju.

### Vanjske sabirnice tijekom izvođenja programa

Vanjske sabirnice povezuju mikroprocesor s memorijom i ulazno-izlaznim jedinicama. U osnovi razlikujemo:

- **adresnu sabirnicu** - njome procesor šalje adresu memorijske lokacije ili uređaja
- **podatkovnu sabirnicu** - njome se prenose instrukcije i podaci
- **upravljačku sabirnicu** - njome se šalju upravljački signali, na primjer čitanje, pisanje, prekid ili sinkronizacija rada

### Skica blok dijagrama: CPU - memorija - sabirnice

U ovom prikazu pod pojmom **memorija** misli se na **glavnu odnosno radnu memoriju (RAM)**. Vanjska memorija, kao što su SSD ili tvrdi disk, služi za trajnu pohranu programa, ali procesor tijekom izvođenja programa najčešće izravno komunicira upravo s RAM-om.

```mermaid
flowchart LR
	CPU["CPU / mikroprocesor<br/>PC, upravljačka jedinica,<br/>registri, ALU"]
	RAM["Radna memorija (RAM)<br/>instrukcije i podaci"]
	IO["Ulazno-izlazne jedinice<br/>tipkovnica, zaslon, disk, mreža"]

	CPU -->|adresna sabirnica| RAM
	CPU -->|upravljačka sabirnica| RAM
	CPU <-->|podatkovna sabirnica| RAM

	CPU -->|adresna sabirnica| IO
	CPU -->|upravljačka sabirnica| IO
	CPU <-->|podatkovna sabirnica| IO
```

Tumačenje dijagrama:

- CPU preko **adresne sabirnice** bira memorijsku lokaciju ili uređaj s kojim želi komunicirati.
- Preko **upravljačke sabirnice** određuje radi li se o čitanju, pisanju ili nekoj drugoj upravljačkoj akciji.
- Preko **podatkovne sabirnice** dvosmjerno putuju instrukcije i podaci.
- RAM sadrži program i podatke koji su trenutačno potrebni za rad.
- Ulazno-izlazne jedinice komuniciraju s procesorom preko istih osnovnih vrsta sabirnica.

### Stanje sabirnica u pojedinim koracima

| Korak | Adresna sabirnica | Podatkovna sabirnica | Upravljačka sabirnica | Objašnjenje |
|---|---|---|---|---|
| Dohvat instrukcije | procesor postavlja adresu instrukcije iz PC-a | memorija šalje binarni zapis instrukcije prema procesoru | aktivan signal čitanja iz memorije | procesor dohvaća sljedeću instrukciju programa |
| Dohvat podatka `a` | procesor postavlja adresu varijable `a` | memorija šalje vrijednost `5` prema procesoru | aktivan signal čitanja | podatak se prenosi u registar procesora |
| Dohvat podatka `b` | procesor postavlja adresu varijable `b` | memorija šalje vrijednost `3` prema procesoru | aktivan signal čitanja | drugi podatak se prenosi u registar |
| Zbrajanje u ALU | nema nužno nove vanjske adrese | vanjska sabirnica uglavnom nije aktivna za sam izračun | upravljački signali određuju internu operaciju | zbrajanje se najčešće odvija unutar procesora |
| Spremanje rezultata | procesor postavlja adresu varijable `zbroj` | procesor šalje vrijednost `8` prema memoriji | aktivan signal pisanja u memoriju | rezultat se upisuje u RAM |

### Važna napomena za učenike

Nazivi pojedinih signala na upravljačkoj sabirnici ovise o konkretnoj arhitekturi procesora, ali je osnovna ideja uvijek ista:

- procesor mora odabrati **adresu**
- mora odrediti radi li se o **čitanju** ili **pisanju**
- podatak ili instrukcija moraju se prenijeti preko **podatkovne sabirnice**

Zato se može reći da se tijekom izvođenja programa na vanjskim sabirnicama stalno izmjenjuju adrese, podaci i upravljački signali.

### Veza s CISC i RISC modelima

- Kod **CISC** procesora jedna instrukcija može uzrokovati složeniji niz unutarnjih radnji, pa je izvođenje pojedine instrukcije često složenije.
- Kod **RISC** procesora pojedina instrukcija je jednostavnija, pa je tijek rada pravilniji i lakši za cjevovodnu obradu.
- Bez obzira na razlike, oba modela moraju dohvaćati instrukcije, podatke i upravljati prijenosom preko sabirnica.

## 9. Zaključak

CISC i RISC predstavljaju dva važna pristupa gradnji procesora.

- **CISC** je usmjeren na složenije instrukcije, kompatibilnost i široku primjenu u računalima opće namjene.
- **RISC** je usmjeren na jednostavnost, brzinu izvođenja jednostavnih instrukcija i energetsku učinkovitost.

U nastavi je važno naglasiti da se izbor između CISC i RISC modela povezuje s namjenom uređaja:

- kada je važna kompatibilnost i rad sa složenim postojećim softverom, češće se koristi **CISC**
- kada su važni mala potrošnja, pouzdanost i rad u prijenosnim ili ugrađenim uređajima, češće se koristi **RISC**

## 10. Kratki sažetak za učenike

- **CISC**: više i složenije instrukcije, često manji programski kod, čest u osobnim računalima i poslužiteljima.
- **RISC**: manje i jednostavnije instrukcije, brza i učinkovita izvedba, čest u mobitelima, mikroupravljačima i ugrađenim sustavima.
- Oba modela imaju važnu ulogu u suvremenim računalnim sustavima.