# KINO NOX Lite

Statiskā PB7 mācību lietotne. Atveriet `index.html` pārlūkā: nav vajadzīgs .NET, datubāze, internets vai serveris. Vietējā mapē `assets/` atrodas kino zāles un filmu plakātu attēli.

**Versija 0.7.16**

## Kas ir lokāls

- katalogs ar alfabētisku kārtojumu, žanra filtru un filtru **Šodien**;
- filmas kartīte ar režisoru, aktieriem, vērtējumu un treileri;
- seansi ar datumu, laiku, zāli un cenu (grupēti pa dienām);
- vietu plāns ar 10 minūšu rezervācijas taimeri;
- septiņi biļešu veidi ar atšķirīgām cenām: pieaugušo, skolēna, studenta, seniora, bērnu, **ģimenes** (no 4 personām, −20 %) un **VIP** (pirmās rindas, +50 %);
- atlaižu kodi ar **termiņu** (tukšs = bez termiņa; beidzies kods tiek noraidīts), cenu kopsavilkums ar PVN, digitālā biļete ar cenu un datumu;
- tukšs atlaižu koda lauks atbild uzreiz: «Lūdzu, ievadiet atlaižu kodu.»;
- maksājuma forma ar kartes laukiem (numurs, vārds, derīguma termiņš, CVC) un ievades pārbaudi;
- maksājums tiek apstrādāts uzreiz: pēc apstiprināšanas redzams stāvoklis «Maksājums tiek apstrādāts…», un iznākums (apstiprināts, maksājuma atsauce, laiks, maskēti kartes pēdējie 4 cipari) parādās biļetē vienā solī;
- CVC kods netiek saglabāts ne `localStorage`, ne pasūtījumā — glabājas tikai maskēti `•••• 1234` un maksājuma atsauce;
- profils ar reģistrāciju, paroles prasībām, bloķēšanu un pagaidu paroli;
- **0.7.2 — reģistrācija ar personas datiem** (US-KN26-14): vārds, uzvārds, personas kods (11 cipari), tālrunis, dzīvesvieta, dzimšanas datums un parole; pieslēgšanās paliek e-pasts + parole; profils rāda ievadītos datus, parole joprojām jaucējvērtībā;
- parole glabājas **jaucējvērtībā** (lietotāja sāls + 1000 reižu SHA-256), nevis atklātā tekstā; vecāki dati tiek pārrakstīti automātiski pirmajā atvēršanā;
- **sesija beidzas pēc 30 minūtēm** (US-13.02): atlikums redzams profilā; kamēr notiek pirkums — vietu izvēle, grozs vai maksājums — laiks tiek atlikts un lietotāju neizraksta;
- biļetes atcelšana (ne vēlāk kā 24 h pirms seansa) un naudas atmaksa;
- **0.7.3 — komisija par atcelšanu 30 %** (US-KN26-87): pircēja atcelšanā tiek ieturēta komisija 30 % no atcelto vietu cenas, atlikusī summa tiek atmaksāta; komisija redzama biļetē un paziņojumā, atsevišķi par daļēju atcelšanu. Ja seansu atcēla kinoteātris, komisijas nav — paliek pilna atmaksa;
- **biļetes atcelšana ar saiti no (simulētā) e-pasta**: biļetē ir poga, kas parāda saiti ar biļetes tokenu;
- **0.7.16 — trīs klases defekti laboti** (TD26-BUG-01/02/03): filmai «Nakts maiņa» tagad ir lomas
  (agrāk «Lomās: –»); seansi vairs neiesalst — glabātava atceras enkurdienu (`rollDate`) un pie katras
  atvēršanas nobīda seansus līdz šodienai, tāpēc filtrs «Šodien» atkal rāda filmas (agrāk pēc pāris
  nedēļām — «0 filmas» un tikai «Pārdošana beigusies»); atceļot biļeti no biļetes lapas, komisija 30 %
  un atmaksa tiek rēķināta no **faktiski samaksātās summas** (ar atlaidi), nevis no seansa cenas;
- **0.7.15 — konts tiek bloķēts pēc TRĪS nepareiziem paroles mēģinājumiem, uz 24 stundām** (KN26-BUG-12,
  US-KN26-21): agrāk bloķēšana iestājās tikai pēc ceturtā mēģinājuma un bija bez termiņa. Tagad pēc
  24 stundām konts atslēdzas pats, un divi nepareizi mēģinājumi joprojām neko nebloķē;
- **0.7.14 — biļetes īpašnieks atceļ biļeti no operatora paneļa** (KN26-BUG-08, US-KN26-85): pasūtījuma
  rindā ir poga «Atcelt biļeti» ar to pašu noteikumu kā pircējam — ne vēlāk kā 24 h pirms seansa
  (citādi pogas vietā pasaka, kāpēc nevar). Komisija 30 %, atmaksa, vietas atbrīvojas, rinda tiek
  atzīmēta «Atcelta», darbība nonāk audita žurnālā;
- **0.7.13 — pieslēgšanās lauks seko izvēlētajam veidam** (KN26-BUG-02): izvēloties «Tālruņa numuru» vai
  «Personas kodu», mainās lauka nosaukums, piemērs un tastatūras tips (agrāk visos trijos gadījumos
  palika «E-pasts», lai gan lauks pieņem arī tālruni un personas kodu);
- **0.7.12 — biļetes atcelšana paskaidro savu logu** (KN26-BUG-10): ja līdz seansam palicis mazāk par
  24 h, biļetes lapā tagad ir teikts, ka atcelt vairs nevar (biļetes noteikumi), nevis poga vienkārši
  pazūd. Pats 24 h noteikums nav mainīts;
- **0.7.11 — rezervācijas taimeris sākas ar vietas izvēli** (KN26-BUG-01): tukšā vietu lapā
  taimeris vairs neskaita laiku (rāda «—»), un 10 minūtes sāk skaitīt no pirmās izvēlētās vietas.
  Agrāk cilvēks, kurš vietas izvēlējās ilgāk par 10 minūtēm, maksājumā saņēma
  «Rezervācijas laiks ir beidzies — pasūtījums anulēts»;
- **0.7.10 — trīs blokieri noņemti**: pieslēgšanās ar **tālruņa numuru** un **personas kodu** (US-KN26-19),
  poga «Pieslēgties ar Google (simulēts)» (US-KN26-08), operatora panelī **pasūtījumu saraksts** un
  **vietas maiņa** bez pircēja ziņas (US-KN26-27);
- **0.7.9 — ātrā reģistrācija** (US-KN26-65): poga «Ātri: tikai e-pasts un parole» izveido kontu bez
  personas datiem, kamēr pilnā reģistrācija (US-KN26-14) joprojām pieprasa visus laukus;
- **0.7.7 — datu pārnese starp pārlūkiem BEZ servera**: profilā «Eksportēt datus (fails)» saglabā `.json`,
  citā pārlūkā «Importēt datus no faila» to ielādē — konti, paroles un pasūtījumi pārceļas, tad pieslēdzas
  ar savu e-pastu. Nekāds Python un serveris nav vajadzīgs;
- **0.7.8 — servera režīms vienā failā**: `server/kino-server.exe` (Windows, bez instalācijas) —
  dubliklikšķis, un pārlūks atveras pats; konti, paroles, pasūtījumi un vietas kļūst kopīgi visiem
  pārlūkiem tajā pašā datorā, tāpēc pieslēgšanās un biļete strādā no JEBKURA pārlūka (īsta «servera
  imitācija»); kas pieslēdzies un kāda valoda — paliek katram pārlūkam atsevišķi. `file://` režīms nemainās.
- 0.7.6: saite no e-pasta atveras arī tad, ja lapa jau atvērta (hashchange) — agrāk klikšķis neko nedarīja;
- **0.7.5 — saite no e-pasta rāda PAŠU biļeti** (US-KN26-76): filma, seanss, vietas, cena, QR kods un poga «Drukāt / saglabāt PDF»; atcelšana un komisijas paskaidrojums paliek tajā pašā lapā;
- ja seansu atceļ kinoteātris, pircējam ir **izvēle**: pieprasīt atmaksu vai saņemt citu biļeti tajā pašā filmā;
- operatora panelis ar pieslēgšanos: filmu pievienošana, labošana, dzēšana, seansu izveide, **labošana** un atcelšana, atlaižu kodu pārvaldība (ar termiņu), audita žurnāls;
- **kopīgs vietu stāvoklis starp pārlūka cilnēm** (servera emulācija mācību videi): pirms pirkuma apstiprināšanas aizņemtās vietas tiek pārlasītas no glabātavas, un citu cilņu izmaiņas ienāk uzreiz — divu pircēju scenāriju var izpildīt divās cilnēs;
- dati tiek glabāti konkrētā pārlūka `localStorage` glabātuvē;
- poga **Atiestatīt datus** atgriež sākuma stāvokli.

## Kā atvērt

**Vienkāršākais ceļš (ieteicams studentiem):** lejupielādēt **vienu failu** `standalone/KinoNoxLite.html` un atvērt to ar dubultklikšķi. Tajā jau ir iekšā visa lapa, stili, skripti un attēli — nav vajadzīga neviena papildu mape, serveris vai internets.

Viena faila versiju pārbūvē ar `python3 standalone/build.py` (vajadzīgs Python 3 un Pillow).

**Pilnā versija:** lejupielādēt visu repozitoriju (Code → Download ZIP), atarhivēt un atvērt `index.html`. Šajā versijā attēli tiek ņemti no mapes `assets/`, tāpēc failam jāatrodas blakus `styles.css`, `imagery.css`, `app.js` un `assets/` — citādi lapa paliks bez noformējuma.

Pārbaudīts: ja pārlūks aizliedz `localStorage` (piemēram, stingros drošības režīmos), lietotne turpina darboties un parāda paziņojumu, ka dati netiks saglabāti.

## Maksājuma dati (mācību vide)

Maksājumu pakalpojums šeit ir **simulēts**: nekādi dati nekur netiek sūtīti. Ievadiet tikai testa kartes datus, piemēram:

| Lauks | Piemērs |
|---|---|
| Kartes numurs | `4242 4242 4242 4242` |
| Vārds uz kartes | `MĀCĪBU KARTE` |
| Derīguma termiņš | `12/28` (nākotnē) |
| CVC | `123` |

Īstus kartes datus šeit ievadīt nedrīkst. Pārbaudot saglabāšanu, skatieties pārlūka Storage: CVC kods tur nav atrodams.

## Operatora piekļuve (mācību vide)

Operatora parole: `op2026`

## Mācību robeža

Maksājumu pakalpojums un e-pasta nosūtīšana šeit ir **simulēti**: maksājums tiek apstrādāts uzreiz lokāli, bet e-pasts netiek sūtīts — tā vietā biļetē ir redzama saite, kas e-pastā būtu. Vairāku lietotāju vienlaicīga rezervācija ir **emulēta** pārlūka ietvaros (kopīgs vietu stāvoklis starp cilnēm), jo īsta servera šeit nav; daudzvalodu saskarne nav iekļauta.
Lietotne ir paredzēta prasību analīzei, backlog darbam, pieņemšanas kritērijiem un manuālajai testēšanai.

Īstas paroles, īsti maksājumu dati vai persondati nav jāievada. Paroles jaucēšana ir mācību līmenī (sāls + atkārtots SHA-256 pārlūkā); produkcijas sistēmā šeit būtu PBKDF2/argon2 ar lielāku iterāciju skaitu un jaucēšana servera pusē.

## Versiju vēsture

- **0.4.0** — septiņi biļešu veidi, tostarp ģimenes un VIP (US-06.01 / US-15.04); tukša atlaižu koda lauka paziņojums (US-07.02 / US-15.05); atlaižu koda termiņš operatora panelī (US-07.03 / US-15.11); seansa labošana un strādājoša poga seansa rindā (US-11.01 / US-15.06); biļetes atcelšana ar saiti no e-pasta (US-10.03 / US-15.07); pircēja izvēle pēc kinoteātra atceltā seansa (US-10.04 / US-15.08); kopīgs vietu stāvoklis starp pārlūka cilnēm (US-05.03 / US-15.09); sesijas noildze ar pirkuma aizsardzību (US-13.02 / US-15.10).
- **0.7.1** — atgrieztie klases defekti: aizņemtās zāles operatora formā nav izvēlamas (BUG-11), paziņojums par atlaides kodu redzams tieši «Atlaižu kodu» blokā un kā paziņojums (BUG-12, BUG-13), ratiņkrēsla vieta atzīmēta ar ♿ un iekļauto stilu, tāpēc redzama arī ar vecu CSS kešatmiņā (BUG-59).
- **0.7.0** — saskarnes valodas maiņa (LV / RU / EN) galvenē, jebkurā lapā: US-15.01, US-15.02. Valodas izvēle saglabājas pārlūkā, un ievadītie dati (e-pasts, kartes lauki, atlaides kods, meklēšana, operatora formas) valodas maiņas laikā nepazūd.
- **0.6.2** — rezervācijas laiks (10 min) tagad darbojas arī grozā un maksājuma lapā: taimeris redzams, un pēc 00:00 pasūtījums tiek anulēts (BUG-17, US-05.02).
- **0.6.1** — leģenda norāda, kuras tieši vietas zālē ir paredzētas ratiņkrēslam («Invalīdu vieta: E1»); bez tā bija jāuzmin pēc krāsas (BUG-59).
- **0.6.0** — seši klases atrastie defekti izlaboti: ne vairāk kā 8 vietas vienā pirkumā (US-05.05 / BUG-16), atlaide virs 50 % netiek pieņemta (US-07.03 / BUG-12, BUG-13), divi seansi vienā zālē nevar pārklāties — ņemot vērā filmas ilgumu (US-11.01 / BUG-11), e-pasta lauks pārcelts uz maksājuma bloku, lai kļūdas paziņojums un lauks būtu blakus (US-08.04 / BUG-14, BUG-15).
- **0.5.0** — desmit prasības ar parametriem (US-16.01…US-16.07, US-16.14, US-16.15, US-16.18): meklēšana pēc nosaukuma; kārtošana pēc kritērija un virziena (izvēle saglabājas); ilguma formāts stundās un minūtēs; kataloga filtrs pēc vecuma reitinga; filtrs pēc cenu grupas ar robežām 8,00 un 10,00 €; rīta seansu atlaide −20 % (robeža 12:00); invalīdu vietas zālēs; atlaižu kods ar minimālo summu; fiksētas summas atlaižu kods (ne vairāk par kopsummu); daļēja biļešu atcelšana.
- **0.3.0** — maksājuma forma ar kartes laukiem un ievades pārbaudi (US-08.04); maksājums tiek apstrādāts uzreiz — stāvoklis, iznākums un maksājuma atsauce biļetē (US-08.01); parole glabājas sāls+jaucējvērtībā, vecie dati tiek pārrakstīti (US-13.01).
- **0.2.1** — redzama versija un kājene, mobilā navigācija, treilera logs, pirkuma soļu josla, biļetes druka, tukšie stāvokļi, viena faila lejupielāde.
- **0.2.0** — seansu datumi, filtrs «Šodien», biļešu veidi, 10 minūšu rezervācija, atcelšana ar atmaksu, operatora panelis ar audita žurnālu.

## Servera režīms (viena fails, bez instalācijas)

Windows: dubliklikšķis uz `server/kino-server.exe` — pārlūks atveras pats (`http://127.0.0.1:8765/`).
Ja Windows jautā atļauju (SmartScreen, neparakstīta programma) — *More info → Run anyway*.

- Stāvoklis: `server/data.json` (izveidojas pats, gitā neiet). Dzēšot to, vide atgriežas sākumā.
- Cits dators tajā pašā tīklā: `kino-server.exe --host 0.0.0.0` un atver `http://<šī datora IP>:8765/`.
- Ports aizņemts: `kino-server.exe --port 8766`.
- Avots: `server/kino-server.go` (Go, tikai standarta bibliotēka). Pārbūve: `go build -o kino-server.exe .` mapē `server/`.
- Nav autentifikācijas un nav domāts izvietošanai internetā.
