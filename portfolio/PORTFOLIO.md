# 🖼️ Galerija (portfolio) — `portfolio.html`

Lapa, kurā vienuviet redzami visi tavi saglabātie "Tad un Tagad" interaktīvie salīdzinājumi. Katrs ir kartīte ar savu slīdni, virsrakstu un datumiem. Var pievienot cik vēlies, un lapa dod divus veidus, kā tos ievietot.

## 1. Ātri pamēģināt savā ierīcē (bez publicēšanas)

1. Atver `portfolio.html` pārlūkā.
2. Nospied **Pievienot** vai **ievelc** lapā vienu vai vairākus lietotnē saglabātos `.html` failus.
3. Kartītes parādās uzreiz un **paliek pārlūkā** arī pēc lapas aizvēršanas (glabājas šīs ierīces pārlūka krātuvē).

Šādi pievienotās kartītes ir atzīmētas ar zīmi **Lokāli**, un tās redz tikai tu, tikai šajā ierīcē un pārlūkā. Noņemt var ar miskastes pogu kartītes apakšā. Fails pats netiek dzēsts.

## 2. Publiskā galerija (redz visi)

Lapu un failus ievieto tur, kur jau atrodas lietotne, piemēram, GitHub repozitorijā `tad-un-tagad`:

```
tad-un-tagad/
├── index.html            ← lietotne
├── portfolio.html        ← galerija
└── galerija/             ← šeit ieliec saglabātos HTML failus
    ├── tad-un-tagad-ratslaukums-riga-20261219-1628.html
    └── tad-un-tagad-brivibas-piemineklis-20261219-1630.html
```

Tad galerija ir pieejama adresē `https://didthislv.github.io/tad-un-tagad/portfolio.html`.

**Kā galerija atrod failus:**

- **Automātiski** (GitHub Pages): lapa pati nolasa mapi `galerija/` un parāda visus tajā ieliktos `.html` failus. Jauns fails parādās pēc tam, kad GitHub ir pabeidzis publicēšanu (parasti pēc 1–2 minūtēm). Šim vajag, lai repozitorijs būtu publisks. Automātiskā nolasīšana izmanto GitHub atvērto interfeisu, kuram ir pieprasījumu limits (apmēram 60 stundā vienai interneta adresei). Ja galerija ar to neiztiek vai failus redz tikai daļēji, izmanto `galerija.json`.
- **Ar sarakstu** (ja vēlies pats kontrolēt secību vai virsrakstus): mapē `galerija/` izveido failu `galerija.json`. Ja tas ir, tiek izmantots tas, nevis automātiskā meklēšana:

```json
[
  "tad-un-tagad-ratslaukums-riga-20261219-1628.html",
  {
    "file": "tad-un-tagad-brivibas-piemineklis-20261219-1630.html",
    "title": "Brīvības piemineklis, Rīga",
    "then": "1962",
    "now": "2026"
  }
]
```

Ar vienkāršu faila nosaukumu tiek izmantoti dati no paša faila. Ar objektu (`file`, `title`, `then`, `now`) vari pārrakstīt virsrakstu un datumus. Pēc `galerija.json` secības kartītes arī tiek sakārtotas.

> ⚠️ Faili tiek ielādēti, izmantojot `fetch`, tāpēc publiskā galerija strādā tikai tad, kad lapa ir atvērta no tīmekļa adreses (`https://…`). Ja `portfolio.html` atver kā failu datorā (`file://…`), mape `galerija/` netiek nolasīta. Tur izmanto 1. veidu ar pogu "Pievienot".

## Kā ievietot jaunu salīdzinājumu

1. Lietotnē uzņem salīdzinājumu, izvēlies **Saglabāt → Interaktīvs (HTML)** un pēc vēlēšanās ieraksti virsrakstu un datumus.
2. Fails saglabājas ar unikālu nosaukumu: `tad-un-tagad-<virsraksts>-<datums>-<laiks>.html`, piemēram, `tad-un-tagad-ratslaukums-riga-20261219-1628.html`. Tāpēc faili nepārrakstās, un pēc nosaukuma tie sakārtojas pēc laika.
3. Augšupielādē failu GitHub repozitorija mapē `galerija/`: GitHub lapā **Add file → Upload files**. To var izdarīt arī no telefona.
4. Pēc brīža tas parādās galerijā.

## Ko galerija protī

- Katrai kartītei savs slīdnis: velc ar pirkstu vai peli, vai izmanto slīdni zem attēla. Kad kartīte nonāk redzamībā, slīdnis viegli pakustas, lai būtu skaidrs, ka to var vilkt.
- Poga ar paplašināšanas ikonu atver **lielu skatu** (aizver ar ✕, klikšķi ārpusē vai Esc).
- Kartītē tiek rādīts virsraksts un datumi **Tad** un **Tagad**. Ja virsraksta nav, tiek rādīts datums no faila nosaukuma.
- Tāda paša izskata un valodu pārslēgi kā lietotnei: **LV / EN** un **gaišā / tumšā tēma** (izvēle tiek atcerēta).
- Ja fails nav lietotnes saglabāts interaktīvais HTML, galerija to nepievieno un parāda paziņojumu. Tas pats fails otrreiz netiek pievienots.
- Pievienojot failus, no tiem tiek nolasīti tikai abi attēli, virsraksts un datumi. Nekādi faila skripti netiek izpildīti.

## Ko mainīt pašam

Viss atrodas `portfolio.html` sākumā (meklē ar Ctrl+F):

| Meklē | Ko maina |
|---|---|
| `const CONFIG={` | **Mape** (`folder`), **saraksta fails** (`manifest`), automātiskā nolasīšana (`githubAuto`), slīdņa pakustināšana (`nudge`, `nudgeAmp`) |
| `[data-theme="dark"]` / `[data-theme="light"]` | Visas krāsas (tumšā un gaišā tēma): fons, akcenti `--a1..a3`, "Tad" un "Tagad" tabletes |
| `:root{--maxw:1240px;--card-min:340px;--gap:24px}` | Lapas maksimālais platums, kartītes minimālais platums (mazāks = vairāk kolonnu) un atstarpe starp kartītēm |
| `.card{` | Kartītes izskats (noapaļojums, polsterējums) |
| `.cmp{` | Attēla stūri un slīdņa uzvedība |
| `const I18N=` | Visi lapas teksti latviski un angliski |
| `<footer>` | Lapas kājene un saite uz didthis.lv |

## Kas vēl ir mainījies lietotnē

Interaktīvā HTML faila **nosaukums** tagad vairs nav vienmēr `tad-un-tagad-interaktivs.html`, bet sastāv no virsraksta un laika zīmoga. Citas lietotnes funkcijas nav mainītas.
