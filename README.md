<h1 align="center">📚 isnady-data</h1>

<p align="center"><strong>The data of <a href="https://github.com/bayramkotan/isnady">isnady</a>: every hadith collection and rijal work it reads, Sunni and Shia, in one place and one format</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/hadith%20collections-165-1D4777?style=for-the-badge" alt="collections">
  <img src="https://img.shields.io/badge/hadith-395%2C054-A47E24?style=for-the-badge" alt="hadith">
  <img src="https://img.shields.io/badge/rijal%20works-5-5B6878?style=for-the-badge" alt="rijal">
  <img src="https://img.shields.io/badge/languages-9-14304F?style=for-the-badge" alt="languages">
</p>

isnady ships without hadith data. It reads it from a **data repository**, and this one is its default: everything isnady can read — **145 Sunni and 20 Shia hadith collections (395,054 hadith)** and **5 works on the narrators** — converted once into isnady's own format, each book in a folder named by its full title and its compiler. Nothing here has to be prepared by hand: isnady lists these books in **Settings → Data sources** and imports any of them with one click, or all of them at once.

<p align="center"><img src="https://raw.githubusercontent.com/bayramkotan/isnady/main/assets/screenshots/data-sources.png" alt="isnady — Settings → Data sources: this repository and its books, Sunni and Shia apart" width="760"></p>

---

## 🚀 Use it

**In isnady (the default).** Open **File → Data Sources** (or **Settings → Data sources**): this repository is already chosen. Tick the books and the languages you want and press **Import**, or **Import all**. Every hadith keeps its number, chapter, references and grades; the search index, the chains of transmission and the narrators are built as part of the import.

**From the command line** — the same engine:

```bash
iy catalog list                                           # every book of this repository
iy catalog import sahih_al_bukhari --language ara --language tur
iy catalog import al_kafi_al_kulayni                      # with al-Majlisi's and al-Behbudi's grades
iy catalog import taqrib_al_tahdhib_ibn_hajar_al_asqalani # identifies the narrators of the Sunni chains
iy catalog import rijal_al_najashi_ahmad_ibn_ali_al_najashi  # … and of the Shia chains
iy catalog import --all                                   # everything
```

**Without the network.** Clone this repository once (a USB stick or a shared folder works too) and read every book from it:

```bash
git clone https://github.com/bayramkotan/isnady-data ~/isnady-data
iy repo add ~/isnady-data      # in the window: Data sources → A folder on this computer…
iy catalog import --all
```

**A whole ready database.** The [Releases](https://github.com/bayramkotan/isnady-data/releases) carry `isnady-db-<date>.zip`: a complete isnady database built from this repository, its chains read and its narrators identified (`database.json` beside it gives its date, size, sha256 and contents). Take it with **Data folder → Use a ready database…** or:

```bash
iy database use ~/Downloads/isnady-db-<date>.zip
```

isnady checks the file (the zip must hold `isnady.db`, the schema must be one it reads, the sha256 must match `database.json`), puts it in place at the next start and keeps your previous database beside it (`isnady.<date-time>.bak.db`). Nothing is deleted.

---

## 🗂️ What is inside

```
isnady-data/
├── catalog.json                     the list isnady reads (schema isnady-catalog/1)
├── quran/                           the Qur'an, shared by both roads
│   ├── suras.json                   the 114 suras
│   ├── ara/ara-quransimple.json     the Arabic (Tanzil, verbatim)
│   └── tur/  eng/  urd/ …           the translations, one folder per language
├── hadith/                          the hadith collections
│   ├── sunni/
│   │   ├── sahih_al_bukhari/
│   │   │   ├── book.json            numbers, chapters, references, grades (schema isnady-book/1)
│   │   │   ├── ara.json             the Arabic text, chapter titles
│   │   │   └── eng.json  tur.json … one file per translation
│   │   └── musnad_ahmad_ibn_hanbal/ …
│   └── shia/
│       ├── al_kafi_al_kulayni/  man_la_yahduruhu_al_faqih_al_shaykh_al_saduq/  tahdhib_al_ahkam_al_shaykh_al_tusi/  al_istibsar_al_shaykh_al_tusi/  akhbar_al_rijal_al_kashshi/ …
│       └── tahdhib_al_ahkam_al_shaykh_al_tusi/mashyakha.json   al-Tusi's roads (his Mashyakha), and al_istibsar_…/mashyakha.json
├── sahifa/                          the written sources (schema isnady-sahifa/1)
│   ├── sunni/sahifat_hammam_ibn_munabbih.json …
│   └── shia/kitab_ali_fi_al_kutub_al_shiiyya.json …
├── sira/
│   └── sunni/al_sira_al_nabawiyya_ibn_hisham.md
├── tabaqat/
│   └── sunni/siyar_alam_al_nubala_al_dhahabi.md  tadhkirat_al_huffaz_al_dhahabi.md  al_isaba_fi_tamyiz_al_sahaba_ibn_hajar.md  usd_al_ghaba_ibn_al_athir.md
├── rijal/
│   ├── sunni/taqrib_al_tahdhib_ibn_hajar_al_asqalani.md
│   └── shia/rijal_al_najashi_ahmad_ibn_ali_al_najashi.md  al_fihrist_muhammad_ibn_al_hasan_al_tusi.md  rijal_al_tusi_muhammad_ibn_al_hasan_al_tusi.md
├── derived/                         computations already made (statistics, models …), as JSON
└── database.json                    the ready database of the latest Release
```

**Names.** Every folder and every id is the book's full title with its compiler's name — `musnad_ahmad_ibn_hanbal`, `al_kafi_al_kulayni`, `taqrib_al_tahdhib_ibn_hajar_al_asqalani` — never a bare name. The same ids are what isnady imports by, and what its exports and saved computations are named after.

**Sunni and Shia apart.** Every book says its tradition. isnady keeps the two side by side and never mixes their measures: the chains of a Sunni book are read the Sunni way and their narrators identified in Ibn Hajar's *Taqrib*; the chains of a Shia book are read the Shia way (al-Kulayni's teacher named without a term, his groups, the chain ending at one of the Fourteen Ma'sumun) and their narrators identified only in the Shia rijal works, judged in the Imami critics' own terms.

---

## 📗 Sunni hadith collections

Folder: `hadith/sunni/`. The six books, the Muwatta and the Forties in Arabic and up to eight translations, with the grades of al-Albani, Shu'ayb al-Arna'ut, Zubair 'Ali Za'i and others where they graded them; Musnad Ahmad and Sunan al-Darimi in fully voweled Arabic; five more books in Arabic and English, by chapter; al-Hakim's al-Mustadrak in Arabic, with his own word on each hadith as its grade; and the books after them in Arabic, from hadith-kg (Ibn Hibban, al-Nasa'i's Kubra, al-Daraqutni, the musnads, al-Tabarani's Awsat and Saghir, the mu'jams, ajza' and amali), each hadith with its page in the printed edition.

| Book | | Compiler | Hadith | Languages | Import id |
|---|---|---|--:|---|---|
| **Sahih al-Bukhari** | صحيح البخاري | al-Bukhari (d. 256) | 7,590 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian, Tamil | `sahih_al_bukhari` |
| **Sahih Muslim** | صحيح مسلم | Muslim (d. 261) | 7,564 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian, Tamil | `sahih_muslim` |
| **Sunan Abi Dawud** | سنن أبي داود | Abu Dawud (d. 275) | 5,274 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian | `sunan_abi_dawud` |
| **Jami' al-Tirmidhi** | جامع الترمذي | al-Tirmidhi (d. 279) | 3,998 | Arabic, English, Turkish, Urdu, Indonesian, Bengali | `jami_al_tirmidhi` |
| **Sunan al-Nasa'i** | سنن النسائي | al-Nasa'i (d. 303) | 5,765 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `sunan_al_nasai` |
| **Sunan Ibn Majah** | سنن ابن ماجه | Ibn Maja (d. 273) | 4,343 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `sunan_ibn_majah` |
| **Muwatta Malik** | موطأ مالك | Malik (d. 179) | 1,927 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `muwatta_malik_ibn_anas` |
| **Forty Hadith of al-Nawawi** | الأربعون النووية | al-Nawawi (d. 676) | 42 | Arabic, English, Turkish, Bengali, French | `al_arbain_al_nawawiyya` |
| **Forty Hadith Qudsi** | الأربعون القدسية | — | 40 | Arabic, English, French | `al_arbain_al_qudsiyya` |
| **Forty Hadith of Shah Waliullah Dehlawi** | أربعون الدهلوي | Shah Waliullah (d. 1176) | 40 | Arabic, English, French | `al_arbain_shah_waliullah_al_dehlawi` |
| **Musnad Ahmad ibn Hanbal** | مسند أحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | 26,363 | Arabic | `musnad_ahmad_ibn_hanbal` |
| **Sunan al-Darimi** | سنن الدارمي | al-Darimi (d. 255) | 3,367 | Arabic | `sunan_al_darimi` |
| **Riyad al-Salihin** | رياض الصالحين | al-Nawawi (d. 676) | 1,896 | Arabic, English | `riyad_al_salihin_al_nawawi` |
| **al-Shama'il al-Muhammadiyya** | الشمائل المحمدية | al-Tirmidhi (d. 279) | 402 | Arabic, English | `al_shamail_al_muhammadiyya_al_tirmidhi` |
| **Bulugh al-Maram** | بلوغ المرام | Ibn Hajar (d. 852) | 1,767 | Arabic, English | `bulugh_al_maram_ibn_hajar_al_asqalani` |
| **al-Adab al-Mufrad** | الأدب المفرد | al-Bukhari (d. 256) | 1,326 | Arabic, English | `al_adab_al_mufrad_al_bukhari` |
| **Mishkat al-Masabih** | مشكاة المصابيح | al-Khatib al-Tabrizi (d. 741) | 4,428 | Arabic, English | `mishkat_al_masabih_al_khatib_al_tabrizi` |
| **al-Mustadrak 'ala al-Sahihayn** | المستدرك على الصحيحين | al-Hakim al-Naysaburi (d. 405) | 8,855 | Arabic | `al_mustadrak_ala_al_sahihayn_al_hakim` |
| **al-Sunan al-Kubra — al-Bayhaqi** | السنن الكبرى | al-Bayhaqi (d. 458) | 22,008 | Arabic | `al_sunan_al_kubra_al_bayhaqi` |
| **al-Musannaf — Ibn Abi Shayba** | المصنف | Abu Bakr Ibn Abi Shayba (d. 235) | 37,862 | Arabic | `al_musannaf_ibn_abi_shayba` |
| **al-Musannaf — 'Abd al-Razzaq** | المصنف | 'Abd al-Razzaq al-San'ani (d. 211) | 21,056 | Arabic | `al_musannaf_abd_al_razzaq` |
| **Sahih Ibn Khuzayma** | صحيح ابن خزيمة | Ibn Khuzayma (d. 311) | 3,069 | Arabic | `sahih_ibn_khuzayma` |
| **al-Mu'jam al-Kabir — al-Tabarani** | المعجم الكبير | al-Tabarani (d. 360) | 22,051 | Arabic | `al_mujam_al_kabir_al_tabarani` |
| **Sahih Ibn Hibban** | صحيح ابن حبان | Ibn Hibban (d. 354) | 7,651 | Arabic | `sahih_ibn_hibban` |
| **Mustakhraj Abi 'Awana** | مستخرج أبي عوانة | Abu 'Awana al-Isfarayini (d. 316) | 6,926 | Arabic | `mustakhraj_abi_awana` |
| **al-Musnad al-Mustakhraj 'ala Sahih Muslim — Abu Nu'aym** | المسند المستخرج على صحيح مسلم لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | 3,242 | Arabic | `al_musnad_al_mustakhraj_ala_sahih_muslim_abu_nuaym` |
| **al-Ahadith al-Mukhtara — al-Diya' al-Maqdisi** | الأحاديث المختارة | al-Diya' al-Maqdisi (d. 643) | 4,511 | Arabic | `al_ahadith_al_mukhtara_al_diya_al_maqdisi` |
| **Mukhtasar al-Ahkam (Mustakhraj 'ala Jami' al-Tirmidhi) — al-Tusi** | مختصر الأحكام المستخرج على جامع الترمذي | Abu 'Ali al-Tusi (d. 312) | 1,560 | Arabic | `mukhtasar_al_ahkam_mustakhraj_ala_jami_al_tirmidhi_al_tusi` |
| **al-Sunan al-Kubra — al-Nasa'i** | السنن الكبرى للنسائي | al-Nasa'i (d. 303) | 11,385 | Arabic | `al_sunan_al_kubra_al_nasai` |
| **Sunan Sa'id ibn Mansur** | سنن سعيد بن منصور | Sa'id ibn Mansur (d. 220) | 2,817 | Arabic | `sunan_said_ibn_mansur` |
| **al-Muntaqa — Ibn al-Jarud** | المنتقى من السنن المسندة | Ibn al-Jarud al-Naysaburi (d. 307) | 1,100 | Arabic | `al_muntaqa_ibn_al_jarud` |
| **Sunan al-Daraqutni** | سنن الدارقطني | al-Daraqutni (d. 385) | 4,263 | Arabic | `sunan_al_daraqutni` |
| **al-Sunan al-Saghir — al-Bayhaqi** | السنن الصغير للبيهقي | al-Bayhaqi (d. 458) | 1,996 | Arabic | `al_sunan_al_saghir_al_bayhaqi` |
| **al-Madkhal ila al-Sunan al-Kubra — al-Bayhaqi** | المدخل إلى السنن الكبرى للبيهقي | al-Bayhaqi (d. 458) | 699 | Arabic | `al_madkhal_ila_al_sunan_al_kubra_al_bayhaqi` |
| **Ma'rifat al-Sunan wa-l-Athar — al-Bayhaqi** | معرفة السنن والآثار للبيهقي | al-Bayhaqi (d. 458) | 5,307 | Arabic | `marifat_al_sunan_wa_l_athar_al_bayhaqi` |
| **al-Muwatta' — riwayat Muhammad ibn al-Hasan al-Shaybani** | موطأ مالك برواية محمد بن الحسن الشيباني | Malik ibn Anas (d. 179) | 884 | Arabic | `al_muwatta_riwayat_muhammad_ibn_al_hasan_al_shaybani` |
| **al-Muwatta' — riwayat Abi Mus'ab al-Zuhri** | موطأ مالك برواية أبي مصعب الزهري | Malik ibn Anas (d. 179) | 1,421 | Arabic | `al_muwatta_riwayat_abi_musab_al_zuhri` |
| **al-Muwatta' — 'Abd Allah ibn Wahb** | موطأ عبد الله بن وهب | 'Abd Allah ibn Wahb (d. 197) | 463 | Arabic | `al_muwatta_abd_allah_ibn_wahb` |
| **al-Sunan al-Ma'thura — al-Shafi'i (riwayat al-Muzani)** | السنن المأثورة رواية المزني | al-Shafi'i (d. 204) | 623 | Arabic | `al_sunan_al_mathura_al_shafii_riwayat_al_muzani` |
| **Musnad Abi Dawud al-Tayalisi** | مسند أبي داود الطيالسي | Abu Dawud al-Tayalisi (d. 204) | 2,881 | Arabic | `musnad_abi_dawud_al_tayalisi` |
| **Musnad Ishaq ibn Rahawayh** | مسند إسحاق بن راهويه | Ishaq ibn Rahawayh (d. 238) | 2,175 | Arabic | `musnad_ishaq_ibn_rahawayh` |
| **Musnad al-Humaydi** | مسند الحميدي | 'Abd Allah ibn al-Zubayr al-Humaydi (d. 219) | 1,242 | Arabic | `musnad_al_humaydi` |
| **Musnad Ibn al-Ja'd** | مسند ابن الجعد | 'Ali ibn al-Ja'd al-Jawhari (d. 230) | 3,056 | Arabic | `musnad_ibn_al_jad` |
| **Musnad al-Shafi'i** | مسند الشافعي | al-Shafi'i (d. 204) | 1,666 | Arabic | `musnad_al_shafii` |
| **Musnad Ibn Abi Shayba** | مسند ابن أبي شيبة | Ibn Abi Shayba (d. 235) | 1,001 | Arabic | `musnad_ibn_abi_shayba` |
| **al-Bahr al-Zakhkhar (Musnad al-Bazzar)** | البحر الزخار بمسند البزار | Abu Bakr al-Bazzar (d. 292) | 3,476 | Arabic | `al_bahr_al_zakhkhar_musnad_al_bazzar` |
| **al-Bahr al-Zakhkhar (Musnad al-Bazzar), volumes 10-13** | البحر الزخار بمسند البزار 10-13 | Abu Bakr al-Bazzar (d. 292) | 2,857 | Arabic | `al_bahr_al_zakhkhar_musnad_al_bazzar_volumes_10_13` |
| **Musnad Abi Ya'la al-Mawsili** | مسند أبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | 7,502 | Arabic | `musnad_abi_yala_al_mawsili` |
| **Musnad al-Ruyani** | مسند الروياني | Muhammad ibn Harun al-Ruyani (d. 307) | 1,550 | Arabic | `musnad_al_ruyani` |
| **al-Musnad — al-Haytham ibn Kulayb al-Shashi** | المسند للشاشي | al-Haytham ibn Kulayb al-Shashi (d. 335) | 1,464 | Arabic | `al_musnad_al_haytham_ibn_kulayb_al_shashi` |
| **al-Matalib al-'Aliya — Ibn Hajar** | المطالب العالية بزوائد المسانيد الثمانية لابن حجر | Ibn Hajar al-'Asqalani (d. 852) | 4,782 | Arabic | `al_matalib_al_aliya_ibn_hajar` |
| **Ithaf al-Khiyara al-Mahara — al-Busiri** | إتحاف الخيرة المهرة بزوائد المسانيد العشرة | al-Busiri (d. 840) | 6,209 | Arabic | `ithaf_al_khiyara_al_mahara_al_busiri` |
| **Bughyat al-Bahith 'an Zawa'id Musnad al-Harith — al-Haythami** | بغية الباحث عن زوائد مسند الحارث | Nur al-Din al-Haythami (d. 807) | 1,138 | Arabic | `bughyat_al_bahith_an_zawaid_musnad_al_harith_al_haythami` |
| **Musnad al-Sarraj** | مسند السراج | Muhammad ibn Ishaq al-Sarraj (d. 313) | 1,493 | Arabic | `musnad_al_sarraj` |
| **Musnad 'A'isha — Ibn Abi Dawud** | مسند عائشة لابن أبي داود | Ibn Abi Dawud al-Sijistani (d. 316) | 103 | Arabic | `musnad_aisha_ibn_abi_dawud` |
| **Musnad al-Shamiyyin — al-Tabarani** | مسند الشاميين للطبراني | al-Tabarani (d. 360) | 3,574 | Arabic | `musnad_al_shamiyyin_al_tabarani` |
| **Musnad al-Muwatta' — al-Jawhari** | مسند الموطأ للجوهري | al-Hasan ibn 'Ali al-Jawhari (d. 381) | 697 | Arabic | `musnad_al_muwatta_al_jawhari` |
| **Musnad Abi Hanifa (riwayat al-Haskafi)** | مسند أبي حنيفة رواية الحصكفي | Abu Hanifa (d. 150) | 512 | Arabic | `musnad_abi_hanifa_riwayat_al_haskafi` |
| **Musnad al-Shihab — al-Quda'i** | مسند الشهاب | al-Shihab al-Quda'i (d. 454) | 1,381 | Arabic | `musnad_al_shihab_al_qudai` |
| **Musnad 'Abd Allah ibn al-Mubarak** | مسند عبد الله بن المبارك | 'Abd Allah ibn al-Mubarak (d. 180) | 273 | Arabic | `musnad_abd_allah_ibn_al_mubarak` |
| **Musnad Abi Hanifa (riwayat Abi Nu'aym)** | مسند أبي حنيفة رواية أبي نعيم | Abu Hanifa (d. 150) | 368 | Arabic | `musnad_abi_hanifa_riwayat_abi_nuaym` |
| **Musnad Sa'd ibn Abi Waqqas — al-Dawraqi** | مسند سعد بن أبي وقاص للدورقي | Ahmad ibn Ibrahim al-Dawraqi (d. 246) | 120 | Arabic | `musnad_sad_ibn_abi_waqqas_al_dawraqi` |
| **Musnad 'Abd ibn Humayd** | مسند عبد بن حميد | 'Abd ibn Humayd (d. 249) | 1,603 | Arabic | `musnad_abd_ibn_humayd` |
| **Musnad 'Abd Allah ibn 'Umar — Abu Umayya al-Tarsusi** | مسند عبد الله بن عمر للطرسوسي | Abu Umayya al-Tarsusi (d. 273) | 97 | Arabic | `musnad_abd_allah_ibn_umar_abu_umayya_al_tarsusi` |
| **Musnad Abi Bakr al-Siddiq — al-Marwazi** | مسند أبي بكر الصديق للمروزي | Ahmad ibn 'Ali al-Marwazi (d. 292) | 136 | Arabic | `musnad_abi_bakr_al_siddiq_al_marwazi` |
| **Musnad al-Shafi'i (tartib Sanjar)** | مسند الإمام الشافعي ( ترتيب سنجر) | al-Amir Sanjar (d. 745) | 1,108 | Arabic | `musnad_al_shafii_tartib_sanjar` |
| **al-Maqsad al-'Ali fi Zawa'id Abi Ya'la — al-Haythami** | المقصد العلي في زوائد أبي يعلى الموصلي جزء | Nur al-Din al-Haythami (d. 807) | 1,801 | Arabic | `al_maqsad_al_ali_fi_zawaid_abi_yala_al_haythami` |
| **Kashf al-Astar 'an Zawa'id al-Bazzar — al-Haythami** | كشف الأستار | Nur al-Din al-Haythami (d. 807) | 3,454 | Arabic | `kashf_al_astar_an_zawaid_al_bazzar_al_haythami` |
| **Musnad 'Uqba ibn 'Amir — Ibn Qutlubugha** | مسند عقبة بن عامر | Qasim ibn Qutlubugha (d. 879) | 256 | Arabic | `musnad_uqba_ibn_amir_ibn_qutlubugha` |
| **al-Jami' — Ma'mar ibn Rashid** | الجامع لمعمر بن راشد | Ma'mar ibn Rashid (d. 154) | 1,645 | Arabic | `al_jami_mamar_ibn_rashid` |
| **al-Jami' fi al-Hadith — Ibn Wahb** | الجامع في الحديث لابن وهب | 'Abd Allah ibn Wahb (d. 197) | 693 | Arabic | `al_jami_fi_al_hadith_ibn_wahb` |
| **al-Mu'jam al-Saghir — al-Tabarani** | المعجم الصغير للطبراني | al-Tabarani (d. 360) | 1,195 | Arabic | `al_mujam_al_saghir_al_tabarani` |
| **al-Mu'jam al-Awsat — al-Tabarani** | المعجم الأوسط للطبراني | al-Tabarani (d. 360) | 9,721 | Arabic | `al_mujam_al_awsat_al_tabarani` |
| **Mashyakhat Ibn Tahman** | مشيخة ابن طهمان | Ibrahim ibn Tahman (d. 163) | 206 | Arabic | `mashyakhat_ibn_tahman` |
| **Mu'jam Abi Ya'la** | معجم أبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | 331 | Arabic | `mujam_abi_yala` |
| **Mu'jam Ibn al-A'rabi** | معجم ابن الأعرابي | Ibn al-A'rabi (d. 340) | 2,420 | Arabic | `mujam_ibn_al_arabi` |
| **Mu'jam al-Sahaba — Ibn Qani'** | معجم الصحابة لابن قانع | Ibn Qani' al-Baghdadi (d. 351) | 1,975 | Arabic | `mujam_al_sahaba_ibn_qani` |
| **Mu'jam Asami Shuyukh Abi Bakr al-Isma'ili** | معجم أسامي شيوخ أبي بكر الإسماعيلي | Abu Bakr al-Isma'ili (d. 371) | 419 | Arabic | `mujam_asami_shuyukh_abi_bakr_al_ismaili` |
| **Mu'jam Ibn al-Muqri'** | معجم ابن المقرئ | Abu Bakr ibn al-Muqri' (d. 381) | 1,354 | Arabic | `mujam_ibn_al_muqri` |
| **Mu'jam al-Shuyukh — Ibn Jumay' al-Saydawi** | معجم الشيوخ لابن جميع الصيداوي | Ibn Jumay' al-Saydawi (d. 402) | 389 | Arabic | `mujam_al_shuyukh_ibn_jumay_al_saydawi` |
| **al-'Umda min al-Fawa'id (Mashyakhat Shuhda)** | العمدة من الفوائد والآثار الصحاح في مشيخة شهدة | Shuhda bint Ahmad al-Dinawari (d. 574) | 111 | Arabic | `al_umda_min_al_fawaid_mashyakhat_shuhda` |
| **Mashyakhat Muhammad al-Razi Ibn al-Hattab — al-Silafi** | مشيخة محمد الرازي ابن الحطاب | Abu Tahir al-Silafi (d. 576) | 112 | Arabic | `mashyakhat_muhammad_al_razi_ibn_al_hattab_al_silafi` |
| **Mu'jam al-Safar — al-Silafi** | معجم السفر للسلفي | Abu Tahir al-Silafi (d. 576) | 249 | Arabic | `mujam_al_safar_al_silafi` |
| **al-Mu'jam al-Mukhtass bi-l-Muhaddithin — al-Dhahabi** | المعجم المختص بالمحدثين الذهبي | al-Dhahabi (d. 748) | 112 | Arabic | `al_mujam_al_mukhtass_bi_l_muhaddithin_al_dhahabi` |
| **al-Muntakhab min Mu'jam Shuyukh Ibn al-Sam'ani** | المنتخب من معجم شيوخ ابن السمعاني | Ibn al-Sam'ani (d. 562) | 169 | Arabic | `al_muntakhab_min_mujam_shuyukh_ibn_al_samani` |
| **Mu'jam Ashab al-Qadi Abi 'Ali al-Sadafi — Ibn al-Abbar** | معجم أصحاب القاضي أبي علي الصدفي | Ibn al-Abbar al-Quda'i (d. 658) | 181 | Arabic | `mujam_ashab_al_qadi_abi_ali_al_sadafi_ibn_al_abbar` |
| **Mashyakhat Ibn Jama'a** | مشيخة ابن جماعة | Ibn Jama'a (d. 739) | 271 | Arabic | `mashyakhat_ibn_jamaa` |
| **Mashyakhat Ibn al-Bukhari** | مشيخة ابن البخاري | Ahmad ibn Muhammad al-Zahiri (d. 696) | 858 | Arabic | `mashyakhat_ibn_al_bukhari` |
| **Mu'jam al-Shuyukh al-Kabir — al-Dhahabi** | معجم الشيوخ الكبير للذهبي | al-Dhahabi (d. 748) | 797 | Arabic | `mujam_al_shuyukh_al_kabir_al_dhahabi` |
| **Mu'jam al-Shuyukh — Taj al-Din al-Subki** | معجم الشيوخ لتاج الدين السبكي | Taj al-Din al-Subki (d. 771) | 446 | Arabic | `mujam_al_shuyukh_taj_al_din_al_subki` |
| **Hadith Isma'il ibn Ja'far** | حديث إسماعيل بن جعفر | Isma'il ibn Ja'far (d. 180) | 472 | Arabic | `hadith_ismail_ibn_jafar` |
| **Juz' Abi al-Jahm** | جزء أبي جهم البغدادي | Abu al-Jahm al-Baghdadi (d. 228) | 111 | Arabic | `juz_abi_al_jahm` |
| **Hadith Yahya ibn Ma'in (riwayat al-Marwazi)** | حديث يحيى بن معين رواية أبي بكر المروزي | Yahya ibn Ma'in (d. 233) | 205 | Arabic | `hadith_yahya_ibn_main_riwayat_al_marwazi` |
| **Juz' Luwayn al-Missisi** | جزء من حديث لوين المصيصي | Muhammad ibn Sulayman Luwayn (d. 246) | 121 | Arabic | `juz_luwayn_al_missisi` |
| **Hadith Hisham ibn 'Ammar** | حديث هشام بن عمار | Hisham ibn 'Ammar (d. 245) | 144 | Arabic | `hadith_hisham_ibn_ammar` |
| **Juz' Hanbal ibn Ishaq** | جزء حنبل بن إسحاق | Hanbal ibn Ishaq (d. 273) | 102 | Arabic | `juz_hanbal_ibn_ishaq` |
| **al-Awa'il — Ibn Abi 'Asim** | الأوائل لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | 190 | Arabic | `al_awail_ibn_abi_asim` |
| **al-Mafarid 'an Rasul Allah — Abu Ya'la** | المفاريد عن رسول الله صلى الله عليه وسلم لأبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | 114 | Arabic | `al_mafarid_an_rasul_allah_abu_yala` |
| **Fawa'id Ibn al-Bakhtari (juz' 11)** | الجزء الحادي عشر من فوائد ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | 166 | Arabic | `fawaid_ibn_al_bakhtari_juz_11` |
| **Hadith Ibn al-Bakhtari (juz' 4)** | الجزء الرابع من حديث ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | 240 | Arabic | `hadith_ibn_al_bakhtari_juz_4` |
| **Six Majalis of the Amali of Ibn al-Bakhtari** | جزء فيه ستة مجالس من أمالي ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | 132 | Arabic | `six_majalis_of_the_amali_of_ibn_al_bakhtari` |
| **Fawa'id Abi Muhammad al-Fakihi** | فوائد أبي محمد الفاكهي | al-Fakihi (d. 353) | 282 | Arabic | `fawaid_abi_muhammad_al_fakihi` |
| **al-Ghaylaniyyat — Abu Bakr al-Shafi'i** | الفوائد الشهير بالغيلانيات لأبي بكر الشافعي | Abu Bakr al-Shafi'i (d. 354) | 1,108 | Arabic | `al_ghaylaniyyat_abu_bakr_al_shafii` |
| **Turuq Hadith Man Kadhaba 'Alayya — al-Tabarani** | طرق حديث من كذب علي متعمدا للطبراني | al-Tabarani (d. 360) | 177 | Arabic | `turuq_hadith_man_kadhaba_alayya_al_tabarani` |
| **Juz' al-Alf Dinar — al-Qati'i** | جزء الألف دينار للقطيعي | Abu Bakr al-Qati'i (d. 368) | 317 | Arabic | `juz_al_alf_dinar_al_qatii` |
| **Juz' ma rawahu Abu al-Zubayr 'an ghayr Jabir — Abu al-Shaykh** | جزء ما رواه أبي الزبير عن غير جابر | Abu al-Shaykh al-Isbahani (d. 369) | 128 | Arabic | `juz_ma_rawahu_abu_al_zubayr_an_ghayr_jabir_abu_al_shaykh` |
| **Fawa'id Ibn Hayyan — Abu al-Shaykh** | فوائد ابن حيان | Abu al-Shaykh al-Isbahani (d. 369) | 137 | Arabic | `fawaid_ibn_hayyan_abu_al_shaykh` |
| **Ghara'ib Malik ibn Anas — Ibn al-Muzaffar** | غرائب مالك بن أنس | Muhammad ibn al-Muzaffar (d. 379) | 177 | Arabic | `gharaib_malik_ibn_anas_ibn_al_muzaffar` |
| **Hadith Abi al-Fadl al-Zuhri** | حديث أبي الفضل الزهري | al-Hasan ibn 'Ali al-Jawhari (d. 381) | 712 | Arabic | `hadith_abi_al_fadl_al_zuhri` |
| **al-Fawa'id al-Muntaqat 'an al-Shuyukh al-'Awali — al-Harbi** | الفوائد المنتقاة عن الشيوخ العوالي للحربي | 'Ali ibn 'Umar al-Harbi (d. 386) | 151 | Arabic | `al_fawaid_al_muntaqat_an_al_shuyukh_al_awali_al_harbi` |
| **Juz' Abi al-Tahir al-Dhuhli** | جزء أبي الطاهر | Abu al-Tahir al-Dhuhli (d. 393) | 154 | Arabic | `juz_abi_al_tahir_al_dhuhli` |
| **Juz' Ibn Marduyah min Hadith al-Tabarani** | جزء فيه ما انتقى ابن مردويه على أبي القاسم الطبراني لابن مردويه | Ibn Marduyah (d. 410) | 169 | Arabic | `juz_ibn_marduyah_min_hadith_al_tabarani` |
| **al-Arba'un fi Shuyukh al-Sufiyya — al-Malini** | الأربعون في شيوخ الصوفية للماليني | Ahmad ibn Muhammad al-Malini (d. 412) | 136 | Arabic | `al_arbaun_fi_shuyukh_al_sufiyya_al_malini` |
| **Fawa'id Tammam al-Razi** | فوائد تمام الرازي | Tammam ibn Muhammad al-Razi (d. 414) | 1,690 | Arabic | `fawaid_tammam_al_razi` |
| **Fawa'id al-'Iraqiyyin — al-Naqqash** | فوائد العراقيين للنقاش | 'Ali ibn 'Amr al-Naqqash (d. 414) | 110 | Arabic | `fawaid_al_iraqiyyin_al_naqqash` |
| **al-Arba'un al-Sughra — al-Bayhaqi** | الأربعون الصغرى للبيهقي | al-Bayhaqi (d. 458) | 110 | Arabic | `al_arbaun_al_sughra_al_bayhaqi` |
| **al-Mihrawaniyyat** | المهروانيات والفوائد المنتخبة الصحاح والغرائب ليوسف بن محمد | Yusuf ibn Muhammad al-Mihrawani (d. 468) | 173 | Arabic | `al_mihrawaniyyat` |
| **al-Arba'un al-Murattaba 'ala Tabaqat al-Arba'in — Ibn al-Mufaddal** | الأربعين المرتبة على طبقات الأربعين لابن المفضل المقدسي | 'Ali ibn al-Mufaddal al-Maqdisi (d. 611) | 207 | Arabic | `al_arbaun_al_murattaba_ala_tabaqat_al_arbain_ibn_al_mufaddal` |
| **Juz' min Hadith Abi Bakr ibn al-Muqri'** | جزء من حديث أبي بكر بن المقرئ | Muhammad ibn 'Abd al-Rahman al-Muqri' (d. 618) | 187 | Arabic | `juz_min_hadith_abi_bakr_ibn_al_muqri` |
| **'Awali Malik — riwayat Ibn al-Hajib** | عوالي مالك بن أنس رواية ابن الحاجب | 'Umar ibn al-Hajib al-Amini (d. 630) | 101 | Arabic | `awali_malik_riwayat_ibn_al_hajib` |
| **'Awali Malik — Abu Ahmad al-Hakim** | عوالي مالك بن أنس لأبي أحمد الحاكم | Abu Ahmad al-Hakim (d. 378) | 236 | Arabic | `awali_malik_abu_ahmad_al_hakim` |
| **al-Awa'il — Abu 'Aruba al-Harrani** | الأوائل | Abu 'Aruba al-Harrani (d. 318) | 123 | Arabic | `al_awail_abu_aruba_al_harrani` |
| **Juz' min Nuskhat Ibrahim ibn Sa'd** | جزء من نسخة إبراهيم بن سعد | 'Abd al-Wahhab ibn Manda (d. 475) | 104 | Arabic | `juz_min_nuskhat_ibrahim_ibn_sad` |
| **Fawa'id Ibn Bishran (juz' 1-2)** | الجزء الأول والثاني من فوائد ابن بشران | Abu al-Husayn ibn Bishran (d. 415) | 160 | Arabic | `fawaid_ibn_bishran_juz_1_2` |
| **al-Athar al-Marwiyya fi al-At'ima al-Sariyya — Ibn Bashkuwal** | الآثار المروية في الأطعمة العطرية | Ibn Bashkuwal (d. 578) | 127 | Arabic | `al_athar_al_marwiyya_fi_al_atima_al_sariyya_ibn_bashkuwal` |
| **al-Arba'un min al-Musawat — Ibn 'Asakir** | الأربعون حديثا من المساواة | Ibn 'Asakir al-Dimashqi (d. 571) | 121 | Arabic | `al_arbaun_min_al_musawat_ibn_asakir` |
| **al-Tuyuriyyat** | الطيوريات | Abu al-Hasan al-Tuyuri (d. 500) | 510 | Arabic | `al_tuyuriyyat` |
| **Juz' Abi al-'Abbas ibn 'Ism** | جزء أبي العباس بن عصم | Abu al-'Abbas ibn 'Ism (d. 405) | 101 | Arabic | `juz_abi_al_abbas_ibn_ism` |
| **Juz' al-Hasan ibn Rashiq** | جزء الحسن بن رشيق | al-Hasan ibn Rashiq (d. 370) | 100 | Arabic | `juz_al_hasan_ibn_rashiq` |
| **Fawa'id Ibn Akhi Mimi al-Daqqaq** | فوائد ابن أخي ميمي الدقاق | Ibn Akhi Mimi al-Daqqaq (d. 390) | 617 | Arabic | `fawaid_ibn_akhi_mimi_al_daqqaq` |
| **Ahadith 'Affan ibn Muslim** | أحاديث عفان بن مسلم | 'Affan ibn Muslim al-Saffar (d. 219) | 318 | Arabic | `ahadith_affan_ibn_muslim` |
| **Juz' Sa'dan ibn Nasr** | جزء أبي عثمان سعدان بن نصر بن منصور المخرمي | Sa'dan ibn Nasr al-Mukharrimi (d. 265) | 144 | Arabic | `juz_sadan_ibn_nasr` |
| **Musnad Abi Hurayra (juz' 2) — Ibrahim ibn Harb** | الجزء الثاني من مسند أبي هريرة | Ibrahim ibn Harb al-'Askari (d. 282) | 100 | Arabic | `musnad_abi_hurayra_juz_2_ibrahim_ibn_harb` |
| **al-Ahadith al-Mi'a — Ibn Tulun** | الأحاديث المائة للحافظ العلامة محمد بن علي بن طولون | Muhammad ibn 'Ali ibn Tulun (d. 953) | 100 | Arabic | `al_ahadith_al_mia_ibn_tulun` |
| **Bughyat al-Multamis — al-'Ala'i** | بغية الملتمس | al-'Ala'i (d. 761) | 101 | Arabic | `bughyat_al_multamis_al_alai` |
| **Nazm al-La'ali bi-l-Mi'a al-'Awali — Ibn Hajar** | نظم الآلي بالمائة العوالي | Ibn Hajar al-'Asqalani (d. 852) | 118 | Arabic | `nazm_al_laali_bi_l_mia_al_awali_ibn_hajar` |
| **al-Amali fi Athar al-Sahaba — 'Abd al-Razzaq** | الأمالي في آثار الصحابة لعبد الرزاق الصنعاني | 'Abd al-Razzaq al-San'ani (d. 211) | 194 | Arabic | `al_amali_fi_athar_al_sahaba_abd_al_razzaq` |
| **Amali Abi Ishaq al-Hashimi** | أمالي أبي إسحاق | Ibrahim ibn 'Abd al-Samad al-Hashimi (d. 325) | 104 | Arabic | `amali_abi_ishaq_al_hashimi` |
| **Amali al-Mahamili (riwayat Ibn Yahya al-Bayyi')** | أمالي المحاملي رواية ابن يحيى البيع | al-Husayn ibn Isma'il al-Mahamili (d. 330) | 526 | Arabic | `amali_al_mahamili_riwayat_ibn_yahya_al_bayyi` |
| **Amali al-Zajjaji** | أمالي الزجاج | 'Abd al-Rahman ibn Ishaq al-Zajjaji (d. 340) | 225 | Arabic | `amali_al_zajjaji` |
| **Amali Ibn Sam'un al-Wa'iz** | أمالي ابن سمعون الواعظ | Ibn Sam'un al-Wa'iz (d. 387) | 342 | Arabic | `amali_ibn_samun_al_waiz` |
| **Amali Ibn Bishran** | أمالي ابن بشران | Abu al-Qasim ibn Bishran (d. 430) | 988 | Arabic | `amali_ibn_bishran` |
| **al-Amali al-Khamisiyya — al-Shajari** | الأمالي الخميسية للشجري | Yahya ibn al-Husayn al-Shajari (d. 499) | 2,229 | Arabic | `al_amali_al_khamisiyya_al_shajari` |
| **Amali Ibn Bishran (other majalis)** | أمالي ابن بشران ( مجالس أخرى ) | 'Abd al-Malik ibn Bishran (d. 431) | 1,026 | Arabic | `amali_ibn_bishran_other_majalis` |
| **Majalis min Amali Ibn Manda** | مجالس من أمالي أبي عبد الله بن منده | Abu 'Abd Allah ibn Manda (d. 395) | 418 | Arabic | `majalis_min_amali_ibn_manda` |
| | | **145 books** | **344,865** | | |

## 📘 Shia hadith collections

Folder: `hadith/shia/`. The Four Books: al-Kafi in its eight volumes with al-Majlisi's grade on nearly every hadith (*Mir'at al-'Uqul*, 13,931) and al-Behbudi's selection (*Sahih al-Kafi*), al-Saduq's *Man La Yahduruhu al-Faqih* and al-Tusi's *Tahdhib al-Ahkam* and *al-Istibsar* (in Arabic, from the OpenITI corpus); and fifteen more works of al-Saduq, al-Mufid, Ibn Qulawayh, al-Nu'mani, al-Tusi, al-Ahwazi and al-Muhsini, in Arabic and English.

al-Saduq and al-Tusi name only the man they took a hadith from and give their own road to him at the end of the book, in their *Mashyakha*: al-Saduq's is the last entry of al-Faqih; al-Tusi's, which the OpenITI copies leave out, is beside each of his two books in `mashyakha.json` (`isnady-mashyakha/1`), his words from the printed edition. isnady draws these roads at the head of the chains ("رويته عن"); the books' texts are not changed.

| Book | | Compiler | Hadith | Languages | Import id |
|---|---|---|--:|---|---|
| **al-Kafi — al-Kulayni** | الكافي | al-Kulayni (d. 329) | 14,241 | Arabic, English | `al_kafi_al_kulayni` |
| **Man La Yahduruhu al-Faqih — al-Saduq** | من لا يحضره الفقيه | al-Saduq (d. 381) | 5,967 | Arabic | `man_la_yahduruhu_al_faqih_al_shaykh_al_saduq` |
| **Tahdhib al-Ahkam — al-Tusi** | تهذيب الأحكام | al-Tusi (d. 460) | 13,932 | Arabic | `tahdhib_al_ahkam_al_shaykh_al_tusi` |
| **al-Istibsar — al-Tusi** | الاستبصار | al-Tusi (d. 460) | 5,514 | Arabic | `al_istibsar_al_shaykh_al_tusi` |
| **Ikhtiyar Ma'rifat al-Rijal (its reports) — al-Kashshi** | اختيار معرفة الرجال (أخباره) | al-Kashshi (4th century), al-Tusi's selection | 1,162 | Arabic | `akhbar_al_rijal_al_kashshi` |
| **ʿUyun Akhbar al-Rida — al-Saduq** | عيون أخبار الرضا | al-Saduq (d. 381) | 954 | Arabic, English | `uyun_akhbar_al_rida_al_shaykh_al_saduq` |
| **al-Amali — al-Saduq** | الأمالي (الصدوق) | al-Saduq (d. 381) | 1,082 | Arabic, English | `al_amali_al_shaykh_al_saduq` |
| **al-Khisal — al-Saduq** | الخصال | al-Saduq (d. 381) | 1,282 | Arabic, English | `al_khisal_al_shaykh_al_saduq` |
| **al-Tawhid — al-Saduq** | التوحيد | al-Saduq (d. 381) | 575 | Arabic, English | `al_tawhid_al_shaykh_al_saduq` |
| **Ma'ani al-Akhbar — al-Saduq** | معاني الأخبار | al-Saduq (d. 381) | 832 | Arabic, English | `maani_al_akhbar_al_shaykh_al_saduq` |
| **Thawab al-A'mal wa 'Iqab al-A'mal — al-Saduq** | ثواب الأعمال وعقاب الأعمال | al-Saduq (d. 381) | 1,107 | Arabic, English | `thawab_al_amal_wa_iqab_al_amal_al_shaykh_al_saduq` |
| **Sifat al-Shi'a — al-Saduq** | صفات الشيعة | al-Saduq (d. 381) | 71 | Arabic, English | `sifat_al_shia_al_shaykh_al_saduq` |
| **Fada'il al-Shi'a — al-Saduq** | فضائل الشيعة | al-Saduq (d. 381) | 45 | Arabic, English | `fadail_al_shia_al_shaykh_al_saduq` |
| **al-Amali — al-Mufid** | الأمالي (المفيد) | al-Mufid (d. 413) | 387 | Arabic, English | `al_amali_al_shaykh_al_mufid` |
| **Kamil al-Ziyarat — Ibn Qulawayh** | كامل الزيارات | Ibn Qulawayh al-Qummi (d. 368) | 750 | Arabic, English | `kamil_al_ziyarat_ibn_qulawayh_al_qummi` |
| **Kitab al-Ghayba — al-Nu'mani** | كتاب الغيبة (النعماني) | al-Nu'mani (d. c. 360) | 468 | Arabic, English | `kitab_al_ghayba_ibn_abi_zaynab_al_numani` |
| **Kitab al-Ghayba — al-Tusi** | كتاب الغيبة (الطوسي) | al-Tusi (d. 460) | 774 | Arabic, English | `kitab_al_ghayba_al_shaykh_al_tusi` |
| **Kitab al-Mu'min — al-Ahwazi** | كتاب المؤمن | al-Husayn b. Sa'id al-Ahwazi | 201 | Arabic, English | `kitab_al_mumin_al_husayn_ibn_said_al_ahwazi` |
| **Kitab al-Zuhd — al-Ahwazi** | كتاب الزهد | al-Husayn b. Sa'id al-Ahwazi | 290 | Arabic, English | `kitab_al_zuhd_al_husayn_ibn_said_al_ahwazi` |
| **Mu'jam al-Ahadith al-Mu'tabara — al-Muhsini** | معجم الأحاديث المعتبرة | Asif al-Muhsini | 555 | Arabic, English | `mujam_al_ahadith_al_mutabara_asif_al_muhsini` |
| | | **20 books** | **50,189** | | |

## 👥 Narrators (rijal)

Folders: `rijal/sunni/` and `rijal/shia/`.

| Work | | Tradition | Entries | What isnady does with it | Import id |
|---|---|---|--:|---|---|
| **Taqrib al-Tahdhib — Ibn Hajar al-'Asqalani** | تقريب التهذيب | Sunni | 8,824 | every name in the Sunni chains is matched to its narrator; his rank on Ibn Hajar's twelve-step scale, tabaqa, death year and book marks | `taqrib_al_tahdhib_ibn_hajar_al_asqalani` |
| **Rijal al-Najashi — al-Najashi (Shia)** | رجال النجاشي | Shia | 1,269 | every name in the Shia chains is matched to its narrator; his reliability and creed in the critic's own (Imami) terms — never on the Sunni scale | `rijal_al_najashi_ahmad_ibn_ali_al_najashi` |
| **al-Fihrist — al-Tusi (Shia)** | الفهرست للطوسي | Shia | 910 | the authors and al-Tusi's roads to their books; a name of the Shia chains that al-Najashi does not have is looked up here (al-Hasan b. Mahbub, al-Husayn b. Sa'id …) | `al_fihrist_muhammad_ibn_al_hasan_al_tusi` |
| **Rijal al-Tusi — al-Tusi (Shia)** | رجال الطوسي | Shia | 6,429 | the companions of the Prophet and of each Imam, and those who did not narrate from them; a name found in neither al-Najashi nor the Fihrist is looked up here. One man listed under two Imams is one narrator | `rijal_al_tusi_muhammad_ibn_al_hasan_al_tusi` |
| **Ikhtiyar Ma'rifat al-Rijal — al-Kashshi (Shia)** | اختيار معرفة الرجال (رجال الكشي) | Shia | 498 men in 431 sections | al-Tusi's selection from al-Kashshi: the reports about each man, in their order (al-Kashshi gives reports, not a grade); a name of the Shia chains with its father that none of the three books above has is looked up here last | `ikhtiyar_marifat_al_rijal_al_kashshi` |

## 📖 The Qur'an

The text isnady shows in **Books → The Qur'an**, downloaded only when the reader asks for it: the Arabic (Tanzil's simple script) and **60 translations in 18 languages**, each verse as its translator gave it. isnady can also read any other translation of the 98 languages from the source named in the credits.

| Language | Translations |
|---|---|
| Turkish | Diyanet İşleri, Diyanet Vakfı, Elmalılı Hamdi Yazır, Elmalılı Hamdi Yazır (sadeleştirilmiş), Ali Bulaç, Süleyman Ateş, Hasan Basri Çantay, Abdülbâki Gölpınarlı, Adem Uğur, Ali Fikri Yavuz, Celal Yıldırım, Suat Yıldırım, Muhammed Esed, İbn Kesîr (meal), Fî Zılâli'l-Kur'ân, Tefhîmü'l-Kur'ân, Gültekin Onan, Muhammet Abay, Şaban Piriş, Yaşar Nuri Öztürk |
| English | Saheeh International (Umm Muhammad), M. A. S. Abdel Haleem, Mustafa Khattab (The Clear Quran), Mufti Taqi Usmani, al-Hilali and Muhsin Khan, Marmaduke Pickthall, Abdullah Yusuf Ali, Muhammad Asad, Wahiduddin Khan, Ali Quli Qara'i, Mohammad Habib Shakir, Muhammad Sarwar |
| Urdu | Fateh Muhammad Jalandhry, Muhammad Junagarhi, Abul A'la Maududi |
| Indonesian | Kementerian Agama RI, King Fahd Complex |
| Bengali | Muhiuddin Khan, Abu Bakr Zakaria |
| French | Muhammad Hamidullah, Rachid Maach |
| Russian | Elmir Kuliev, Abu Adel |
| Tamil | Jan Trust Foundation, Abdulhameed Baqavi |
| German | A. S. F. Bubenheim and N. Elyas, Amir Zaidan |
| Persian | Hussain Ansarian, Mohammad Mahdi Fooladvand, Naser Makarem Shirazi |
| Spanish | Julio Cortés, Muhammad Isa García |
| Bosnian | Besim Korkut |
| Albanian | Sherif Ahmeti |
| Azerbaijani | Vasim Mammadaliyev and Ziya Bunyadov, Alikhan Musayev |
| Uzbek | Muhammad Sodik Muhammad Yusuf |
| Kazakh | Khalifah Altai |
| Tatar | Yakub ibn Nugman |
| Malay | Abdullah Muhammad Basmeih |

Layout: `quran/suras.json` (the 114 suras: names in Arabic, English and Turkish, Meccan or Medinan, verses), `quran/<language>/<key>.json` (`{"schema": "isnady-quran/1", "key", "language", "translator", "direction", "verses": [[sura, verse, text], …]}`), and the `quran` section of catalog.json listing them.

## 📜 Sira and tabaqat

The life of the Prophet ﷺ and the lives of the scholars, generation by generation — read in isnady's **Books** like the hadith collections, chapter by chapter; al-Dhahabi's two works also give the text beside a narrator's written life and the Huffaz of the Scholars page, Ibn Hajar's *al-Isaba* and Ibn al-Athir's *Usd al-Ghaba* the entries of a Companion beside his life. Folders: `sira/sunni/` and `tabaqat/sunni/` (Sunni works; a Shia work would stand in `sira/shia/`, `tabaqat/shia/`).

| Work | | Compiler | What it holds | Import id |
|---|---|---|---|---|
| **al-Sira al-Nabawiyya** | السيرة النبوية لابن هشام | Ibn Hisham (d. 218; 213 in some sources), from Ibn Ishaq (d. 151) | The life of the Prophet ﷺ as Ibn Ishaq told it and Ibn Hisham edited it: his lineage, birth, the revelation, Mecca, the Hijra, the campaigns and his death — 264 chapters, 2,109 sections, each report with its chain as the author gives it. | `al_sira_al_nabawiyya_ibn_hisham` |
| **Siyar A'lam al-Nubala'** | سير أعلام النبلاء | al-Dhahabi (d. 748) | The lives of the Companions, the Successors and the scholars after them, generation by generation, to al-Dhahabi's own time — 5,851 entries; the source of the written lives isnady shows beside a narrator. | `siyar_alam_al_nubala_al_dhahabi` |
| **Tadhkirat al-Huffaz** | تذكرة الحفاظ | al-Dhahabi (d. 748) | The 1,176 hadith masters (huffaz) from Abu Bakr to al-Dhahabi's teachers, in 21 generations; the source of the Huffaz of the Scholars page. | `tadhkirat_al_huffaz_al_dhahabi` |
| **al-Isaba fi Tamyiz al-Sahaba** | الإصابة في تمييز الصحابة | Ibn Hajar al-'Asqalani (d. 852) | The Companions, letter by letter, each letter in four parts (those whose companionship is established, those born in the Prophet's lifetime, the mukhadramun, those counted among them by mistake) — 12,303 entries; the source beside a Companion's life. | `al_isaba_fi_tamyiz_al_sahaba_ibn_hajar` |
| **Usd al-Ghaba** | أسد الغابة في معرفة الصحابة | Ibn al-Athir (d. 630) | The Companions, from the books of Ibn Manda, Abu Nu'aym, Ibn 'Abd al-Barr and Abu Musa, whose marks (ب د ع س) stand at each entry — 7,715 entries; the source beside a Companion's life. | `usd_al_ghaba_ibn_al_athir` |

## 📜 Written sources (sahifa)

The hadith that were written down early, and where that writing lives in the books — the Sunni road and the Shia road apart. Each file lists its hadith as `[book, number]` of the books here; imported, it is a book of isnady's **Books** whose hadith are those of the books themselves (nothing is copied). Only Hammam's sahifa came down whole; the others live in later books and are named so. Folders: `sahifa/sunni/` and `sahifa/shia/`.


**Sunni**

| Written source | | Hadith | Import id |
|---|---|--:|---|
| **The Sahifa of Hammam b. Munabbih** | صحيفة همام بن منبه | 138 | `sahifat_hammam_ibn_munabbih` |
| **al-Sahifa al-Sadiqa of 'Abdullah b. 'Amr** | الصحيفة الصادقة لعبد الله بن عمرو | 253 | `al_sahifa_al_sadiqa_abd_allah_ibn_amr` |
| **The sahifa of 'Ali** | صحيفة علي | 24 | `sahifat_ali_ibn_abi_talib` |
| **Abu Bakr's letter on zakat** | كتاب أبي بكر في الصدقة | 8 | `kitab_al_sadaqa_abi_bakr` |
| **The letter for 'Amr b. Hazm** | كتاب عمرو بن حزم | 6 | `kitab_amr_ibn_hazm` |
| **Writing in the chains** | الكتابة في الأسانيد | 121 | `al_kitaba_fi_al_asanid_ahl_al_sunna` |

**Shia**

| Written source | | Hadith | Import id |
|---|---|--:|---|
| **The Book of 'Ali** | كتاب علي | 68 | `kitab_ali_fi_al_kutub_al_shiiyya` |
| **al-Jami'a** | الجامعة | 5 | `al_jamia_fi_al_kutub_al_shiiyya` |
| **Mushaf Fatima, as the Shia books relate it** | مصحف فاطمة كما ترويه الكتب الشيعية | 9 | `mushaf_fatima_fi_al_kutub_al_shiiyya` |
| **Writing in the chains, and letters to the Imams** | الكتابة في الأسانيد والمكاتبة مع الأئمة | 339 | `al_mukataba_maa_al_aimma` |

---

## 🧩 The formats

<details>
<summary><b>catalog.json — <code>isnady-catalog/1</code></b></summary>

```json
{
  "schema": "isnady-catalog/1",
  "id": "isnady", "name": "isnady — all sources (default)",
  "homepage": "https://github.com/bayramkotan/isnady-data",
  "entries": [
    { "id": "sahih_al_bukhari", "title": "Sahih al-Bukhari", "title_ar": "صحيح البخاري",
      "kind": "hadith", "tradition": "sunni", "format": "isnady",
      "location": "hadith/sunni/sahih_al_bukhari/book.json", "book": "bukhari",
      "languages": ["ara", "eng", "tur"], "license": "Unlicense", "hadith": 7590 }
  ]
}
```

`location` is relative to the catalog, so the same catalog works on GitHub, in a clone and on a USB stick. `kind` is `hadith` or `rijal` (in `entries`), `quran`, `sahifa`, `sira` or `tabaqat` (in `library`); `tradition` is `sunni` or `shia` (`all` for the Qur'an), and the folder follows both: `<kind>/<tradition>/…`; `format` names the reader isnady uses (`isnady`, `taqrib`, `najashi`, `openiti-work`, `isnady-sahifa` …). `sha256` and `size` are the book's fingerprint (the sha256 of its files) and its bytes: isnady compares the fingerprint with the one it imported and offers only the books that changed (Get updates).

</details>

<details>
<summary><b>book.json and the language files — <code>isnady-book/1</code></b></summary>

```json
{
  "schema": "isnady-book/1", "key": "kafi", "title": "al-Kafi — al-Kulayni", "title_ar": "الكافي",
  "tradition": "shia", "compiler": "al-Kulayni (d. 329)",
  "languages": { "ara": { "file": "ara.json", "name": "Arabic", "direction": "rtl" },
                 "eng": { "file": "eng.json", "name": "English", "direction": "ltr" } },
  "hadiths": [
    { "n": "1:6", "sort": 100006.0, "s": 1002,
      "grades": [["al-Majlisi (Mir'at al-'Uqul)", "موثق ول يقصر عن الصحيح"]] }
  ]
}
```

Each hadith: `n` its number as the book gives it, `sort` its place, `s` its chapter, `refs` other numberings, `grades` every grade as `[scholar, grade]`, exactly as written. Each language file (`ara.json`, `eng.json` …) holds `{"language", "sections": {chapter: title}, "texts": {number: text}}`.

</details>

<details>
<summary><b>mashyakha.json — <code>isnady-mashyakha/1</code></b></summary>

```json
{
  "schema": "isnady-mashyakha/1", "book": "tahdhib",
  "title": "Mashyakha of Tahdhib al-Ahkam — al-Tusi", "title_ar": "مشيخة تهذيب الأحكام",
  "compiler": "al-Tusi (d. 460)", "edition": "…", "pages": "https://ar.lib.eshia.ir/27854/1/4",
  "text": "قال محمد بن الحسن بن علي الطوسي … فما ذكرنا في هذا الكتاب عن محمد بن يعقوب الكليني فقد أخبرنا به …"
}
```

The compiler's own text alone, as the printed edition gives it above the editor's line: the editor's notes, their numbers and his brackets are left out, nothing else. isnady reads each road ("وما ذكرته عن فلان فقد أخبرني به …") and draws it at the head of the chains of the book beside it.

</details>

---

## 🔄 How it is made

Both are tools in the isnady repository:

```bash
python tools/build_data_repo.py --mirror ~/Github/isnady-data   # convert every source into this repository
python tools/publish_database.py ~/Github/isnady-data           # a ready database for a Release, and derived/
python tools/build_mashyakha.py PAGES ~/Github/isnady-data      # al-Tusi's Mashyakha, from the edition's pages
```

`publish_database.py` copies the database compactly, leaves out everything imported from a user's own files (they never leave that computer), zips it for a Release (`db-<date>`) and copies the saved computations into `derived/`, so they are not computed again for the same data.

---

## 📜 Licences and credits

Every book records its licence, and isnady shows them all under **Help → Licences**. The texts here were first made available by others; thank you:

| Texts | First published by | Licence |
|---|---|---|
| The six books, the Muwatta, the Forties — text and translations | fawazahmed0/hadith-api | The Unlicense |
| Musnad Ahmad, Sunan al-Darimi — voweled text | Open Hadith Data | ODbL 1.0 (a database made from it stays under the ODbL) |
| Riyad al-Salihin, al-Shama'il, Bulugh al-Maram, al-Adab al-Mufrad, Mishkat — text and English | sunnah.com, via AhmedBaset/hadith-json | not stated |
| The Shia collections — text, English, grades | thaqalayn.net, via MohammedArab1/ThaqalaynAPI | not stated |
| al-Hakim's Mustadrak; al-Saduq's Faqih, al-Tusi's Tahdhib and Istibsar; the Taqrib, al-Najashi's Rijal, al-Tusi's Rijal and Fihrist, al-Kashshi's Ikhtiyar; Ibn Hisham's Sira; al-Dhahabi's Siyar and Tadhkira; Ibn Hajar's Isaba and Ibn al-Athir's Usd al-Ghaba | the OpenITI corpus | not stated |
| 122 hadith books after the Six — Ibn Hibban, al-Nasa'i's Kubra, al-Daraqutni, the musnads of al-Tayalisi, Ibn Rahawayh, al-Humaydi, al-Bazzar and Abu Ya'la, al-Tabarani's Awsat and Saghir, the mu'jams, mashyakhas, ajza' and amali — text, numbers and pages | [hadith-kg](https://huggingface.co/datasets/emadjumaah/hadith-kg) by Emad Jumaah | CC BY 4.0 |
| al-Tusi's Mashyakha of al-Tahdhib and al-Istibsar | the printed edition (Dar al-Kutub al-Islamiyya; al-Tahdhib with the Sharh al-Mashyakha of Hasan al-Musawi al-Kharsan), as [lib.eshia.ir](https://lib.eshia.ir) gives it | not stated |
| The Qur'an — the Arabic and the translations | fawazahmed0/quran-api; the Arabic from tanzil.net, the translations from Tanzil, QuranEnc and others, each named in catalog.json | The Unlicense (the collection); Tanzil's text verbatim, as its terms ask |

isnady itself is MIT-licensed: [bayramkotan/isnady](https://github.com/bayramkotan/isnady).
