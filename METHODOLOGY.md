# Metodologie

`archdex` este un registru construit **manual**, din două surse:

1. [categoria Arhitectură a revistei igloo.ro](https://igloo.ro/category/arhitectura/) (171 de pagini, ~9 articole/pagină, ordonate cronologic invers) — sursa inițială, articol cu articol.
2. [Bienala Națională de Arhitectură](https://www.uar-bna.ro/) (uar-bna.ro) — casetele tehnice ale proiectelor înscrise la BNA, ediție cu ediție, secțiune cu secțiune.

Ambele surse sunt completate cu verificarea directă a dreptului de semnătură în [Tabloul Teritorial București al OAR](https://www.oar-bucuresti.ro/tabloul/).

Toate datele sunt în `index.html`, în array-ul JavaScript `DATA`. Firmele **colaboratoare** (structură, instalații, electrice, execuție, peisagistică — NU birouri de arhitectură) întâlnite în casetele BNA sunt într-un fișier separat, [`COLLABORATOR-FIRMS.md`](COLLABORATOR-FIRMS.md).

## Stadiu curent

**Sursa igloo.ro:**
- **Pagini parcurse:** 1–100 din 171 (la nivel de titlu, integral).
- **~290 de articole** deschise integral pentru extragerea creditelor de arhitectură.
- Rundă nouă începe cu **pagina 101**.
- **Notă:** sub ~pagina 90 (arhivă igloo 2014–2016), majoritatea articolelor NU publică creditele de arhitectură (doar text + fotograf), deci randamentul de studiouri noi scade brusc. Multe proiecte notabile rămân neatribuibile (ex. Casa Alexandrina, Rasova, Château Jidvei, Conacul Manasia).

**Sursa uar-bna.ro:**
- **Ediția 2025**, secțiunea **1 — Locuințe individuale**: primele **45 din 55** de proiecte parcurse.
- Edițiile 2023, 2021, 2018, 2016, 2014, 2012 și restul secțiunilor din 2025 (Locuințe colective, Birouri, Restaurare, Interior, Spațiu public etc.) — **neparcurse încă**.
- Secțiuni excluse deliberat din extracția de studiouri (nu documentează birouri cu proiecte construite): Diplome, Arhitectura studenților, Publicații de arhitectură, Fotografia de arhitectură, Filmul de arhitectură.
- Rundă nouă începe cu proiectul **46 din secțiunea 1, ediția 2025** (`uar-bna.ro/2025/proiecte/`).

**Total:** **140 studiouri** în registru: 133 românești + 7 internaționale.
Verificare OAR București făcută pe literele: A, B, C, D, F, G, K, L, M, N, P, R, S, Ș, T, U, V, W, Z.

## Pași, pentru fiecare pagină de categorie (igloo.ro)

1. Se citesc titlurile celor ~9 articole. Se marchează drept „probabil românesc" cele cu oraș/județ românesc în titlu **sau** fără nicio țară menționată explicit; drept „internațional, skip" cele cu țară/oraș străin clar în titlu.
2. Se deschid **doar** candidatele românești. Se caută caseta tehnică de la finalul articolului (începe de obicei cu `PROIECT:` sau `ARHITECTURĂ:`) — de acolo: numele studioului, arhitecții nominal, amplasamentul, tipul de proiect, colaboratorii, anul finalizării, premiile.
3. Articolele care sunt doar interviu/eveniment fără proiect construit cu adresă clară **nu** se adaugă ca studio nou — se trec în secțiunea Excluderi de mai jos.
4. Pentru fiecare arhitect nou se încearcă o verificare în Tabloul OAR București (`.../tabloul/arhitecti/{litera}/`). Dacă nu apare acolo: `verified: null` + notă „posibil altă filială județeană". Dacă apare dar cu drept de semnătură suspendat: `verified: false` + notă.
5. Studio nou → obiect nou în `DATA`, cu structura exactă a obiectelor existente.
6. Studio deja existent cu un proiect nou → proiectul se adaugă în `notable[]` al intrării existente. Nu se dublează intrarea.
7. Se actualizează `renderStats()` și numărul de pagini din acest fișier.

## Pași, pentru fiecare secțiune BNA (uar-bna.ro)

1. Se listează toate proiectele secțiunii (`uar-bna.ro/{an}/proiecte/{s}/`), apoi se deschide fiecare proiect (`uar-bna.ro/{an}/proiecte/{id}/`).
2. Din caseta tehnică: numele firmei de arhitectură (dacă există) + arhitecții nominal + locația + **toți colaboratorii pe rol** (structură, MEP/instalații, electrice, execuție, peisagistică).
3. **Dedup înainte de a adăuga**: se verifică dacă arhitecții/firma se potrivesc cu o intrare deja existentă în `DATA` (nume de arhitect care se repetă, locație + tip de proiect similar). Dacă da → proiectul se adaugă în `notable[]` al intrării existente, cu mențiunea „Bienala Națională de Arhitectură {an} (secțiunea {nume})"; arhitecții noi din echipă se adaugă la `architects[]`. Dacă firma pare aceeași dar nu e explicit numită la fel (ex. echipă de nume identice pe proiecte „neatribuite" ca Casa Dos Galgos / CUMULUS) → se adaugă cu notă explicită de incertitudine, nu se creează intrare dublă fără avertisment.
4. Dacă nu există nicio potrivire → studio nou (sau, dacă nu e dat nume de firmă, intrare pe numele arhitectului principal).
5. Verificare OAR ca mai sus. Pentru proiecte din afara Bucureștiului/Ilfovului, verificarea pe tabloul București se omite (notă „probabil altă filială județeană").
6. **Colaboratorii** (structură/instalații/electrice/execuție/peisagistică) — niciodată în `DATA`; se adaugă în `COLLABORATOR-FIRMS.md`, grupați pe rol, cu link către proiectul sursă.

## Reguli de calitate

- Nu se inventează date. Fără CUI, an de înființare sau recenzii → se scrie explicit „Neverificat" / „necunoscută — de verificat".
- Din pagina 21 înainte, articolele clar internaționale (țară/oraș străin în titlu) au fost sărite fără a fi deschise, pentru optimizare. Pagini integral (sau aproape integral) internaționale până acum: 44, 46, 47, 50, 56, 58, 63, 73 (parțial), 74, 79 (parțial), 85 (parțial). Începând cu ~pagina 60 (arhivă 2019–2020, era pandemică), densitatea de studiouri românești noi scade — mai multe eseuri speculative, roundup-uri „igloo likes", serii de portret „A≤40" și interviuri de fotografi.
- Date de firmă căutate pe termene.ro / listafirme.eu — CUI confirmat doar unde denumirea a permis identificare certă.

## Limitări

- Studiourile din afara Bucureștiului pot fi înregistrate la alte filiale teritoriale OAR, neverificate încă aici.
- Recenziile publice (Google/Facebook) sunt rare pentru birouri mici B2B — absența lor nu e neapărat un semnal negativ.
- Site static, un singur fișier — pentru date noi se rulează o rundă nouă de extragere.
- `website` completat pentru 86 din 121 de fișe (verificat prin căutare web, 08.2026). Cele 35 rămase cu „—" sunt birouri individuale, practici mici/mai vechi sau denumiri prea generice pentru a confirma un site din listările de directoare — lăsate explicit goale, nu omise.
- Câteva intrări sunt fundații sau persoane fizice, nu birouri comerciale clasice (Pro Patrimonio, WeWilder, Jan Hülsemann, ABRAL) — marcate ca atare în notă.

## Excluderi (articole parcurse, dar neadăugate)

Interviuri / profiluri / eseuri fără proiect construit cu adresă:

- Atelier TERRApia (practică de cercetare/educație)
- Interviuri: Ilinca Păun Constantinescu, Adrian Phiffer, Oana Stănescu, Ștefan Davidovici, Anda Ștefan, Raluca Șoaita, Iulia Stanciu, Bogdan Anghel, VATRAA, iungo studio, Marcos Cruz, Nathalie de Vries (MVRDV)
- Serii de portret „A≤40" (fără proiect documentat cu adresă): Silviu Mihăilescu, Studio 1408, LAMA Arhitectura, Bogdan Ciocodeică Studio
- Interviuri de fotografi de arhitectură: Mihai Caranica, Radu Matei, Alexandra Bendea, Arthur Țințu, Cristi Radu; studiouri de vizualizare: bucharest.studio, Panoptikon, viewcatchers
- Interviu „Arhitectura în vremea COVID-19: Ioka Design și Studio3plus"
- Eseuri istorice (fără intervenție contemporană cu echipă nominalizată): Ioana Grigorescu, Henrieta Delavrancea-Gibory
- Reactivarea culturală a Așezămintelor Ion I. C. Brătianu (ARCEN) — fără birou de proiectare nominalizat
- Pavilionul BIT.BIO.BOT (Bienala de la Veneția 2021)
- Guesthouse-uri săsești restaurate de arhitecți străini individuali, fără birou (Casa Noah / Paul Hemmerth, Casa Albă Viscri / Werner Desimpelaere)
- Școala de la Piscu (inițiativă artistică Adriana și Virgil Scripcariu; credit de arhitectură subțire — arh. Cristian Bălan)
- Concepte / pavilioane temporare fără birou nominalizat (Seed House / Metropolis, Nuba – Mamaia, birouri-container Therme)
- Dosare / eseuri tematice igloo (ex. „Dosar #210 — Pe Topolog, în sus")

## Cum se extinde

- igloo.ro: rundă nouă începând cu **pagina 101 din 171**.
- uar-bna.ro: rundă nouă începând cu **proiectul 46 din secțiunea 1, ediția 2025** (`uar-bna.ro/2025/proiecte/`), apoi restul secțiunilor ediției 2025, apoi edițiile 2023 → 2012.
- Fiecare studio nou = obiect în `DATA` din `index.html`. Fiecare firmă colaboratoare nouă = rând în `COLLABORATOR-FIRMS.md`.
- Verificarea OAR se face pe tablourile teritoriale publice (București sau alte filiale județene).

## Surse

Compilat din igloo.ro (articolele sunt citate în fiecare fișă) · uar-bna.ro (casetele tehnice ale proiectelor BNA) · oar-bucuresti.ro/tabloul · termene.ro / listafirme.eu · anuala.ro · site-urile proprii ale studiourilor.

**Document de cercetare personală — nu constituie recomandare profesională sau juridică.**
