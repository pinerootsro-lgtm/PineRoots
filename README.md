# Sosire la PineRoots

Pagina pe care o primesc oaspeții înainte de sosire: drumul, cutia cu cifru, poarta, cheia casei, Wi-Fi, regulile casei și recomandări din zonă.

**Link pentru oaspeți:** https://pinerootsro-lgtm.github.io/PineRoots/

Codul cutiei nu e scris nicăieri în fișiere, pentru că tot ce e aici e public. Îl trimiți oaspeților în mesaj, iar pagina le spune să-l caute acolo.

**Link direct la secțiunea despre căldură:** https://pinerootsro-lgtm.github.io/PineRoots/#caldura (în rusă: `?lang=ru#caldura`)

**Link în rusă:** https://pinerootsro-lgtm.github.io/PineRoots/?lang=ru

**Link în engleză:** https://pinerootsro-lgtm.github.io/PineRoots/?lang=en

Pagina are comutator RO / RU / EN în antet. Dacă telefonul oaspetelui e setat în rusă, se deschide singură în rusă; dacă e setat în altă limbă străină (germană, maghiară etc.), se deschide în engleză. Telefoanele setate în engleză rămân pe română, pentru că mulți români își țin telefonul în engleză, așa că oaspeților vorbitori de engleză trimite-le linkul cu `?lang=en`.

## Cum schimbi conținutul

Tot textul stă în folderul `continut/`. Nu e nevoie să atingi `index.html`.

| Ce vrei să schimbi | Fișierul |
|---|---|
| Regulile casei (un rând = o regulă) | `continut/reguli.txt` |
| Wi-Fi, ore, telefon, adresă, linkuri | `continut/date.txt` |
| Textele pașilor de sosire | `continut/sosire.txt` |
| Drumul până la poartă | `continut/drum.txt` |
| Ce puteți face în zonă | `continut/zona.txt` |
| Restaurante | `continut/restaurante.txt` |
| Căldura: centrala, apa caldă, termostatele, peleții | `continut/caldura.txt` |

Pași, pe telefon sau pe calculator:
1. Deschide fișierul pe github.com/pinerootsro-lgtm/PineRoots.
2. Apasă creionul (Edit), modifică textul, apoi apasă „Commit changes”.
3. Pagina se actualizează în 1–2 minute.

Reguli simple:
- Rândurile care încep cu `#` sunt notițe pentru tine și nu apar pe pagină.
- În `date.txt` și `sosire.txt` schimbi doar ce e după primele `:`.
- În listele cu `|`, ordinea e: Nume | Unde | Descriere.

## Bine de știut

- Pagina merge și fără semnal, dacă oaspetele a deschis-o măcar o dată înainte, de exemplu acasă.
- Pagina are `noindex`, deci nu apare în Google.
- Dacă vrei o adresă proprie (de ex. `sosire.pineroots.ro`), se setează din Settings → Pages → Custom domain. Atunci schimbă și cele două adrese `og:url` și `og:image` din `index.html`, care dau imaginea din previzualizarea WhatsApp.

## Varianta în rusă

Textele în rusă stau în `continut/ru/`, cu aceleași nume de fișiere. Când schimbi ceva în română, schimbă și fișierul corespunzător din `continut/ru/`.
- Orele, Wi-Fi-ul, adresa și linkurile se iau doar din `continut/date.txt`, deci le schimbi o singură dată.
- Dacă un text lipsește în rusă, pagina îl arată în română, ca să nu rămână gol.

## Varianta în engleză

Textele în engleză stau în `continut/en/`, cu aceleași nume de fișiere. Funcționează la fel ca rusa: când schimbi ceva în română, schimbă și fișierul din `continut/en/`.
