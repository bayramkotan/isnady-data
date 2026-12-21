<h1 align="center">📚 isnady-data</h1>

<p align="center"><strong>The data of <a href="https://github.com/bayramkotan/isnady">isnady</a>: every hadith collection and rijal work it reads, Sunni and Shia, in one place and one format</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/hadith%20collections-163-1D4777?style=for-the-badge" alt="collections">
  <img src="https://img.shields.io/badge/hadith-392%2C600-A47E24?style=for-the-badge" alt="hadith">
  <img src="https://img.shields.io/badge/rijal%20works-5-5B6878?style=for-the-badge" alt="rijal">
  <img src="https://img.shields.io/badge/languages-9-14304F?style=for-the-badge" alt="languages">
</p>

isnady ships without hadith data. It reads it from a **data repository**, and this one is its default: everything isnady can read — **143 Sunni and 20 Shia hadith collections (392,600 hadith)** and **5 works on the narrators** — converted once into isnady's own format, each book in a folder named by its full title and its compiler. Nothing here has to be prepared by hand: isnady lists these books in **Settings → Data sources** and imports any of them with one click, or all of them at once.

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

## 🧭 How the books are grouped

Every book is placed in three layers, all of them in `catalog.json` — so isnady, the phone app and isnady.net read the same grouping — and every report, where its source says it, carries a fourth:

| Layer | Field | One or more | What it says |
|---|---|---|---|
| **Kind** (shelf) | `kind` | one | what sort of book it is: hadith, Qur'an, sahifa, sira, tabaqat, rijal — and tafsir, fiqh, zuhd, 'aqida, tarikh and usul when those books come |
| **Genre** | `genre` | one | what kind of hadith book, in the names the hadith literature gives them (sahih, sunan, musnad, mu'jam, juz', amali …) |
| **Tags** | `tags` | any number | what else it is: one of the Six, the Nine or the Four Books, a book of adab or zuhd, mostly athar, of high chains … |
| **Whose word** | `refs.type` in `book.json`, `types` in the catalog | one per report | marfu' (the Prophet ﷺ), qudsi, mawquf (a Companion), maqtu' (a Follower) |

**A book can be more than one thing.** Its genre is one, its tags as many as fit: al-Bukhari is a *sahih* and one of the Six and of the Nine; Riyad al-Salihin a *selection* tagged adab and zuhd; Bulugh al-Maram a book of *ahkam* tagged selection. **And a word of the Prophet ﷺ is a hadith in whatever book it stands** — a musnad, a book of fiqh or of zuhd alike: searching for hadith means the marfu' and qudsi reports of every book; the words of the Companions and the Followers are *athar*, searched apart.

### Kinds

| Kind | | Türkçe | العربية | Books |
|---|---|---|---|--:|
| `hadith` | Hadith collections | Hadis kitapları | كتب الحديث | 163 |
| `quran` | The Qur'an | Kur'ân | القرآن | 1 |
| `sahifa` | Written sources (sahifa) | Sahîfeler | الصحف | 10 |
| `sira` | Sira | Siyer | السيرة | 1 |
| `tabaqat` | Lives of the scholars (tabaqat) | Tabakat | الطبقات | 4 |
| `rijal` | Narrators (rijal) | Ricâl | الرجال | 5 |

### Genres of the hadith books

| Genre | | Türkçe | العربية | Books | Hadith | For example |
|---|---|---|---|--:|--:|---|
| `sahih` | Sahih | Sahîh | صحيح | 5 | 30,385 | Sahih al-Bukhari, Sahih Muslim, Sahih Ibn Khuzayma … |
| `mustakhraj` | Mustakhraj | Müstahrec | مستخرج | 3 | 11,728 | Mustakhraj Abi 'Awana, al-Musnad al-Mustakhraj 'ala Sahih Muslim — Abu Nu'aym, Mukhtasar al-Ahkam (Mustakhraj 'ala Jami' al-Tirmidhi) — al-Tusi |
| `mustadrak` | Mustadrak | Müstedrek | مستدرك | 1 | 8,855 | al-Mustadrak 'ala al-Sahihayn |
| `sunan` | Sunan | Sünen | سنن | 13 | 68,947 | Sunan Abi Dawud, Sunan al-Nasa'i, Sunan Ibn Majah … |
| `jami` | Jami' | Câmi' | جامع | 4 | 20,577 | Jami' al-Tirmidhi, al-Jami' — Ma'mar ibn Rashid, al-Jami' fi al-Hadith — Ibn Wahb … |
| `muwatta` | Muwatta' | Muvatta' | موطأ | 4 | 4,695 | Muwatta Malik, al-Muwatta' — riwayat Muhammad ibn al-Hasan al-Shaybani, al-Muwatta' — riwayat Abi Mus'ab al-Zuhri … |
| `musannaf` | Musannaf | Musannef | مصنف | 2 | 58,918 | al-Musannaf — Ibn Abi Shayba, al-Musannaf — 'Abd al-Razzaq |
| `musnad` | Musnad | Müsned | مسند | 26 | 66,954 | Musnad Ahmad ibn Hanbal, Musnad Abi Dawud al-Tayalisi, Musnad Ishaq ibn Rahawayh … |
| `zawaid` | Zawa'id | Zevâid | زوائد | 5 | 17,384 | al-Matalib al-'Aliya — Ibn Hajar, Ithaf al-Khiyara al-Mahara — al-Busiri, Bughyat al-Bahith 'an Zawa'id Musnad al-Harith — al-Haythami … |
| `mujam` | Mu'jam | Mu'cem | معجم | 15 | 41,809 | al-Mu'jam al-Kabir — al-Tabarani, al-Mu'jam al-Saghir — al-Tabarani, al-Mu'jam al-Awsat — al-Tabarani … |
| `mashyakha` | Mashyakha | Meşyaha | مشيخة | 5 | 1,558 | Mashyakhat Ibn Tahman, al-'Umda min al-Fawa'id (Mashyakhat Shuhda), Mashyakhat Muhammad al-Razi Ibn al-Hattab — al-Silafi … |
| `juz` | Juz' | Cüz | جزء | 30 | 5,493 | Hadith Isma'il ibn Ja'far, Juz' Abi al-Jahm, Hadith Yahya ibn Ma'in (riwayat al-Marwazi) … |
| `fawaid` | Fawa'id | Fevâid | فوائد | 11 | 5,104 | Fawa'id Ibn al-Bakhtari (juz' 11), Fawa'id Abi Muhammad al-Fakihi, al-Ghaylaniyyat — Abu Bakr al-Shafi'i … |
| `arbain` | Arba'un (forty) | Erbaîn | أربعون | 7 | 696 | Forty Hadith of al-Nawawi, Forty Hadith Qudsi, Forty Hadith of Shah Waliullah Dehlawi … |
| `amali` | Amali | Emâlî | أمالي | 10 | 5,199 | Six Majalis of the Amali of Ibn al-Bakhtari, al-Amali fi Athar al-Sahaba — 'Abd al-Razzaq, Amali Abi Ishaq al-Hashimi … |
| `ahkam` | Ahkam (hadith of the rulings) | Ahkâm hadisleri | أحاديث الأحكام | 4 | 27,180 | Bulugh al-Maram, Man La Yahduruhu al-Faqih — al-Saduq, Tahdhib al-Ahkam — al-Tusi … |
| `selection` | Selection (muntakhab) | Seçme (müntehab) | منتخب | 3 | 6,879 | Riyad al-Salihin, Mishkat al-Masabih, Mu'jam al-Ahadith al-Mu'tabara — al-Muhsini |
| `thematic` | Book on one subject | Konu kitabı | كتاب في موضوع | 15 | 10,239 | al-Shama'il al-Muhammadiyya, al-Adab al-Mufrad, Ikhtiyar Ma'rifat al-Rijal (its reports) — al-Kashshi … |

### Tags

| Tag | | Türkçe | العربية | Books |
|---|---|---|---|---|
| `kutub-sitta` | The Six Books | Kütüb-i Sitte | الكتب الستة | Sahih al-Bukhari, Sahih Muslim, Sunan Abi Dawud, Jami' al-Tirmidhi, Sunan al-Nasa'i, Sunan Ibn Majah |
| `kutub-tisa` | The Nine Books | Kütüb-i Tis'a | الكتب التسعة | Sahih al-Bukhari, Sahih Muslim, Sunan Abi Dawud, Jami' al-Tirmidhi, Sunan al-Nasa'i, Sunan Ibn Majah … (9) |
| `kutub-arbaa` | The Four Books (Shia) | Kütüb-i Erbaa (Şîa) | الكتب الأربعة | al-Kafi — al-Kulayni, Man La Yahduruhu al-Faqih — al-Saduq, Tahdhib al-Ahkam — al-Tusi, al-Istibsar — al-Tusi |
| `qudsi` | Hadith qudsi | Kudsî hadis | حديث قدسي | Forty Hadith Qudsi |
| `athar` | Much athar (Companions, Followers) | Çok eser (sahâbe, tâbiûn) | آثار | al-Musannaf — Ibn Abi Shayba, al-Musannaf — 'Abd al-Razzaq, Sunan Sa'id ibn Mansur, Ma'rifat al-Sunan wa-l-Athar — al-Bayhaqi, al-Jami' — Ma'mar ibn Rashid, al-Jami' fi al-Hadith — Ibn Wahb … (9) |
| `sahaba` | The Companions | Sahâbe | الصحابة | Mu'jam al-Sahaba — Ibn Qani', al-Amali fi Athar al-Sahaba — 'Abd al-Razzaq |
| `awali` | High chains ('awali) | Âlî isnad | العوالي | 'Awali Malik — riwayat Ibn al-Hajib, 'Awali Malik — Abu Ahmad al-Hakim, al-Arba'un min al-Musawat — Ibn 'Asakir, Bughyat al-Multamis — al-'Ala'i, Nazm al-La'ali bi-l-Mi'a al-'Awali — Ibn Hajar |
| `awail` | Firsts (awa'il) | Evâil | الأوائل | al-Awa'il — Ibn Abi 'Asim, al-Awa'il — Abu 'Aruba al-Harrani |
| `gharaib` | Rare reports (ghara'ib) | Garâib | الغرائب | Ghara'ib Malik ibn Anas — Ibn al-Muzaffar |
| `ahkam` | Rulings | Ahkâm | الأحكام | Mukhtasar al-Ahkam (Mustakhraj 'ala Jami' al-Tirmidhi) — al-Tusi, al-Muntaqa — Ibn al-Jarud |
| `fiqh` | Fiqh | Fıkıh | الفقه | Ma'rifat al-Sunan wa-l-Athar — al-Bayhaqi |
| `usul` | Principles (usul) | Usûl | الأصول | al-Madkhal ila al-Sunan al-Kubra — al-Bayhaqi |
| `adab` | Adab | Edep | الأدب | Riyad al-Salihin, al-Adab al-Mufrad, Kitab al-Mu'min — al-Ahwazi |
| `zuhd` | Zuhd | Zühd | الزهد | Riyad al-Salihin, al-Arba'un fi Shuyukh al-Sufiyya — al-Malini, Kitab al-Zuhd — al-Ahwazi |
| `targhib` | Reward and warning (targhib) | Tergîb ve terhîb | الترغيب والترهيب | Thawab al-A'mal wa 'Iqab al-A'mal — al-Saduq |
| `aqida` | Belief ('aqida) | Akîde | العقيدة | al-Tawhid — al-Saduq, Kitab al-Ghayba — al-Nu'mani, Kitab al-Ghayba — al-Tusi |
| `shamail` | Shama'il | Şemâil | الشمائل | al-Shama'il al-Muhammadiyya |
| `sira` | Sira | Siyer | السيرة | al-Shama'il al-Muhammadiyya |
| `fadail` | Virtues (fada'il) | Fezâil | الفضائل | Sifat al-Shi'a — al-Saduq, Fada'il al-Shi'a — al-Saduq |
| `akhbar` | Reports (akhbar) | Ahbâr | الأخبار | ʿUyun Akhbar al-Rida — al-Saduq |
| `ziyara` | Visiting (ziyara) | Ziyaret | الزيارة | Kamil al-Ziyarat — Ibn Qulawayh |
| `rijal` | Narrators (rijal) | Ricâl | الرجال | Ikhtiyar Ma'rifat al-Rijal (its reports) — al-Kashshi |
| `selection` | Selection | Seçme | منتخب | Bulugh al-Maram |

### Whose word: the reports of the books that say it

120 books say for each report whose word it is (the books from hadith-kg). Their 151,378 reports:

| `refs.type` | Whose word | Türkçe | العربية | Reports |
|---|---|---|---|--:|
| `marfu` | marfu' — the Prophet ﷺ | merfû | مرفوع | 127,105 |
| `qudsi` | qudsi — the Prophet ﷺ telling from God | kudsî | قدسي | 2,178 |
| `mawquf` | mawquf — a Companion | mevkûf | موقوف | 15,343 |
| `maqtu` | maqtu' — a Follower | maktû' | مقطوع | 6,752 |

The other books do not mark it report by report: the six books, the Muwatta and the musnads are books of marfu' hadith with the athar their compilers added; the musannafs carry many athar.

**How hadith are counted.** The number of hadith is the number of reports with their Arabic text in the hadith books — every report a book numbers, the athar of the books that carry them included; the table above tells how many of them go back to the Prophet ﷺ where the source says it.

---

## 📚 The works beyond the hadith collections

**285 works, 386,222 reports with their chains, 159,561 of them going back to the Prophet ﷺ** — the other collections of [hadith-kg](https://huggingface.co/datasets/emadjumaah/hadith-kg) (CC BY 4.0), each on the shelf of its kind: the sciences of hadith, 'aqida, fiqh, tafsir, the sciences of the Qur'an, the sira, history and lives, zuhd and akhlaq; and the hadith books of two other roads, the Zaydi and the Ibadi. Each is in the same format as the hadith books (`<kind>/<road>/<book>/book.json` and `ara.json`), every report under its number in the source with its page in the printed edition and whose word it is (`refs.type`). **A word of the Prophet ﷺ is a hadith in whatever book it stands**: these books' marfu' reports join the hadith search, their other reports are athar and reports, searched apart.

They are listed under `works` in `catalog.json`. isnady up to 0.8.41 reads `entries` and `library` only, so it neither lists them nor puts them in its database, and the ready database does not hold them yet: the version that groups the shelves reads them. Not taken again: al-Tirmidhi's al-Shama'il, al-Bukhari's al-Adab al-Mufrad, Ibn al-Athir's Usd al-Ghaba and al-Dhahabi's Siyar, which isnady-data has from fuller sources. A language file over 25 MB is cut into parts (`ara-1.json`, `ara-2.json` …, listed as `files` in `book.json`): al-Tabari's Tafsir in two, Ibn 'Asakir's Tarikh Dimashq in four.

| Shelf (`kind`) | | Türkçe | العربية | Works | Reports | Marfu' and qudsi |
|---|---|---|---|--:|--:|--:|
| `usul` | Sciences of hadith | Hadis usûlü | علوم الحديث | 28 | 19,570 | 10,556 |
| `aqida` | Belief ('aqida) | Akîde | العقيدة | 34 | 33,282 | 18,576 |
| `fiqh` | Fiqh | Fıkıh | الفقه | 42 | 46,420 | 31,225 |
| `tafsir` | Tafsir | Tefsir | التفسير | 13 | 65,147 | 8,257 |
| `ulum-al-quran` | Sciences of the Qur'an | Kur'ân ilimleri | علوم القرآن | 7 | 4,122 | 1,768 |
| `sira` | Sira and Shama'il | Siyer ve şemâil | السيرة والشمائل | 7 | 6,611 | 5,687 |
| `tarikh` | History and lives | Târih ve terâcim | التراجم والتواريخ | 49 | 162,425 | 62,545 |
| `zuhd` | Zuhd and akhlaq | Zühd ve ahlâk | الزهد والأخلاق | 101 | 44,614 | 17,944 |
| `adab` | Language and letters | Dil ve edebiyat | الأدب واللغة | 1 | 225 | 13 |
| `hadith` | Hadith of the other roads | Diğer yolların hadisleri | أحاديث المذاهب الأخرى | 3 | 3,806 | 2,990 |

### Sciences of hadith · Hadis usûlü · علوم الحديث

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **Ikhtilaf al-Hadith — al-Shafi'i** | اختلاف الحديث للشافعي | al-Shafi'i (d. 204) | sunni | Reports that seem to differ | 227 | 215 | `ikhtilaf_al_hadith_al_shafii` |
| **Gharib al-Hadith — Abu 'Ubayd al-Qasim ibn Sallam** | غريب الحديث للهروي | Abu 'Ubayd al-Qasim ibn Sallam (d. 224) | sunni | Rare words (gharib) | 195 | 172 | `gharib_al_hadith_abu_ubayd_al_qasim_ibn_sallam` |
| **al-Marasil — Abu Dawud** | المراسيل مع الأسانيد لأبي داود | Abu Dawud al-Sijistani (d. 275) | sunni | Mursal reports | 485 | 477 | `al_marasil_abu_dawud` |
| **Ta'wil Mukhtalif al-Hadith — Ibn Qutayba** | تأويل مختلف الحديث لابن قتيبة | Ibn Qutayba (d. 276) | sunni | Reports that seem to differ | 144 | 97 | `tawil_mukhtalif_al_hadith_ibn_qutayba` |
| **Gharib al-Hadith — Ibrahim al-Harbi** | غريب الحديث للحربي | Ibrahim ibn Ishaq al-Harbi (d. 285) | sunni | Rare words (gharib) | 2,282 | 614 | `gharib_al_hadith_ibrahim_al_harbi` |
| **al-Dala'il fi Gharib al-Hadith — al-Saraqusti** | الدلائل في غريب الحديث | Qasim ibn Thabit al-Saraqusti (d. 302) | sunni | Rare words (gharib) | 604 | 163 | `al_dalail_fi_gharib_al_hadith_al_saraqusti` |
| **al-Marasil — Ibn Abi Hatim** | المراسيل لابن أبي حاتم | Ibn Abi Hatim al-Razi (d. 327) | sunni | Mursal reports | 981 | 46 | `al_marasil_ibn_abi_hatim` |
| **al-Muhaddith al-Fasil — al-Ramahurmuzi** | المحدث الفاصل بين الرواي والواعي | al-Ramahurmuzi (d. 360) | sunni |  | 812 | 258 | `al_muhaddith_al_fasil_al_ramahurmuzi` |
| **Amthal al-Hadith — al-Ramahurmuzi** | أمثال الحديث للرامهرمزي | al-Ramahurmuzi (d. 360) | sunni |  | 166 | 131 | `amthal_al_hadith_al_ramahurmuzi` |
| **Amthal al-Hadith — Abu al-Shaykh** | أمثال الحديث لأبي الشيخ الأصبهاني | Abu al-Shaykh al-Isbahani (d. 369) | sunni | History of a city | 338 | 315 | `amthal_al_hadith_abu_al_shaykh` |
| **Nasikh al-Hadith wa-Mansukhuh — Ibn Shahin** | ناسخ الحديث ومنسوخه لابن شاهين | Ibn Shahin (d. 385) | sunni | Abrogating and abrogated | 674 | 606 | `nasikh_al_hadith_wa_mansukhuh_ibn_shahin` |
| **Gharib al-Hadith — al-Khattabi** | غريب الحديث للخطابي | al-Khattabi (d. 388) | sunni | Rare words (gharib) | 1,162 | 661 | `gharib_al_hadith_al_khattabi` |
| **Tashifat al-Muhaddithin — al-'Askari** | تصحيفات المحدثين | al-Hasan ibn 'Abd Allah al-'Askari (d. 382) | sunni |  | 201 | 168 | `tashifat_al_muhaddithin_al_askari` |
| **Ma'rifat 'Ulum al-Hadith — al-Hakim** | معرفة علوم الحديث للحاكم | al-Hakim al-Naysaburi (d. 405) | sunni |  | 490 | 265 | `marifat_ulum_al_hadith_al_hakim` |
| **al-Jami' li-Akhlaq al-Rawi wa-Adab al-Sami' — al-Khatib** | الجامع لأخلاق الراوي وآداب السامع للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni |  | 1,956 | 412 | `al_jami_li_akhlaq_al_rawi_wa_adab_al_sami_al_khatib` |
| **al-Kifaya fi 'Ilm al-Riwaya — al-Khatib** | الكفاية في علم الرواية للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni |  | 309 | 245 | `al_kifaya_fi_ilm_al_riwaya_al_khatib` |
| **Taqyid al-'Ilm — al-Khatib** | تقييد العلم للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni | Knowledge | 164 | 74 | `taqyid_al_ilm_al_khatib` |
| **Talkhis al-Mutashabih fi al-Rasm — al-Khatib** | تلخيص المتشابه في الرسم | al-Khatib al-Baghdadi (d. 463) | sunni |  | 1,336 | 1,004 | `talkhis_al_mutashabih_fi_al_rasm_al_khatib` |
| **Sharaf Ashab al-Hadith — al-Khatib** | شرف أصحاب الحديث للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni |  | 301 | 57 | `sharaf_ashab_al_hadith_al_khatib` |
| **Mudih Awham al-Jam' wa-l-Tafriq — al-Khatib** | موضح أوهام الجمع والتفريق للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni |  | 1,863 | 1,440 | `mudih_awham_al_jam_wa_l_tafriq_al_khatib` |
| **al-Ilma' ila Ma'rifat Usul al-Riwaya — al-Qadi 'Iyad** | الإلماع إلى علم أصول الرواية لقاضي عياض | al-Qadi 'Iyad (d. 544) | sunni |  | 168 | 41 | `al_ilma_ila_marifat_usul_al_riwaya_al_qadi_iyad` |
| **Adab al-Imla' wa-l-Istimla' — Ibn al-Sam'ani** | أدب الإملاء والاستملاء لابن السمعاني | Ibn al-Sam'ani (d. 562) | sunni |  | 173 | 139 | `adab_al_imla_wa_l_istimla_ibn_al_samani` |
| **Ghawamid al-Asma' al-Mubhama — Ibn Bashkuwal** | غوامض الأسماء المبهمة لابن بشكوال | Ibn Bashkuwal (d. 578) | sunni | Unnamed people (mubhamat) | 769 | 624 | `ghawamid_al_asma_al_mubhama_ibn_bashkuwal` |
| **al-I'tibar fi al-Nasikh wa-l-Mansukh min al-Athar — al-Hazimi** | الاعتبار في الناسخ والمنسوخ من الآثار للحازمي | al-Hazimi (d. 584) | sunni | Abrogating and abrogated | 469 | 405 | `al_itibar_fi_al_nasikh_wa_l_mansukh_min_al_athar_al_hazimi` |
| **I'lam al-'Alim ba'd Rusukhih bi-Nasikh al-Hadith wa-Mansukhih — Ibn al-Jawzi** | إعلام العالم بعد رسوخه بناسخ الحديث ومنسوخه | Ibn al-Jawzi (d. 597) | sunni | Abrogating and abrogated | 245 | 238 | `ilam_al_alim_bad_rusukhih_bi_nasikh_al_hadith_wa_mansukhih_ibn_al_jawzi` |
| **Taghliq al-Ta'liq — Ibn Hajar** | تغليق التعليق لابن حجر | Ibn Hajar al-'Asqalani (d. 852) | sunni |  | 2,453 | 1,312 | `taghliq_al_taliq_ibn_hajar` |
| **Itharat al-Fawa'id — Ibn 'Abd al-Barr** | إثارة الفوائد | Ibn 'Abd al-Barr (d. 463) | sunni |  | 395 | 348 | `itharat_al_fawaid_ibn_abd_al_barr` |
| **al-Qussas wa-l-Mudhakkirin — Ibn al-Jawzi** | القصاص والمذكرين لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 208 | 29 | `al_qussas_wa_l_mudhakkirin_ibn_al_jawzi` |

### Belief ('aqida) · Akîde · العقيدة

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **al-Iman — Ibn Abi Shayba** | الإيمان لابن أبي شيبة | Ibn Abi Shayba (d. 235) | sunni | Faith (iman) | 134 | 55 | `al_iman_ibn_abi_shayba` |
| **al-Radd 'ala al-Jahmiyya — 'Uthman al-Darimi** | الرد على الجهمية للدارمي | 'Uthman ibn Sa'id al-Darimi (d. 255) | sunni |  | 201 | 113 | `al_radd_ala_al_jahmiyya_uthman_al_darimi` |
| **Khalq Af'al al-'Ibad — al-Bukhari** | خلق أفعال العباد للبخاري | al-Bukhari (d. 256) | sunni |  | 234 | 205 | `khalq_afal_al_ibad_al_bukhari` |
| **Naqd al-Imam Abi Sa'id 'ala al-Marisi — 'Uthman al-Darimi** | نقض الإمام أبي سعيد على المريسي العنيد | 'Uthman ibn Sa'id al-Darimi (d. 280) | sunni |  | 182 | 120 | `naqd_al_imam_abi_said_ala_al_marisi_uthman_al_darimi` |
| **al-Sunna — Ibn Abi 'Asim** | السنة لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | sunni | The Sunna | 1,335 | 1,189 | `al_sunna_ibn_abi_asim` |
| **al-Bida' — Ibn Waddah** | البدع لابن وضاح | Ibn Waddah al-Qurtubi (d. 287) | sunni |  | 288 | 85 | `al_bida_ibn_waddah` |
| **al-Sunna — 'Abd Allah ibn Ahmad** | السنة لعبد الله بن أحمد | 'Abd Allah ibn Ahmad ibn Hanbal (d. 290) | sunni | The Sunna | 1,413 | 401 | `al_sunna_abd_allah_ibn_ahmad` |
| **al-Sunna — Muhammad ibn Nasr al-Marwazi** | السنة للمروزي | Muhammad ibn Nasr al-Marwazi (d. 294) | sunni | The Sunna | 347 | 228 | `al_sunna_muhammad_ibn_nasr_al_marwazi` |
| **al-Qadar — al-Firyabi** | القدر للفريابي | Ja'far ibn Muhammad al-Firyabi (d. 301) | sunni | Decree (qadar) | 406 | 171 | `al_qadar_al_firyabi` |
| **Sifat al-Nifaq wa-Dhamm al-Munafiqin — al-Firyabi** | صفة النفاق وذم المنافقين للفريابي | Ja'far ibn Muhammad al-Firyabi (d. 301) | sunni |  | 110 | 37 | `sifat_al_nifaq_wa_dhamm_al_munafiqin_al_firyabi` |
| **al-Tawhid — Ibn Khuzayma** | التوحيد لابن خزيمة | Ibn Khuzayma (d. 311) | sunni | Tawhid | 601 | 503 | `al_tawhid_ibn_khuzayma` |
| **al-Sunna — Abu Bakr al-Khallal** | السنة لأبي بكر بن الخلال | Abu Bakr al-Khallal (d. 311) | sunni | The Sunna | 1,842 | 493 | `al_sunna_abu_bakr_al_khallal` |
| **al-Shari'a — al-Ajurri** | الشريعة للآجري | al-Ajurri (d. 360) | sunni |  | 2,057 | 1,236 | `al_sharia_al_ajurri` |
| **al-'Azama — Abu al-Shaykh** | العظمة | Abu al-Shaykh al-Isbahani (d. 369) | sunni |  | 1,181 | 362 | `al_azama_abu_al_shaykh` |
| **al-Ru'ya — al-Daraqutni** | الرؤيا للدارقطني | al-Daraqutni (d. 385) | sunni |  | 232 | 184 | `al_ruya_al_daraqutni` |
| **Sharh Madhahib Ahl al-Sunna — Ibn Shahin** | شرح مذاهب أهل السنة لابن شاهين | Ibn Shahin (d. 385) | sunni | The Sunna | 200 | 141 | `sharh_madhahib_ahl_al_sunna_ibn_shahin` |
| **al-Ibana al-Kubra — Ibn Batta** | الإبانة الكبرى لابن بطة | Ibn Batta al-'Ukbari (d. 387) | sunni |  | 1,308 | 771 | `al_ibana_al_kubra_ibn_batta` |
| **al-Iman — Ibn Manda** | الإيمان لابن منده | Ibn Manda (d. 395) | sunni | Faith (iman) | 1,099 | 1,038 | `al_iman_ibn_manda` |
| **al-Tawhid — Ibn Manda** | التوحيد لابن منده | Ibn Manda (d. 395) | sunni | Tawhid | 832 | 772 | `al_tawhid_ibn_manda` |
| **Sharh Usul I'tiqad Ahl al-Sunna wa-l-Jama'a — al-Lalaka'i** | شرح أصول اعتقاد أهل السنة والجماعة للالكائي | al-Lalaka'i (d. 418) | sunni | The Sunna | 2,361 | 934 | `sharh_usul_itiqad_ahl_al_sunna_wa_l_jamaa_al_lalakai` |
| **Karamat Awliya' Allah — al-Lalaka'i** | كرامات أولياء الله عز وجل للالكائي | al-Lalaka'i (d. 418) | sunni |  | 204 | 30 | `karamat_awliya_allah_al_lalakai` |
| **al-Sunan al-Warida fi al-Fitan — al-Dani** | السنن الواردة في الفتن للداني | Abu 'Amr al-Dani (d. 444) | sunni | Trials (fitan) | 726 | 452 | `al_sunan_al_warida_fi_al_fitan_al_dani` |
| **al-I'tiqad ila Sabil al-Rashad — al-Bayhaqi** | الاعتقاد إلى سبيل الرشاد للبيهقي | al-Bayhaqi (d. 458) | sunni |  | 365 | 231 | `al_itiqad_ila_sabil_al_rashad_al_bayhaqi` |
| **al-Asma' wa-l-Sifat — al-Bayhaqi** | الأسماء والصفات للبيهقي | al-Bayhaqi (d. 458) | sunni |  | 1,051 | 691 | `al_asma_wa_l_sifat_al_bayhaqi` |
| **al-Ba'th wa-l-Nushur — al-Bayhaqi** | البعث والنشور للبيهقي | al-Bayhaqi (d. 458) | sunni | The hereafter | 594 | 369 | `al_bath_wa_l_nushur_al_bayhaqi` |
| **al-Qada' wa-l-Qadar — al-Bayhaqi** | القضاء والقدر للبيهقي | al-Bayhaqi (d. 458) | sunni | Decree (qadar) | 575 | 314 | `al_qada_wa_l_qadar_al_bayhaqi` |
| **Ithbat 'Adhab al-Qabr — al-Bayhaqi** | إثبات عذاب القبر وسؤال الملكين | al-Bayhaqi (d. 458) | sunni | The hereafter | 207 | 164 | `ithbat_adhab_al_qabr_al_bayhaqi` |
| **Shu'ab al-Iman — al-Bayhaqi** | شعب الإيمان للبيهقي | al-Bayhaqi (d. 458) | sunni | Faith (iman) | 10,505 | 6,013 | `shuab_al_iman_al_bayhaqi` |
| **Dhamm al-Kalam wa-Ahlih — al-Harawi al-Ansari** | ذم الكلام وأهله لعبد الله الأنصاري | 'Abd Allah al-Ansari al-Harawi (d. 481) | sunni |  | 992 | 346 | `dhamm_al_kalam_wa_ahlih_al_harawi_al_ansari` |
| **Tabyin Kadhib al-Muftari — Ibn 'Asakir** | تبيين كذب المفتري فيما نسب إلى الأشعري | Ibn 'Asakir (d. 571) | sunni |  | 456 | 102 | `tabyin_kadhib_al_muftari_ibn_asakir` |
| **Talbis Iblis — Ibn al-Jawzi** | تلبيس إبليس لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 175 | 120 | `talbis_iblis_ibn_al_jawzi` |
| **al-'Uluw li-l-'Aliyy al-Ghaffar — al-Dhahabi** | العلو للعلي الغفار الذهبي | al-Dhahabi (d. 748) | sunni |  | 367 | 172 | `al_uluw_li_l_aliyy_al_ghaffar_al_dhahabi` |
| **Ahl al-Milal wa-l-Ridda (from al-Jami') — al-Khallal** | أهل الملل والردة من الجامع للخلال | Abu Bakr al-Khallal (d. 311) | sunni |  | 150 | 63 | `ahl_al_milal_wa_l_ridda_from_al_jami_al_khallal` |
| **al-Hujja fi Bayan al-Mahajja — Qiwam al-Sunna, part 2** | الحجة في بيان المحجة وشرح عقيدة أهل السنة 2 | Qiwam al-Sunna Isma'il al-Isbahani (d. 535) | sunni | The Sunna | 552 | 471 | `al_hujja_fi_bayan_al_mahajja_qiwam_al_sunna_part_2` |

### Fiqh · Fıkıh · الفقه

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **al-Manasik — Sa'id ibn Abi 'Aruba** | المناسك لسعيد بن أبي عروبة | Sa'id ibn Abi 'Aruba (d. 156) | sunni | Pilgrimage | 145 | 26 | `al_manasik_said_ibn_abi_aruba` |
| **al-Mudawwana al-Kubra — Malik ibn Anas** | المدونة الكبرى لمالك بن أنس | Malik ibn Anas (d. 179) | sunni |  | 629 | 330 | `al_mudawwana_al_kubra_malik_ibn_anas` |
| **al-Jihad — Ibn al-Mubarak** | الجهاد لابن المبارك | 'Abd Allah ibn al-Mubarak (d. 180) | sunni | Jihad and siyar | 267 | 108 | `al_jihad_ibn_al_mubarak` |
| **al-Athar — Abu Yusuf** | الآثار لأبي يوسف | Abu Yusuf Ya'qub ibn Ibrahim (d. 182) | sunni |  | 1,039 | 205 | `al_athar_abu_yusuf` |
| **al-Athar — Muhammad ibn al-Hasan al-Shaybani** | الآثار لمحمد بن الحسن الشيباني | Muhammad ibn al-Hasan al-Shaybani (d. 182) | sunni |  | 264 | 47 | `al_athar_muhammad_ibn_al_hasan_al_shaybani` |
| **al-Kharaj — Abu Yusuf** | الخراج لأبي يوسف | Abu Yusuf Ya'qub ibn Ibrahim (d. 182) | sunni | Wealth and taxes | 259 | 117 | `al_kharaj_abu_yusuf` |
| **al-Siyar — Abu Ishaq al-Fazari** | السير لأبي إسحاق الفزاري | Abu Ishaq al-Fazari (d. 196) | sunni | Jihad and siyar | 266 | 132 | `al_siyar_abu_ishaq_al_fazari` |
| **al-Kharaj — Yahya ibn Adam** | الخراج ليحيى بن آدم | Yahya ibn Adam (d. 203) | sunni | Wealth and taxes | 556 | 137 | `al_kharaj_yahya_ibn_adam` |
| **al-Umm — al-Shafi'i** | الأم للشافعي | al-Shafi'i (d. 204) | sunni |  | 2,249 | 1,322 | `al_umm_al_shafii` |
| **al-Amwal — Abu 'Ubayd al-Qasim ibn Sallam** | الأموال للقاسم بن سلام | Abu 'Ubayd al-Qasim ibn Sallam (d. 224) | sunni | Wealth and taxes | 1,313 | 386 | `al_amwal_abu_ubayd_al_qasim_ibn_sallam` |
| **al-Tuhur — Abu 'Ubayd al-Qasim ibn Sallam** | الطهور للقاسم بن سلام | Abu 'Ubayd al-Qasim ibn Sallam (d. 224) | sunni |  | 381 | 158 | `al_tuhur_abu_ubayd_al_qasim_ibn_sallam` |
| **al-Qada' — Surayj ibn Yunus** | القضاء لسربج بن يونس البغدادي | Surayj ibn Yunus al-Baghdadi (d. 235) | sunni | History of a city | 101 | 15 | `al_qada_surayj_ibn_yunus` |
| **al-Ashriba — Ahmad ibn Hanbal** | الأشربة لأحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | sunni |  | 181 | 99 | `al_ashriba_ahmad_ibn_hanbal` |
| **al-Amwal — Ibn Zanjawayh** | الأموال لابن زنجويه | Ibn Zanjawayh (d. 251) | sunni | Wealth and taxes | 2,041 | 591 | `al_amwal_ibn_zanjawayh` |
| **al-Qira'a Khalf al-Imam — al-Bukhari** | القراءة خلف الإمام للبخاري | al-Bukhari (d. 256) | sunni |  | 170 | 142 | `al_qiraa_khalf_al_imam_al_bukhari` |
| **Islah al-Mal — Ibn Abi al-Dunya** | إصلاح المال لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 479 | 102 | `islah_al_mal_ibn_abi_al_dunya` |
| **al-Jihad — Ibn Abi 'Asim** | الجهاد لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | sunni | Jihad and siyar | 275 | 259 | `al_jihad_ibn_abi_asim` |
| **al-Diyat — Ibn Abi 'Asim** | الديات لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | sunni |  | 269 | 235 | `al_diyat_ibn_abi_asim` |
| **Mukhtasar Qiyam al-Layl — Muhammad ibn Nasr al-Marwazi** | مختصر قيام الليل للمروزي | Muhammad ibn Nasr al-Marwazi (d. 294) | sunni |  | 342 | 305 | `mukhtasar_qiyam_al_layl_muhammad_ibn_nasr_al_marwazi` |
| **al-Siyam — al-Firyabi** | الصيام للفريابي | Ja'far ibn Muhammad al-Firyabi (d. 301) | sunni | Fasting | 169 | 101 | `al_siyam_al_firyabi` |
| **Ahkam al-'Idayn — al-Firyabi** | أحكام العيدين للفريابي | Ja'far ibn Muhammad al-Firyabi (d. 301) | sunni |  | 172 | 55 | `ahkam_al_idayn_al_firyabi` |
| **Tahdhib al-Athar — al-Tabari** | تهذيب الآثار للطبري | Ibn Jarir al-Tabari (d. 310) | sunni |  | 2,959 | 1,743 | `tahdhib_al_athar_al_tabari` |
| **al-Tarajjul, from the Masa'il of Ahmad — al-Khallal** | الترجل من مسائل الإمام أحمد | Abu Bakr al-Khallal (d. 311) | sunni |  | 225 | 58 | `al_tarajjul_from_the_masail_of_ahmad_al_khallal` |
| **al-Wuquf, from the Masa'il of Ahmad — al-Khallal** | الوقوف من مسائل الإمام أحمد | Abu Bakr al-Khallal (d. 311) | sunni |  | 361 | 23 | `al_wuquf_from_the_masail_of_ahmad_al_khallal` |
| **Sharh al-Sunna — al-Baghawi** | شرح السنة | al-Husayn ibn Mas'ud al-Baghawi (d. 516) | sunni | The Sunna | 4,366 | 4,145 | `sharh_al_sunna_al_baghawi` |
| **al-Awsat fi al-Sunan wa-l-Ijma' wa-l-Ikhtilaf — Ibn al-Mundhir** | الأوسط في السنن والإجماع والاختلاف لابن المنذر | Ibn al-Mundhir (d. 318) | sunni |  | 3,330 | 1,541 | `al_awsat_fi_al_sunan_wa_l_ijma_wa_l_ikhtilaf_ibn_al_mundhir` |
| **al-Iqna' — Ibn al-Mundhir** | الإقناع لابن المنذر | Ibn al-Mundhir (d. 318) | sunni |  | 242 | 234 | `al_iqna_ibn_al_mundhir` |
| **Sharh Ma'ani al-Athar — al-Tahawi** | شرح معاني الآثار للطحاوي | al-Tahawi (d. 321) | sunni |  | 4,937 | 3,477 | `sharh_maani_al_athar_al_tahawi` |
| **Sharh Mushkil al-Athar — al-Tahawi** | مشكل الآثار للطحاوي | al-Tahawi (d. 321) | sunni |  | 5,452 | 4,309 | `sharh_mushkil_al_athar_al_tahawi` |
| **Tathbit al-Imama wa-Tartib al-Khilafa — Abu Nu'aym** | تثبيت الإمامة وترتيب الخلافة لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni |  | 204 | 123 | `tathbit_al_imama_wa_tartib_al_khilafa_abu_nuaym` |
| **al-Muhalla bi-l-Athar — Ibn Hazm** | المحلى بالآثار لابن حزم | Ibn Hazm (d. 456) | sunni |  | 1,732 | 1,414 | `al_muhalla_bi_l_athar_ibn_hazm` |
| **Hajjat al-Wada' — Ibn Hazm** | حجة الوداع لابن حزم | Ibn Hazm (d. 456) | sunni | Pilgrimage | 538 | 476 | `hajjat_al_wada_ibn_hazm` |
| **al-Qira'a Khalf al-Imam — al-Bayhaqi** | القراءة خلف الإمام للبيهقي | al-Bayhaqi (d. 458) | sunni |  | 388 | 226 | `al_qiraa_khalf_al_imam_al_bayhaqi` |
| **Bayan Khata' man Akhta'a 'ala al-Shafi'i — al-Bayhaqi** | بيان خطأ من أخطأ على الشافعي | al-Bayhaqi (d. 458) | sunni |  | 113 | 79 | `bayan_khata_man_akhtaa_ala_al_shafii_al_bayhaqi` |
| **al-Tamhid — Ibn 'Abd al-Barr** | التمهيد لابن عبد البر | Ibn 'Abd al-Barr (d. 463) | sunni |  | 4,798 | 4,235 | `al_tamhid_ibn_abd_al_barr` |
| **al-Tahqiq fi Masa'il al-Khilaf — Ibn al-Jawzi** | التحقيق في مسائل الخلاف لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 2,179 | 2,058 | `al_tahqiq_fi_masail_al_khilaf_ibn_al_jawzi` |
| **Akhbar al-Salat — 'Abd al-Ghani al-Maqdisi** | أخبار الصلاة لعبد الغني المقدسي | 'Abd al-Ghani al-Maqdisi (d. 600) | sunni | Prayer | 141 | 129 | `akhbar_al_salat_abd_al_ghani_al_maqdisi` |
| **al-Ziyadat 'ala Kitab al-Muzani — Ibn Ziyad al-Naysaburi** | الزيادات على كتاب المزني | Abu Bakr ibn Ziyad al-Naysaburi (d. 324) | sunni |  | 524 | 355 | `al_ziyadat_ala_kitab_al_muzani_ibn_ziyad_al_naysaburi` |
| **al-Awsat fi al-Sunan (another part) — Ibn al-Mundhir** | الأوسط في السنن | Ibn al-Mundhir (d. 318) | sunni |  | 269 | 186 | `al_awsat_fi_al_sunan_another_part_ibn_al_mundhir` |
| **al-Istidhkar — Ibn 'Abd al-Barr** | الاستذكار | Ibn 'Abd al-Barr (d. 463) | sunni |  | 1,297 | 943 | `al_istidhkar_ibn_abd_al_barr` |
| **Ahkam al-Qur'an — al-Jassas** | أحكام القرآن للجصاص | al-Jassas (d. 370) | sunni | Rulings | 698 | 513 | `ahkam_al_quran_al_jassas` |
| **al-Nasiha li-l-Ra'i wa-l-Ra'iyya — al-Tabrizi** | النصيحة للراعي والرعية للتبريزي | Abu al-Khayr al-Tabrizi (d. 636) | sunni |  | 100 | 86 | `al_nasiha_li_l_rai_wa_l_raiyya_al_tabrizi` |

### Tafsir · Tefsir · التفسير

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **Tafsir Mujahid** | تفسير مجاهد | Mujahid ibn Jabr (d. 103) | sunni |  | 2,113 | 67 | `tafsir_mujahid` |
| **Tafsir Sufyan al-Thawri** | تفسير سفيان الثوري | Sufyan al-Thawri (d. 161) | sunni |  | 655 | 15 | `tafsir_sufyan_al_thawri` |
| **Ma'ani al-Qur'an — al-Farra'** | معاني القرآن للفراء | al-Farra' (d. 207) | sunni |  | 129 | 16 | `maani_al_quran_al_farra` |
| **Tafsir 'Abd al-Razzaq** | تفسير القرآن لعبد الرزاق الصنعاني | 'Abd al-Razzaq al-San'ani (d. 211) | sunni |  | 3,669 | 406 | `tafsir_abd_al_razzaq` |
| **al-Tafsir from the Sunan of Sa'id ibn Mansur** | التفسير من سنن سعيد بن منصور | Sa'id ibn Mansur (d. 220) | sunni |  | 1,127 | 158 | `al_tafsir_from_the_sunan_of_said_ibn_mansur` |
| **Jami' al-Bayan 'an Ta'wil Ay al-Qur'an — al-Tabari** | جامع البيان عن تأويل آي القرآن | Ibn Jarir al-Tabari (d. 310) | sunni |  | 35,751 | 3,180 | `jami_al_bayan_an_tawil_ay_al_quran_al_tabari` |
| **Tafsir Ibn Abi Hatim** | تفسير ابن أبي حاتم | Ibn Abi Hatim al-Razi (d. 327) | sunni |  | 17,203 | 1,281 | `tafsir_ibn_abi_hatim` |
| **Tafsir al-Qur'an al-'Aziz — Ibn Abi Zamanin** | تفسير القرآن العزيز | Ibn Abi Zamanin (d. 399) | sunni |  | 288 | 187 | `tafsir_al_quran_al_aziz_ibn_abi_zamanin` |
| **Ma'alim al-Tanzil — al-Baghawi** | معالم التنزيل تفسير البغوي | al-Husayn ibn Mas'ud al-Baghawi (d. 516) | sunni |  | 1,429 | 1,322 | `maalim_al_tanzil_al_baghawi` |
| **Tafsir Ibn al-Mundhir** | تفسير القرآن لابن المنذر | Ibn al-Mundhir (d. 318) | sunni |  | 641 | 181 | `tafsir_ibn_al_mundhir` |
| **al-Jami' fi Tafsir al-Qur'an — Ibn Wahb** | الجامع في تفسير القرآن | 'Abd Allah ibn Wahb (d. 197) | sunni |  | 335 | 102 | `al_jami_fi_tafsir_al_quran_ibn_wahb` |
| **al-Wasit fi Tafsir al-Qur'an al-Majid — al-Wahidi** | الوسيط في تفسير القرآن المجيد | al-Wahidi (d. 468) | sunni |  | 1,206 | 973 | `al_wasit_fi_tafsir_al_quran_al_majid_al_wahidi` |
| **Tafsir Yahya ibn Sallam** | تفسير يحيى بن سلام | Yahya ibn Sallam (d. 240) | sunni |  | 601 | 369 | `tafsir_yahya_ibn_sallam` |

### Sciences of the Qur'an · Kur'ân ilimleri · علوم القرآن

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **al-Nasikh wa-l-Mansukh — Abu 'Ubayd al-Qasim ibn Sallam** | الناسخ والمنسوخ للقاسم بن سلام | Abu 'Ubayd al-Qasim ibn Sallam (d. 224) | sunni | Abrogating and abrogated | 440 | 89 | `al_nasikh_wa_l_mansukh_abu_ubayd_al_qasim_ibn_sallam` |
| **Qira'at al-Nabi — al-Duri** | قراءة النبي للدوري | Hafs ibn 'Umar al-Duri (d. 246) | sunni |  | 129 | 120 | `qiraat_al_nabi_al_duri` |
| **al-Masahif — Ibn Abi Dawud** | المصاحف لابن أبي داود | Ibn Abi Dawud al-Sijistani (d. 316) | sunni |  | 725 | 110 | `al_masahif_ibn_abi_dawud` |
| **Ahkam al-Qur'an — al-Tahawi** | أحكام القرآن الكريم للطحاوي | al-Tahawi (d. 321) | sunni | Rulings | 1,610 | 985 | `ahkam_al_quran_al_tahawi` |
| **al-Nasikh wa-l-Mansukh — al-Nahhas** | الناسخ والمنسوخ للنحاس | Abu Ja'far al-Nahhas (d. 338) | sunni | Abrogating and abrogated | 499 | 183 | `al_nasikh_wa_l_mansukh_al_nahhas` |
| **Asbab al-Nuzul — al-Wahidi** | أسباب النزول الواحدي | al-Wahidi (d. 468) | sunni | Occasions of revelation | 397 | 251 | `asbab_al_nuzul_al_wahidi` |
| **Nawasikh al-Qur'an — Ibn al-Jawzi** | نواسخ القرآن لابن الجوزي | Ibn al-Jawzi (d. 598) | sunni | Abrogating and abrogated | 322 | 30 | `nawasikh_al_quran_ibn_al_jawzi` |

### Sira and Shama'il · Siyer ve şemâil · السيرة والشمائل

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **al-Dhurriyya al-Tahira — al-Dulabi** | الذرية الطاهرة النبوية | Abu Bishr al-Dulabi (d. 310) | sunni |  | 232 | 153 | `al_dhurriyya_al_tahira_al_dulabi` |
| **Akhlaq al-Nabi — Abu al-Shaykh** | أخلاق النبي لأبي الشيخ الأصبهاني | Abu al-Shaykh al-Isbahani (d. 369) | sunni | History of a city, Shama'il | 838 | 832 | `akhlaq_al_nabi_abu_al_shaykh` |
| **Dala'il al-Nubuwwa — Abu Nu'aym** | دلائل النبوة لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | Proofs of prophethood | 581 | 484 | `dalail_al_nubuwwa_abu_nuaym` |
| **Dala'il al-Nubuwwa — al-Bayhaqi** | دلائل النبوة للبيهقي | al-Bayhaqi (d. 458) | sunni | Proofs of prophethood | 3,288 | 2,595 | `dalail_al_nubuwwa_al_bayhaqi` |
| **Dala'il al-Nubuwwa — Qiwam al-Sunna** | دلائل النبوة لقوام السنة | Qiwam al-Sunna Isma'il al-Isbahani (d. 535) | sunni | Proofs of prophethood, The Sunna | 303 | 269 | `dalail_al_nubuwwa_qiwam_al_sunna` |
| **'Uyun al-Athar — Ibn Sayyid al-Nas** | عيون الأثر | Ibn Sayyid al-Nas (d. 734) | sunni |  | 101 | 91 | `uyun_al_athar_ibn_sayyid_al_nas` |
| **al-Anwar fi Shama'il al-Nabi al-Mukhtar — al-Baghawi** | الأنوار في شمائل النبي المختار | al-Husayn ibn Mas'ud al-Baghawi (d. 516) | sunni | Shama'il | 1,268 | 1,263 | `al_anwar_fi_shamail_al_nabi_al_mukhtar_al_baghawi` |

### History and lives · Târih ve terâcim · التراجم والتواريخ

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **Hilyat al-Awliya' — Abu Nu'aym** | حلية الأولياء لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | Zuhd | 16,017 | 4,667 | `hilyat_al_awliya_abu_nuaym` |
| **Akhbar Makka — al-Azraqi** | أخبار مكة للأزرقي | Abu al-Walid al-Azraqi (d. 223) | sunni | History of a city | 1,009 | 286 | `akhbar_makka_al_azraqi` |
| **al-Tabaqat al-Kubra — Ibn Sa'd** | الطبقات الكبرى لابن سعد | Ibn Sa'd (d. 230) | sunni | Tabaqat | 11,171 | 4,170 | `al_tabaqat_al_kubra_ibn_sad` |
| **Tarikh Khalifa ibn Khayyat** | تاريخ خليفة بن خياط | Khalifa ibn Khayyat (d. 240) | sunni |  | 546 | 67 | `tarikh_khalifa_ibn_khayyat` |
| **al-'Ilal wa-Ma'rifat al-Rijal — Ahmad ibn Hanbal** | الجامع في العلل ومعرفة الرجال لأحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | sunni | Hidden defects ('ilal) | 641 | 401 | `al_ilal_wa_marifat_al_rijal_ahmad_ibn_hanbal` |
| **al-Tarikh al-Kabir — al-Bukhari** | التاريخ الكبير للبخاري | al-Bukhari (d. 256) | sunni |  | 1,079 | 879 | `al_tarikh_al_kabir_al_bukhari` |
| **Tarikh al-Madina — Ibn Shabba** | تاريخ المدينة لابن شبة | Ibn Shabba al-Numayri (d. 262) | sunni | History of a city | 2,226 | 865 | `tarikh_al_madina_ibn_shabba` |
| **Akhbar Makka — al-Fakihi** | أخبار مكة للفاكهي | al-Fakihi (d. 275) | sunni | History of a city | 2,925 | 858 | `akhbar_makka_al_fakihi` |
| **Masa'il Ahmad, related by Abu Dawud** | مسائل أحمد لأبي داود السجستاني | Abu Dawud al-Sijistani (d. 275) | sunni |  | 165 | 99 | `masail_ahmad_related_by_abu_dawud` |
| **al-Ma'rifa wa-l-Tarikh — Ya'qub ibn Sufyan** | المعرفة والتاريخ ليعقوب بن سفيان | Ya'qub ibn Sufyan al-Fasawi (d. 277) | sunni |  | 1,579 | 953 | `al_marifa_wa_l_tarikh_yaqub_ibn_sufyan` |
| **Ansab al-Ashraf — al-Baladhuri** | أنساب الأشراف للبلاذري | al-Baladhuri (d. 279) | sunni |  | 2,807 | 957 | `ansab_al_ashraf_al_baladhuri` |
| **Futuh al-Buldan — al-Baladhuri** | البلدان وفتوحها وأحكامها للبلاذري | al-Baladhuri (d. 279) | sunni |  | 663 | 137 | `futuh_al_buldan_al_baladhuri` |
| **Tarikh Abi Zur'a al-Dimashqi** | تاريخ أبي زرعة الدمشقي | Abu Zur'a al-Dimashqi (d. 281) | sunni | History of a city | 2,101 | 115 | `tarikh_abi_zura_al_dimashqi` |
| **al-Ahad wa-l-Mathani — Ibn Abi 'Asim** | الآحاد والمثاني لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | sunni | The Companions | 3,123 | 2,439 | `al_ahad_wa_l_mathani_ibn_abi_asim` |
| **Tarikh Wasit — Aslam ibn Sahl** | تاريخ واسط لأسلم بن سهل الرزاز | Aslam ibn Sahl al-Razzaz (d. 292) | sunni | History of a city | 790 | 378 | `tarikh_wasit_aslam_ibn_sahl` |
| **Tarikh al-Tabari** | تاريخ الطبري | Ibn Jarir al-Tabari (d. 310) | sunni |  | 1,624 | 691 | `tarikh_al_tabari` |
| **al-Kuna wa-l-Asma' — al-Dulabi** | الكني والأسماء للدولابي | Abu Bishr al-Dulabi (d. 310) | sunni |  | 3,350 | 1,086 | `al_kuna_wa_l_asma_al_dulabi` |
| **Adab al-Shafi'i wa-Manaqibuh — Ibn Abi Hatim** | آداب الشافعي ومناقبه | Ibn Abi Hatim al-Razi (d. 327) | sunni |  | 371 | 16 | `adab_al_shafii_wa_manaqibuh_ibn_abi_hatim` |
| **al-Wulat wa-l-Qudat — al-Kindi** | كتاب الولاة وكتاب القضاة للكندي | Muhammad ibn Yusuf al-Kindi (d. 350) | sunni |  | 480 | 3 | `al_wulat_wa_l_qudat_al_kindi` |
| **al-Thiqat — Ibn Hibban** | الثقات لابن حبان | Ibn Hibban (d. 354) | sunni | Narrators (rijal) | 753 | 389 | `al_thiqat_ibn_hibban` |
| **al-Aghani — Abu al-Faraj al-Isfahani** | الأغاني لأبي الفرج الأصفهاني | Abu al-Faraj al-Isfahani (d. 360) | sunni |  | 454 | 188 | `al_aghani_abu_al_faraj_al_isfahani` |
| **Tarikh Darayya — al-Khawlani** | تاريخ داريا ومن نزل بها من الصحابة والتابعين للخولاني | 'Abd al-Jabbar al-Khawlani (d. 365) | sunni | The Companions, History of a city | 158 | 40 | `tarikh_darayya_al_khawlani` |
| **Tabaqat al-Muhaddithin bi-Isbahan — Abu al-Shaykh** | طبقات المحدثين بأصبهان والواردين عليها | Abu al-Shaykh al-Isbahani (d. 369) | sunni | History of a city, Tabaqat | 1,296 | 948 | `tabaqat_al_muhaddithin_bi_isbahan_abu_al_shaykh` |
| **Tarikh Jurjan — al-Sahmi** | تاريخ جرجان للسهمي | Hamza ibn Yusuf al-Sahmi (d. 345) | sunni | History of a city | 787 | 586 | `tarikh_jurjan_al_sahmi` |
| **Akhbar Isbahan — Abu Nu'aym** | أخبار أصبهان لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | History of a city | 2,673 | 2,426 | `akhbar_isbahan_abu_nuaym` |
| **Ma'rifat al-Sahaba — Abu Nu'aym** | معرفة الصحابة لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | The Companions | 7,556 | 5,470 | `marifat_al_sahaba_abu_nuaym` |
| **al-Irshad fi Ma'rifat 'Ulama' al-Hadith — al-Khalili** | الإرشاد في معرفة علماء الحديث لأبي يعلى الخليلي | Abu Ya'la al-Khalili (d. 446) | sunni |  | 265 | 236 | `al_irshad_fi_marifat_ulama_al_hadith_al_khalili` |
| **al-Isti'ab fi Ma'rifat al-Ashab — Ibn 'Abd al-Barr** | الاستيعاب في معرفة الأصحاب لابن عبد البر | Ibn 'Abd al-Barr (d. 463) | sunni | The Companions | 397 | 260 | `al_istiab_fi_marifat_al_ashab_ibn_abd_al_barr` |
| **al-Asma' al-Mubhama — al-Khatib** | الأسماء المبهمة والأنباء المحكمة | al-Khatib al-Baghdadi (d. 463) | sunni | Unnamed people (mubhamat) | 628 | 537 | `al_asma_al_mubhama_al_khatib` |
| **Tarikh Baghdad — al-Khatib** | تاريخ بغداد للخطيب البغدادي | al-Khatib al-Baghdadi (d. 463) | sunni | History of a city | 4,857 | 4,394 | `tarikh_baghdad_al_khatib` |
| **Siyar al-Salaf al-Salihin — Qiwam al-Sunna** | سير السلف الصالحين لإسماعيل بن محمد الأصبهاني | Qiwam al-Sunna Isma'il al-Isbahani (d. 535) | sunni | History of a city | 124 | 92 | `siyar_al_salaf_al_salihin_qiwam_al_sunna` |
| **Tarikh Dimashq — Ibn 'Asakir** | تاريخ دمشق لابن عساكر | Ibn 'Asakir (d. 571) | sunni | History of a city | 75,295 | 17,898 | `tarikh_dimashq_ibn_asakir` |
| **al-Muntazam — Ibn al-Jawzi** | المنتظم في تاريخ الأمم لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 1,113 | 576 | `al_muntazam_ibn_al_jawzi` |
| **al-Tadwin fi Akhbar Qazwin — al-Rafi'i** | التدوين في أخبار قزوين للرافعي | 'Abd al-Karim al-Rafi'i (d. 623) | sunni | History of a city | 1,654 | 1,543 | `al_tadwin_fi_akhbar_qazwin_al_rafii` |
| **Tarikh al-Islam — al-Dhahabi** | تاريخ الإسلام الذهبي | al-Dhahabi (d. 748) | sunni |  | 422 | 272 | `tarikh_al_islam_al_dhahabi` |
| **Manaqib al-Imam Abi Hanifa wa-Sahibayh — al-Dhahabi** | مناقب الإمام أبي حنيفة وصاحبيه | al-Dhahabi (d. 748) | sunni |  | 217 | 5 | `manaqib_al_imam_abi_hanifa_wa_sahibayh_al_dhahabi` |
| **Tarikh Ibn Abi Khaythama** | تاريخ ابن أبي خيثمة | Ibn Abi Khaythama (d. 279) | sunni |  | 933 | 669 | `tarikh_ibn_abi_khaythama` |
| **Tabaqat al-Hanabila — Ibn Abi Ya'la** | طبقات الحنابلة | Ibn Abi Ya'la al-Hanbali (d. 526) | sunni | Tabaqat | 159 | 130 | `tabaqat_al_hanabila_ibn_abi_yala` |
| **Dhayl Tarikh Baghdad — Ibn al-Najjar** | ذيل تاريخ بغداد لابن النجار | Ibn al-Najjar (d. 643) | sunni | History of a city | 1,035 | 386 | `dhayl_tarikh_baghdad_ibn_al_najjar` |
| **al-Jarh wa-l-Ta'dil — Ibn Abi Hatim** | الجرح والتعديل | Ibn Abi Hatim al-Razi (d. 327) | sunni | Narrators (rijal) | 112 | 77 | `al_jarh_wa_l_tadil_ibn_abi_hatim` |
| **al-Fasl li-l-Wasl al-Mudraj fi al-Naql — al-Khatib** | الفصل للوصل المدرج في النقل | al-Khatib al-Baghdadi (d. 463) | sunni |  | 917 | 896 | `al_fasl_li_l_wasl_al_mudraj_fi_al_naql_al_khatib` |
| **Tabaqat al-Shafi'iyya al-Kubra — al-Subki** | طبقات الشافعية الكبرى | Taj al-Din al-Subki (d. 771) | sunni | Tabaqat | 426 | 282 | `tabaqat_al_shafiiyya_al_kubra_al_subki` |
| **Tahdhib al-Kamal — al-Mizzi** | تهذيب الكمال للمزي | al-Mizzi (d. 742) | sunni | Narrators (rijal) | 4,060 | 2,825 | `tahdhib_al_kamal_al_mizzi` |
| **al-Tarikh al-Awsat — al-Bukhari** | التاريخ الأوسط | al-Bukhari (d. 256) | sunni |  | 480 | 229 | `al_tarikh_al_awsat_al_bukhari` |
| **al-Mihan — Abu al-'Arab** | كتاب المحن | Abu al-'Arab al-Qayrawani (d. 333) | sunni |  | 135 | 68 | `al_mihan_abu_al_arab` |
| **Fada'il al-Sahaba — Ahmad ibn Hanbal** | فضائل الصحابة لأحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | sunni | The Companions | 1,691 | 1,143 | `fadail_al_sahaba_ahmad_ibn_hanbal` |
| **Fada'il 'Uthman ibn 'Affan — 'Abd Allah ibn Ahmad** | فضائل عثمان بن عفان لعبد الله بن أحمد | 'Abd Allah ibn Ahmad ibn Hanbal (d. 290) | sunni | The Companions | 187 | 116 | `fadail_uthman_ibn_affan_abd_allah_ibn_ahmad` |
| **Fada'il al-Khulafa' al-Rashidin — Abu Nu'aym** | فضائل الخلفاء الراشدين لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | The Companions | 243 | 197 | `fadail_al_khulafa_al_rashidin_abu_nuaym` |
| **Ma'rifat al-Sahaba — Ibn Manda** | معرفة الصحابة | Ibn Manda (d. 395) | sunni | The Companions | 731 | 600 | `marifat_al_sahaba_ibn_manda` |

### Zuhd and akhlaq · Zühd ve ahlâk · الزهد والأخلاق

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **al-Zuhd wa-l-Raqa'iq — Ibn al-Mubarak** | الزهد والرقائق لابن المبارك | 'Abd Allah ibn al-Mubarak (d. 180) | sunni |  | 1,602 | 528 | `al_zuhd_wa_l_raqaiq_ibn_al_mubarak` |
| **al-Zuhd — al-Mu'afa ibn 'Imran** | الزهد للمعافى بن عمران الموصلي | al-Mu'afa ibn 'Imran al-Mawsili (d. 185) | sunni |  | 263 | 126 | `al_zuhd_al_muafa_ibn_imran` |
| **al-Du'a' — Muhammad ibn Fudayl** | الدعاء لمحمد بن فضيل الضبي | Muhammad ibn Fudayl al-Dabbi (d. 195) | sunni | Supplication | 167 | 71 | `al_dua_muhammad_ibn_fudayl` |
| **al-Zuhd — Waki' ibn al-Jarrah** | الزهد لوكيع بن الجراح | Waki' ibn al-Jarrah (d. 197) | sunni |  | 531 | 196 | `al_zuhd_waki_ibn_al_jarrah` |
| **al-Zuhd — Asad ibn Musa** | الزهد لأسد بن موسى | Asad ibn Musa (d. 212) | sunni |  | 103 | 46 | `al_zuhd_asad_ibn_musa` |
| **Fada'il al-Salat — al-Fadl ibn Dukayn** | فضائل الصلاة للفضل بن دكين | al-Fadl ibn Dukayn (d. 218) | sunni | Prayer | 298 | 66 | `fadail_al_salat_al_fadl_ibn_dukayn` |
| **Fada'il al-Qur'an — Abu 'Ubayd al-Qasim ibn Sallam** | فضائل القرآن للقاسم بن سلام | Abu 'Ubayd al-Qasim ibn Sallam (d. 224) | sunni | Virtues of the Qur'an | 769 | 206 | `fadail_al_quran_abu_ubayd_al_qasim_ibn_sallam` |
| **al-Zuhd — Nu'aym ibn Hammad** | الزهد لنعيم بن حماد | Nu'aym ibn Hammad (d. 228) | sunni |  | 444 | 118 | `al_zuhd_nuaym_ibn_hammad` |
| **al-'Ilm — Abu Khaythama** | العلم لزهير بن حرب | Abu Khaythama Zuhayr ibn Harb (d. 234) | sunni | Knowledge | 169 | 18 | `al_ilm_abu_khaythama` |
| **al-Zuhd — Ahmad ibn Hanbal** | الزهد لأحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | sunni |  | 897 | 338 | `al_zuhd_ahmad_ibn_hanbal` |
| **al-Zuhd — Hannad ibn al-Sari** | الزهد لهناد بن السري | Hannad ibn al-Sari (d. 243) | sunni |  | 1,444 | 629 | `al_zuhd_hannad_ibn_al_sari` |
| **al-Birr wa-l-Sila — al-Husayn al-Marwazi** | البر والصلة للمروزي | al-Husayn ibn Harb al-Marwazi (d. 246) | sunni | Adab | 332 | 188 | `al_birr_wa_l_sila_al_husayn_al_marwazi` |
| **al-Zuhd — Abu Hatim al-Razi** | الزهد لأبي حاتم الرازي | Abu Hatim al-Razi (d. 275) | sunni |  | 107 | 14 | `al_zuhd_abu_hatim_al_razi` |
| **al-Zuhd — Abu Dawud** | الزهد لأبي داود | Abu Dawud al-Sijistani (d. 275) | sunni |  | 357 | 22 | `al_zuhd_abu_dawud` |
| **al-Amr bi-l-Ma'ruf wa-l-Nahy 'an al-Munkar — Ibn Abi al-Dunya** | الأمر بالمعروف والنهي عن المنكر لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 123 | 48 | `al_amr_bi_l_maruf_wa_l_nahy_an_al_munkar_ibn_abi_al_dunya` |
| **al-Ahwal — Ibn Abi al-Dunya** | الأهوال لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni | The hereafter | 262 | 99 | `al_ahwal_ibn_abi_al_dunya` |
| **al-Awliya' — Ibn Abi al-Dunya** | الأولياء لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 119 | 37 | `al_awliya_ibn_abi_al_dunya` |
| **al-Ikhwan — Ibn Abi al-Dunya** | الإخوان لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 226 | 65 | `al_ikhwan_ibn_abi_al_dunya` |
| **al-Ju' — Ibn Abi al-Dunya** | الجوع لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 321 | 53 | `al_ju_ibn_abi_al_dunya` |
| **al-Zuhd — Ibn Abi al-Dunya** | الزهد لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 565 | 77 | `al_zuhd_ibn_abi_al_dunya` |
| **al-Shukr li-llah — Ibn Abi al-Dunya** | الشكر لله لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 202 | 47 | `al_shukr_li_llah_ibn_abi_al_dunya` |
| **al-Faraj ba'd al-Shidda — Ibn Abi al-Dunya** | الفرج بعد الشدة لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 113 | 30 | `al_faraj_bad_al_shidda_ibn_abi_al_dunya` |
| **al-Marad wa-l-Kaffarat — Ibn Abi al-Dunya** | المرض والكفارات لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 263 | 166 | `al_marad_wa_l_kaffarat_ibn_abi_al_dunya` |
| **al-Manamat — Ibn Abi al-Dunya** | المنامات لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 347 | 10 | `al_manamat_ibn_abi_al_dunya` |
| **al-'Iyal — Ibn Abi al-Dunya** | العيال | Ibn Abi al-Dunya (d. 281) | sunni |  | 668 | 326 | `al_iyal_ibn_abi_al_dunya` |
| **al-Hamm wa-l-Huzn — Ibn Abi al-Dunya** | الهم والحزن لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 179 | 8 | `al_hamm_wa_l_huzn_ibn_abi_al_dunya` |
| **Husn al-Zann bi-llah — Ibn Abi al-Dunya** | حسن الظن بالله لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 152 | 53 | `husn_al_zann_bi_llah_ibn_abi_al_dunya` |
| **Dhamm al-Malahi — Ibn Abi al-Dunya** | ذم الملاهي لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 174 | 48 | `dhamm_al_malahi_ibn_abi_al_dunya` |
| **Mujabu al-Da'wa — Ibn Abi al-Dunya** | مجابو الدعوة لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 121 | 7 | `mujabu_al_dawa_ibn_abi_al_dunya` |
| **al-Ishraf fi Manazil al-Ashraf — Ibn Abi al-Dunya** | الإشراف في منازل الأشراف | Ibn Abi al-Dunya (d. 281) | sunni |  | 517 | 53 | `al_ishraf_fi_manazil_al_ashraf_ibn_abi_al_dunya` |
| **al-Tahajjud wa-Qiyam al-Layl — Ibn Abi al-Dunya** | التهجد وقيام الليل لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 516 | 110 | `al_tahajjud_wa_qiyam_al_layl_ibn_abi_al_dunya` |
| **al-Tawba — Ibn Abi al-Dunya** | التوبة لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 201 | 38 | `al_tawba_ibn_abi_al_dunya` |
| **al-Hilm — Ibn Abi al-Dunya** | الحلم لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 124 | 20 | `al_hilm_ibn_abi_al_dunya` |
| **al-Riqqa wa-l-Buka' — Ibn Abi al-Dunya** | الرقة والبكاء لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 425 | 21 | `al_riqqa_wa_l_buka_ibn_abi_al_dunya` |
| **al-Sabr wa-l-Thawab 'alayh — Ibn Abi al-Dunya** | الصبر والثواب عليه | Ibn Abi al-Dunya (d. 281) | sunni |  | 198 | 33 | `al_sabr_wa_l_thawab_alayh_ibn_abi_al_dunya` |
| **al-Samt wa-Adab al-Lisan — Ibn Abi al-Dunya** | الصمت وآداب اللسان | Ibn Abi al-Dunya (d. 281) | sunni |  | 760 | 250 | `al_samt_wa_adab_al_lisan_ibn_abi_al_dunya` |
| **al-'Aql wa-Fadluh — Ibn Abi al-Dunya** | العقل وفضله لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 106 | 15 | `al_aql_wa_fadluh_ibn_abi_al_dunya` |
| **al-'Uqubat — Ibn Abi al-Dunya** | العقوبات لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 359 | 69 | `al_uqubat_ibn_abi_al_dunya` |
| **al-Mutamannin — Ibn Abi al-Dunya** | المتمنين لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 166 | 18 | `al_mutamannin_ibn_abi_al_dunya` |
| **al-Muhtadarin — Ibn Abi al-Dunya** | المحتضرين لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 360 | 24 | `al_muhtadarin_ibn_abi_al_dunya` |
| **al-Matar wa-l-Ra'd wa-l-Barq — Ibn Abi al-Dunya** | المطر والرعد والبرق لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 179 | 53 | `al_matar_wa_l_rad_wa_l_barq_ibn_abi_al_dunya` |
| **Dhamm al-Ghiba wa-l-Namima — Ibn Abi al-Dunya** | ذم الغيبة والنميمة لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 161 | 73 | `dhamm_al_ghiba_wa_l_namima_ibn_abi_al_dunya` |
| **Sifat al-Janna — Ibn Abi al-Dunya** | صفة الجنة لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni | The hereafter | 356 | 137 | `sifat_al_janna_ibn_abi_al_dunya` |
| **Sifat al-Nar — Ibn Abi al-Dunya** | صفة النار لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni | The hereafter | 257 | 61 | `sifat_al_nar_ibn_abi_al_dunya` |
| **Qasr al-Amal — Ibn Abi al-Dunya** | قصر الأمل لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 343 | 66 | `qasr_al_amal_ibn_abi_al_dunya` |
| **Qada' al-Hawa'ij — Ibn Abi al-Dunya** | قضاء الحوائج لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 115 | 65 | `qada_al_hawaij_ibn_abi_al_dunya` |
| **Muhasabat al-Nafs — Ibn Abi al-Dunya** | محاسبة النفس لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 150 | 6 | `muhasabat_al_nafs_ibn_abi_al_dunya` |
| **Mudarat al-Nas — Ibn Abi al-Dunya** | مداراة الناس لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 176 | 88 | `mudarat_al_nas_ibn_abi_al_dunya` |
| **Hawatif al-Jinan — Ibn Abi al-Dunya** | هواتف الجنان لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 175 | 21 | `hawatif_al_jinan_ibn_abi_al_dunya` |
| **al-Zuhd — Ibn Abi 'Asim** | الزهد لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | sunni |  | 270 | 185 | `al_zuhd_ibn_abi_asim` |
| **al-Fitan — Nu'aym ibn Hammad** | الفتن لنعيم بن حماد | Nu'aym ibn Hammad (d. 228) | sunni | Trials (fitan) | 1,987 | 549 | `al_fitan_nuaym_ibn_hammad` |
| **Fada'il al-Qur'an — Ibn al-Durays** | فضائل القرآن لابن الضريس | Ibn al-Durays (d. 294) | sunni | Virtues of the Qur'an | 297 | 114 | `fadail_al_quran_ibn_al_durays` |
| **Ta'zim Qadr al-Salat — Muhammad ibn Nasr al-Marwazi** | تعظيم قدر الصلاة للمروزي | Muhammad ibn Nasr al-Marwazi (d. 294) | sunni | Prayer | 943 | 558 | `tazim_qadr_al_salat_muhammad_ibn_nasr_al_marwazi` |
| **Fada'il al-Qur'an — al-Firyabi** | فضائل القرآن للفريابي | Ja'far ibn Muhammad al-Firyabi (d. 301) | sunni | Virtues of the Qur'an | 178 | 103 | `fadail_al_quran_al_firyabi` |
| **al-Amr bi-l-Ma'ruf wa-l-Nahy 'an al-Munkar — al-Khallal** | الأمر بالمعروف والنهي عن المنكر للخلال | Abu Bakr al-Khallal (d. 311) | sunni |  | 253 | 27 | `al_amr_bi_l_maruf_wa_l_nahy_an_al_munkar_al_khallal` |
| **al-Hathth 'ala al-Tijara wa-l-Sina'a — al-Khallal** | الحث على التجارة والصناعة للخلال | Abu Bakr al-Khallal (d. 311) | sunni |  | 128 | 18 | `al_hathth_ala_al_tijara_wa_l_sinaa_al_khallal` |
| **Akhbar wa-Hikayat — al-Ghassani** | أخبار وحكايات للغساني | Muhammad ibn al-Fayd al-Ghassani (d. 315) | sunni |  | 101 | 18 | `akhbar_wa_hikayat_al_ghassani` |
| **I'tilal al-Qulub — al-Khara'iti** | اعتلال القلوب للخرائطي | al-Khara'iti (d. 327) | sunni |  | 806 | 201 | `itilal_al_qulub_al_kharaiti` |
| **Shukr Allah 'ala Ni'amih — al-Khara'iti** | شكر الله على نعمه للخرائطي | al-Khara'iti (d. 327) | sunni |  | 103 | 58 | `shukr_allah_ala_niamih_al_kharaiti` |
| **al-Mujalasa wa-Jawahir al-'Ilm — al-Dinawari** | المجالسة وجواهر العلم للدينوري | Abu Bakr al-Dinawari (d. 333) | sunni | Knowledge | 3,783 | 500 | `al_mujalasa_wa_jawahir_al_ilm_al_dinawari` |
| **al-Zuhd wa-Sifat al-Zahidin — Ibn al-A'rabi** | الزهد وصفة الزاهدين لابن الأعرابي | Ibn al-A'rabi (d. 340) | sunni |  | 120 | 38 | `al_zuhd_wa_sifat_al_zahidin_ibn_al_arabi` |
| **Akhlaq al-'Ulama' — al-Ajurri** | أخلاق العلماء للآجري | al-Ajurri (d. 360) | sunni | Knowledge | 106 | 44 | `akhlaq_al_ulama_al_ajurri` |
| **al-Du'a' — al-Tabarani** | الدعاء للطبراني | al-Tabarani (d. 360) | sunni | Supplication | 2,131 | 1,852 | `al_dua_al_tabarani` |
| **'Amal al-Yawm wa-l-Layla — Ibn al-Sunni** | عمل اليوم والليلة لابن السني | Ibn al-Sunni (d. 364) | sunni | Supplication | 767 | 751 | `amal_al_yawm_wa_l_layla_ibn_al_sunni` |
| **al-Tawbikh wa-l-Tanbih — Abu al-Shaykh** | التوبيخ والتنبيه | Abu al-Shaykh al-Isbahani (d. 369) | sunni |  | 235 | 147 | `al_tawbikh_wa_l_tanbih_abu_al_shaykh` |
| **Tanbih al-Ghafilin — Abu al-Layth al-Samarqandi** | تنبيه الغافلين بأحاديث سيد الأنبياء والمرسلين لسمرقندي | Abu al-Layth al-Samarqandi (d. 373) | sunni |  | 419 | 297 | `tanbih_al_ghafilin_abu_al_layth_al_samarqandi` |
| **Bahr al-Fawa'id (Ma'ani al-Akhyar) — al-Kalabadhi** | بحر الفوائد المسمى بمعاني الأخيار للكلاباذي | al-Kalabadhi (d. 384) | sunni |  | 351 | 325 | `bahr_al_fawaid_maani_al_akhyar_al_kalabadhi` |
| **al-Targhib fi Fada'il al-A'mal — Ibn Shahin** | الترغيب في فضائل الأعمال لابن شاهين | Ibn Shahin (d. 385) | sunni |  | 585 | 554 | `al_targhib_fi_fadail_al_amal_ibn_shahin` |
| **al-'Uzla — al-Khattabi** | العزلة للخطابي | al-Khattabi (d. 388) | sunni |  | 249 | 47 | `al_uzla_al_khattabi` |
| **al-Jalis al-Salih al-Kafi — al-Mu'afa ibn Zakariyya** | الجليس الصالح الكافي والأنيس الناصح الشافي المعافى بن زكريا | al-Mu'afa ibn Zakariyya (d. 390) | sunni |  | 949 | 184 | `al_jalis_al_salih_al_kafi_al_muafa_ibn_zakariyya` |
| **Sifat al-Janna — Abu Nu'aym** | صفة الجنة لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni | The hereafter | 483 | 332 | `sifat_al_janna_abu_nuaym` |
| **Fada'il al-Qur'an wa-Tilawatih — Abu al-Fadl al-Razi** | فضائل القرآن وتلاوته للرازي | Abu al-Fadl al-Razi (d. 454) | sunni | Virtues of the Qur'an | 122 | 100 | `fadail_al_quran_wa_tilawatih_abu_al_fadl_al_razi` |
| **al-Da'awat al-Kabir — al-Bayhaqi** | الدعوات الكبير للبيهقي | al-Bayhaqi (d. 458) | sunni | Supplication | 501 | 482 | `al_daawat_al_kabir_al_bayhaqi` |
| **al-Zuhd al-Kabir — al-Bayhaqi** | الزهد الكبير للبيهقي | al-Bayhaqi (d. 458) | sunni |  | 989 | 168 | `al_zuhd_al_kabir_al_bayhaqi` |
| **Fada'il al-Awqat — al-Bayhaqi** | فضائل الأوقات للبيهقي | al-Bayhaqi (d. 458) | sunni |  | 289 | 223 | `fadail_al_awqat_al_bayhaqi` |
| **Jami' Bayan al-'Ilm wa-Fadlih — Ibn 'Abd al-Barr** | جامع بيان العلم وفضله لابن عبد البر | Ibn 'Abd al-Barr (d. 463) | sunni | Knowledge | 1,462 | 377 | `jami_bayan_al_ilm_wa_fadlih_ibn_abd_al_barr` |
| **Iqtida' al-'Ilm al-'Amal — al-Khatib** | اقتضاء العلم العمل للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni | Knowledge | 199 | 34 | `iqtida_al_ilm_al_amal_al_khatib` |
| **al-Zuhd wa-l-Raqa'iq — al-Khatib** | الزهد والرقائق للخطيب البغدادي | al-Khatib al-Baghdadi (d. 463) | sunni | History of a city | 119 | 5 | `al_zuhd_wa_l_raqaiq_al_khatib` |
| **al-Faqih wa-l-Mutafaqqih — al-Khatib** | الفقيه والمتفقه للخطيب | al-Khatib al-Baghdadi (d. 463) | sunni |  | 676 | 464 | `al_faqih_wa_l_mutafaqqih_al_khatib` |
| **al-Birr wa-l-Sila — Ibn al-Jawzi** | البر والصلة لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni | Adab | 349 | 310 | `al_birr_wa_l_sila_ibn_al_jawzi` |
| **al-Thabat 'ind al-Mamat — Ibn al-Jawzi** | الثبات عند الممات لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 182 | 53 | `al_thabat_ind_al_mamat_ibn_al_jawzi` |
| **Dhamm al-Hawa — Ibn al-Jawzi** | ذم الهوى لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 603 | 169 | `dhamm_al_hawa_ibn_al_jawzi` |
| **Muthir al-Gharam al-Sakin — Ibn al-Jawzi** | مثير الغرام الساكن إلى أشرف الأماكن لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 320 | 139 | `muthir_al_gharam_al_sakin_ibn_al_jawzi` |
| **al-Targhib fi al-Du'a' — 'Abd al-Ghani al-Maqdisi** | الترغيب في الدعاء والحث عليه لعبد الغني المقدسي | 'Abd al-Ghani al-Maqdisi (d. 600) | sunni | Supplication | 120 | 101 | `al_targhib_fi_al_dua_abd_al_ghani_al_maqdisi` |
| **Sifat al-Nifaq wa-Na't al-Munafiqin — Abu Nu'aym** | صفة النفاق ونعت المنافقين لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | sunni |  | 160 | 124 | `sifat_al_nifaq_wa_nat_al_munafiqin_abu_nuaym` |
| **Rawdat al-'Uqala' — Ibn Hibban** | روضة العقلاء لابن حبان | Ibn Hibban (d. 354) | sunni |  | 125 | 54 | `rawdat_al_uqala_ibn_hibban` |
| **al-Tabsira — Ibn al-Jawzi** | التبصرة لابن الجوزي | Ibn al-Jawzi (d. 597) | sunni |  | 259 | 233 | `al_tabsira_ibn_al_jawzi` |
| **al-Adab — Ibn Abi Shayba** | الأدب لابن أبي شيبة | Ibn Abi Shayba (d. 235) | sunni | Adab | 420 | 183 | `al_adab_ibn_abi_shayba` |
| **al-Wara' — Ahmad ibn Hanbal (riwayat al-Marwazi)** | الورع لأحمد رواية المروزي | Ahmad ibn Hanbal (d. 241) | sunni |  | 639 | 106 | `al_wara_ahmad_ibn_hanbal_riwayat_al_marwazi` |
| **al-Wara' — Ibn Abi al-Dunya** | الورع لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 233 | 39 | `al_wara_ibn_abi_al_dunya` |
| **Makarim al-Akhlaq — Ibn Abi al-Dunya** | مكارم الأخلاق لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni | Adab | 481 | 198 | `makarim_al_akhlaq_ibn_abi_al_dunya` |
| **Istina' al-Ma'ruf — Ibn Abi al-Dunya** | اصطناع المعروف | Ibn Abi al-Dunya (d. 281) | sunni |  | 179 | 88 | `istina_al_maruf_ibn_abi_al_dunya` |
| **al-Tawadu' wa-l-Khumul — Ibn Abi al-Dunya** | التواضع والخمول لابن أبي الدنيا | Ibn Abi al-Dunya (d. 281) | sunni |  | 253 | 89 | `al_tawadu_wa_l_khumul_ibn_abi_al_dunya` |
| **al-Muruwwa — Ibn al-Marzuban** | المروءة لابن المرزبان | Muhammad ibn Khalaf ibn al-Marzuban (d. 309) | sunni |  | 124 | 12 | `al_muruwwa_ibn_al_marzuban` |
| **Masawi' al-Akhlaq — al-Khara'iti** | مساوئ الأخلاق للخرائطي | al-Khara'iti (d. 327) | sunni | Adab | 814 | 564 | `masawi_al_akhlaq_al_kharaiti` |
| **Makarim al-Akhlaq — al-Khara'iti** | مكارم الأخلاق للخرائطي | al-Khara'iti (d. 327) | sunni | Adab | 1,059 | 696 | `makarim_al_akhlaq_al_kharaiti` |
| **Makarim al-Akhlaq — al-Tabarani** | مكارم الأخلاق للطبراني | al-Tabarani (d. 360) | sunni | Adab | 236 | 208 | `makarim_al_akhlaq_al_tabarani` |
| **Adab al-Suhba — Abu 'Abd al-Rahman al-Sulami** | آداب الصحبة للسلمي | Abu 'Abd al-Rahman al-Sulami (d. 412) | sunni |  | 142 | 42 | `adab_al_suhba_abu_abd_al_rahman_al_sulami` |
| **al-Adab — al-Bayhaqi** | الآداب للبيهقي | al-Bayhaqi (d. 458) | sunni | Adab | 853 | 825 | `al_adab_al_bayhaqi` |
| **al-Bukhala' — al-Khatib** | البخلاء للخطيب البغدادي | al-Khatib al-Baghdadi (d. 463) | sunni | History of a city | 307 | 59 | `al_bukhala_al_khatib` |
| **al-Tatfil — al-Khatib** | التطفيل للخطيب البغدادي | al-Khatib al-Baghdadi (d. 463) | sunni | History of a city | 193 | 36 | `al_tatfil_al_khatib` |

### Language and letters · Dil ve edebiyat · الأدب واللغة

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **Amali al-Zajjaji** | أمالي الزجاج | 'Abd al-Rahman ibn Ishaq al-Zajjaji (d. 340) | sunni |  | 225 | 13 | `amali_al_zajjaji` |

### Hadith of the other roads · Diğer yolların hadisleri · أحاديث المذاهب الأخرى

| Work | | Compiler | Road | Tags | Reports | Marfu' | Import id |
|---|---|---|---|---|--:|--:|---|
| **Musnad Zayd ibn 'Ali** | مسند زيد | Zayd ibn 'Ali (d. 122) | zaydi | Zaydi | 687 | 257 | `musnad_zayd_ibn_ali` |
| **Musnad al-Rabi' ibn Habib** | مسند الربيع بن حبيب | al-Rabi' ibn Habib (d. 103) | ibadi | Ibadi | 890 | 827 | `musnad_al_rabi_ibn_habib` |
| **al-Amali al-Khamisiyya — al-Shajari** | الأمالي الخميسية للشجري | Yahya ibn al-Husayn al-Shajari al-Jurjani (d. 499) | zaydi | Zaydi | 2,229 | 1,906 | `al_amali_al_khamisiyya_al_shajari` |

---

## 📦 Raw books, ready data and their sizes

isnady-data keeps two things apart: the **raw books**, which are this repository, and the **ready data** made from them, which is too big for git and lives in the [Releases](https://github.com/bayramkotan/isnady-data/releases) and on isnady.net.

| | What | Where | Made by |
|---|---|---|---|
| **Raw books** | each book as it came from its source, in isnady's format: `book.json` (numbers, chapters, references, grades, whose word) and one file per language | `hadith/`, `quran/`, `sahifa/`, `sira/`, `tabaqat/`, `rijal/` here, and the works' `usul/`, `aqida/`, `fiqh/`, `tafsir/`, `ulum-al-quran/`, `tarikh/`, `zuhd/`, `adab/` | `tools/build_data_repo.py` of isnady |
| **IDs** | the isnady ID of every hadith, append-only | `ids/` here | `tools/isnady_ids.py` |
| **Saved computations** | statistics and models already worked out | `derived/` here | isnady |
| **Ready database** | one isnady database of every book, its chains read, its narrators identified, its takhrij matched | `isnady-db-<date>.zip` in the Release of its date; `database.json` here describes it | `tools/publish_database.py` |
| **Packs** | the same database cut into parts — the narrators, each book, each translation, the takhrij, the counts, the IDs — for the phone and for taking one book at a time | `pack-*.zip` in the same Release, `packs.json` here, and isnady.net/data/ | `tools/publish_database.py` |

### Raw books here

| Kind | Books | Size |
|---|--:|--:|
| hadith | 166 | 592 MB |
| rijal | 5 | 4.9 MB |
| quran | 1 | 78 MB |
| sahifa | 10 | 0.1 MB |
| sira | 8 | 17 MB |
| tabaqat | 4 | 44 MB |
| adab | 1 | 0.3 MB |
| usul | 28 | 23 MB |
| aqida | 34 | 46 MB |
| fiqh | 42 | 58 MB |
| tafsir | 13 | 54 MB |
| ulum-al-quran | 7 | 5.9 MB |
| tarikh | 49 | 209 MB |
| zuhd | 101 | 49 MB |
| **all** | **469** | **1,180 MB** |

### The ready data of 2026-12-21

| File | Size | Holds |
|---|--:|---|
| `isnady-db-2026-12-21.zip` | 944 MB | 163 books, 392,593 hadith, 648,957 texts, 17,930 narrators |
| `pack-*.zip` | 252 MB | 242 packs |

Unzipped, the ready database is about three times its zip.

**Within GitHub's limits.** No file here comes near the 100 MB GitHub allows for one file (a book's largest file is some 10 MB), and the repository stays under the size GitHub recommends; the ready database and the packs are Release files, each well under GitHub's 2 GB a file. isnady.net mirrors the Release, so the apps can take the data from either.

---

## 📗 Sunni hadith collections

Folder: `hadith/sunni/`. The six books, the Muwatta and the Forties in Arabic and up to eight translations, with the grades of al-Albani, Shu'ayb al-Arna'ut, Zubair 'Ali Za'i and others where they graded them; Musnad Ahmad and Sunan al-Darimi in fully voweled Arabic; five more books in Arabic and English, by chapter; al-Hakim's al-Mustadrak in Arabic, with his own word on each hadith as its grade; and the books after them in Arabic, from hadith-kg (Ibn Hibban, al-Nasa'i's Kubra, al-Daraqutni, the musnads, al-Tabarani's Awsat and Saghir, the mu'jams, ajza' and amali), each hadith with its page in the printed edition.

| Book | | Compiler | Genre | Hadith | Languages | Import id |
|---|---|---|---|--:|---|---|
| **Sahih al-Bukhari** | صحيح البخاري | al-Bukhari (d. 256) | Sahih | 7,590 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian, Tamil | `sahih_al_bukhari` |
| **Sahih Muslim** | صحيح مسلم | Muslim (d. 261) | Sahih | 7,564 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian, Tamil | `sahih_muslim` |
| **Sunan Abi Dawud** | سنن أبي داود | Abu Dawud (d. 275) | Sunan | 5,274 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French, Russian | `sunan_abi_dawud` |
| **Jami' al-Tirmidhi** | جامع الترمذي | al-Tirmidhi (d. 279) | Jami' | 3,998 | Arabic, English, Turkish, Urdu, Indonesian, Bengali | `jami_al_tirmidhi` |
| **Sunan al-Nasa'i** | سنن النسائي | al-Nasa'i (d. 303) | Sunan | 5,765 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `sunan_al_nasai` |
| **Sunan Ibn Majah** | سنن ابن ماجه | Ibn Maja (d. 273) | Sunan | 4,343 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `sunan_ibn_majah` |
| **Muwatta Malik** | موطأ مالك | Malik (d. 179) | Muwatta' | 1,927 | Arabic, English, Turkish, Urdu, Indonesian, Bengali, French | `muwatta_malik_ibn_anas` |
| **Forty Hadith of al-Nawawi** | الأربعون النووية | al-Nawawi (d. 676) | Arba'un (forty) | 42 | Arabic, English, Turkish, Bengali, French | `al_arbain_al_nawawiyya` |
| **Forty Hadith Qudsi** | الأربعون القدسية | — | Arba'un (forty) | 40 | Arabic, English, French | `al_arbain_al_qudsiyya` |
| **Forty Hadith of Shah Waliullah Dehlawi** | أربعون الدهلوي | Shah Waliullah (d. 1176) | Arba'un (forty) | 40 | Arabic, English, French | `al_arbain_shah_waliullah_al_dehlawi` |
| **Musnad Ahmad ibn Hanbal** | مسند أحمد بن حنبل | Ahmad ibn Hanbal (d. 241) | Musnad | 26,363 | Arabic | `musnad_ahmad_ibn_hanbal` |
| **Sunan al-Darimi** | سنن الدارمي | al-Darimi (d. 255) | Sunan | 3,367 | Arabic | `sunan_al_darimi` |
| **Riyad al-Salihin** | رياض الصالحين | al-Nawawi (d. 676) | Selection (muntakhab) | 1,896 | Arabic, English | `riyad_al_salihin_al_nawawi` |
| **al-Shama'il al-Muhammadiyya** | الشمائل المحمدية | al-Tirmidhi (d. 279) | Book on one subject | 402 | Arabic, English | `al_shamail_al_muhammadiyya_al_tirmidhi` |
| **Bulugh al-Maram** | بلوغ المرام | Ibn Hajar (d. 852) | Ahkam (hadith of the rulings) | 1,767 | Arabic, English | `bulugh_al_maram_ibn_hajar_al_asqalani` |
| **al-Adab al-Mufrad** | الأدب المفرد | al-Bukhari (d. 256) | Book on one subject | 1,326 | Arabic, English | `al_adab_al_mufrad_al_bukhari` |
| **Mishkat al-Masabih** | مشكاة المصابيح | al-Khatib al-Tabrizi (d. 741) | Selection (muntakhab) | 4,428 | Arabic, English | `mishkat_al_masabih_al_khatib_al_tabrizi` |
| **al-Mustadrak 'ala al-Sahihayn** | المستدرك على الصحيحين | al-Hakim al-Naysaburi (d. 405) | Mustadrak | 8,855 | Arabic | `al_mustadrak_ala_al_sahihayn_al_hakim` |
| **al-Sunan al-Kubra — al-Bayhaqi** | السنن الكبرى | al-Bayhaqi (d. 458) | Sunan | 22,008 | Arabic | `al_sunan_al_kubra_al_bayhaqi` |
| **al-Musannaf — Ibn Abi Shayba** | المصنف | Abu Bakr Ibn Abi Shayba (d. 235) | Musannaf | 37,862 | Arabic | `al_musannaf_ibn_abi_shayba` |
| **al-Musannaf — 'Abd al-Razzaq** | المصنف | 'Abd al-Razzaq al-San'ani (d. 211) | Musannaf | 21,056 | Arabic | `al_musannaf_abd_al_razzaq` |
| **Sahih Ibn Khuzayma** | صحيح ابن خزيمة | Ibn Khuzayma (d. 311) | Sahih | 3,069 | Arabic | `sahih_ibn_khuzayma` |
| **al-Mu'jam al-Kabir — al-Tabarani** | المعجم الكبير | al-Tabarani (d. 360) | Mu'jam | 22,051 | Arabic | `al_mujam_al_kabir_al_tabarani` |
| **Sahih Ibn Hibban** | صحيح ابن حبان | Ibn Hibban (d. 354) | Sahih | 7,651 | Arabic | `sahih_ibn_hibban` |
| **Mustakhraj Abi 'Awana** | مستخرج أبي عوانة | Abu 'Awana al-Isfarayini (d. 316) | Mustakhraj | 6,926 | Arabic | `mustakhraj_abi_awana` |
| **al-Musnad al-Mustakhraj 'ala Sahih Muslim — Abu Nu'aym** | المسند المستخرج على صحيح مسلم لأبي نعيم | Abu Nu'aym al-Isbahani (d. 430) | Mustakhraj | 3,242 | Arabic | `al_musnad_al_mustakhraj_ala_sahih_muslim_abu_nuaym` |
| **al-Ahadith al-Mukhtara — al-Diya' al-Maqdisi** | الأحاديث المختارة | al-Diya' al-Maqdisi (d. 643) | Sahih | 4,511 | Arabic | `al_ahadith_al_mukhtara_al_diya_al_maqdisi` |
| **Mukhtasar al-Ahkam (Mustakhraj 'ala Jami' al-Tirmidhi) — al-Tusi** | مختصر الأحكام المستخرج على جامع الترمذي | Abu 'Ali al-Tusi (d. 312) | Mustakhraj | 1,560 | Arabic | `mukhtasar_al_ahkam_mustakhraj_ala_jami_al_tirmidhi_al_tusi` |
| **al-Sunan al-Kubra — al-Nasa'i** | السنن الكبرى للنسائي | al-Nasa'i (d. 303) | Sunan | 11,385 | Arabic | `al_sunan_al_kubra_al_nasai` |
| **Sunan Sa'id ibn Mansur** | سنن سعيد بن منصور | Sa'id ibn Mansur (d. 220) | Sunan | 2,817 | Arabic | `sunan_said_ibn_mansur` |
| **al-Muntaqa — Ibn al-Jarud** | المنتقى من السنن المسندة | Ibn al-Jarud al-Naysaburi (d. 307) | Sunan | 1,100 | Arabic | `al_muntaqa_ibn_al_jarud` |
| **Sunan al-Daraqutni** | سنن الدارقطني | al-Daraqutni (d. 385) | Sunan | 4,263 | Arabic | `sunan_al_daraqutni` |
| **al-Sunan al-Saghir — al-Bayhaqi** | السنن الصغير للبيهقي | al-Bayhaqi (d. 458) | Sunan | 1,996 | Arabic | `al_sunan_al_saghir_al_bayhaqi` |
| **al-Madkhal ila al-Sunan al-Kubra — al-Bayhaqi** | المدخل إلى السنن الكبرى للبيهقي | al-Bayhaqi (d. 458) | Sunan | 699 | Arabic | `al_madkhal_ila_al_sunan_al_kubra_al_bayhaqi` |
| **Ma'rifat al-Sunan wa-l-Athar — al-Bayhaqi** | معرفة السنن والآثار للبيهقي | al-Bayhaqi (d. 458) | Sunan | 5,307 | Arabic | `marifat_al_sunan_wa_l_athar_al_bayhaqi` |
| **al-Muwatta' — riwayat Muhammad ibn al-Hasan al-Shaybani** | موطأ مالك برواية محمد بن الحسن الشيباني | Malik ibn Anas (d. 179) | Muwatta' | 884 | Arabic | `al_muwatta_riwayat_muhammad_ibn_al_hasan_al_shaybani` |
| **al-Muwatta' — riwayat Abi Mus'ab al-Zuhri** | موطأ مالك برواية أبي مصعب الزهري | Malik ibn Anas (d. 179) | Muwatta' | 1,421 | Arabic | `al_muwatta_riwayat_abi_musab_al_zuhri` |
| **al-Muwatta' — 'Abd Allah ibn Wahb** | موطأ عبد الله بن وهب | 'Abd Allah ibn Wahb (d. 197) | Muwatta' | 463 | Arabic | `al_muwatta_abd_allah_ibn_wahb` |
| **al-Sunan al-Ma'thura — al-Shafi'i (riwayat al-Muzani)** | السنن المأثورة رواية المزني | al-Shafi'i (d. 204) | Sunan | 623 | Arabic | `al_sunan_al_mathura_al_shafii_riwayat_al_muzani` |
| **Musnad Abi Dawud al-Tayalisi** | مسند أبي داود الطيالسي | Abu Dawud al-Tayalisi (d. 204) | Musnad | 2,881 | Arabic | `musnad_abi_dawud_al_tayalisi` |
| **Musnad Ishaq ibn Rahawayh** | مسند إسحاق بن راهويه | Ishaq ibn Rahawayh (d. 238) | Musnad | 2,175 | Arabic | `musnad_ishaq_ibn_rahawayh` |
| **Musnad al-Humaydi** | مسند الحميدي | 'Abd Allah ibn al-Zubayr al-Humaydi (d. 219) | Musnad | 1,242 | Arabic | `musnad_al_humaydi` |
| **Musnad Ibn al-Ja'd** | مسند ابن الجعد | 'Ali ibn al-Ja'd al-Jawhari (d. 230) | Musnad | 3,056 | Arabic | `musnad_ibn_al_jad` |
| **Musnad al-Shafi'i** | مسند الشافعي | al-Shafi'i (d. 204) | Musnad | 1,666 | Arabic | `musnad_al_shafii` |
| **Musnad Ibn Abi Shayba** | مسند ابن أبي شيبة | Ibn Abi Shayba (d. 235) | Musnad | 1,001 | Arabic | `musnad_ibn_abi_shayba` |
| **al-Bahr al-Zakhkhar (Musnad al-Bazzar)** | البحر الزخار بمسند البزار | Abu Bakr al-Bazzar (d. 292) | Musnad | 3,476 | Arabic | `al_bahr_al_zakhkhar_musnad_al_bazzar` |
| **al-Bahr al-Zakhkhar (Musnad al-Bazzar), volumes 10-13** | البحر الزخار بمسند البزار 10-13 | Abu Bakr al-Bazzar (d. 292) | Musnad | 2,857 | Arabic | `al_bahr_al_zakhkhar_musnad_al_bazzar_volumes_10_13` |
| **Musnad Abi Ya'la al-Mawsili** | مسند أبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | Musnad | 7,502 | Arabic | `musnad_abi_yala_al_mawsili` |
| **Musnad al-Ruyani** | مسند الروياني | Muhammad ibn Harun al-Ruyani (d. 307) | Musnad | 1,550 | Arabic | `musnad_al_ruyani` |
| **al-Musnad — al-Haytham ibn Kulayb al-Shashi** | المسند للشاشي | al-Haytham ibn Kulayb al-Shashi (d. 335) | Musnad | 1,464 | Arabic | `al_musnad_al_haytham_ibn_kulayb_al_shashi` |
| **al-Matalib al-'Aliya — Ibn Hajar** | المطالب العالية بزوائد المسانيد الثمانية لابن حجر | Ibn Hajar al-'Asqalani (d. 852) | Zawa'id | 4,782 | Arabic | `al_matalib_al_aliya_ibn_hajar` |
| **Ithaf al-Khiyara al-Mahara — al-Busiri** | إتحاف الخيرة المهرة بزوائد المسانيد العشرة | al-Busiri (d. 840) | Zawa'id | 6,209 | Arabic | `ithaf_al_khiyara_al_mahara_al_busiri` |
| **Bughyat al-Bahith 'an Zawa'id Musnad al-Harith — al-Haythami** | بغية الباحث عن زوائد مسند الحارث | Nur al-Din al-Haythami (d. 807) | Zawa'id | 1,138 | Arabic | `bughyat_al_bahith_an_zawaid_musnad_al_harith_al_haythami` |
| **Musnad al-Sarraj** | مسند السراج | Muhammad ibn Ishaq al-Sarraj (d. 313) | Musnad | 1,493 | Arabic | `musnad_al_sarraj` |
| **Musnad 'A'isha — Ibn Abi Dawud** | مسند عائشة لابن أبي داود | Ibn Abi Dawud al-Sijistani (d. 316) | Musnad | 103 | Arabic | `musnad_aisha_ibn_abi_dawud` |
| **Musnad al-Shamiyyin — al-Tabarani** | مسند الشاميين للطبراني | al-Tabarani (d. 360) | Musnad | 3,574 | Arabic | `musnad_al_shamiyyin_al_tabarani` |
| **Musnad al-Muwatta' — al-Jawhari** | مسند الموطأ للجوهري | al-Hasan ibn 'Ali al-Jawhari (d. 381) | Musnad | 697 | Arabic | `musnad_al_muwatta_al_jawhari` |
| **Musnad Abi Hanifa (riwayat al-Haskafi)** | مسند أبي حنيفة رواية الحصكفي | Abu Hanifa (d. 150) | Musnad | 512 | Arabic | `musnad_abi_hanifa_riwayat_al_haskafi` |
| **Musnad al-Shihab — al-Quda'i** | مسند الشهاب | al-Shihab al-Quda'i (d. 454) | Musnad | 1,381 | Arabic | `musnad_al_shihab_al_qudai` |
| **Musnad 'Abd Allah ibn al-Mubarak** | مسند عبد الله بن المبارك | 'Abd Allah ibn al-Mubarak (d. 180) | Musnad | 273 | Arabic | `musnad_abd_allah_ibn_al_mubarak` |
| **Musnad Abi Hanifa (riwayat Abi Nu'aym)** | مسند أبي حنيفة رواية أبي نعيم | Abu Hanifa (d. 150) | Musnad | 368 | Arabic | `musnad_abi_hanifa_riwayat_abi_nuaym` |
| **Musnad Sa'd ibn Abi Waqqas — al-Dawraqi** | مسند سعد بن أبي وقاص للدورقي | Ahmad ibn Ibrahim al-Dawraqi (d. 246) | Musnad | 120 | Arabic | `musnad_sad_ibn_abi_waqqas_al_dawraqi` |
| **Musnad 'Abd ibn Humayd** | مسند عبد بن حميد | 'Abd ibn Humayd (d. 249) | Musnad | 1,603 | Arabic | `musnad_abd_ibn_humayd` |
| **Musnad 'Abd Allah ibn 'Umar — Abu Umayya al-Tarsusi** | مسند عبد الله بن عمر للطرسوسي | Abu Umayya al-Tarsusi (d. 273) | Musnad | 97 | Arabic | `musnad_abd_allah_ibn_umar_abu_umayya_al_tarsusi` |
| **Musnad Abi Bakr al-Siddiq — al-Marwazi** | مسند أبي بكر الصديق للمروزي | Ahmad ibn 'Ali al-Marwazi (d. 292) | Musnad | 136 | Arabic | `musnad_abi_bakr_al_siddiq_al_marwazi` |
| **Musnad al-Shafi'i (tartib Sanjar)** | مسند الإمام الشافعي ( ترتيب سنجر) | al-Amir Sanjar (d. 745) | Musnad | 1,108 | Arabic | `musnad_al_shafii_tartib_sanjar` |
| **al-Maqsad al-'Ali fi Zawa'id Abi Ya'la — al-Haythami** | المقصد العلي في زوائد أبي يعلى الموصلي جزء | Nur al-Din al-Haythami (d. 807) | Zawa'id | 1,801 | Arabic | `al_maqsad_al_ali_fi_zawaid_abi_yala_al_haythami` |
| **Kashf al-Astar 'an Zawa'id al-Bazzar — al-Haythami** | كشف الأستار | Nur al-Din al-Haythami (d. 807) | Zawa'id | 3,454 | Arabic | `kashf_al_astar_an_zawaid_al_bazzar_al_haythami` |
| **Musnad 'Uqba ibn 'Amir — Ibn Qutlubugha** | مسند عقبة بن عامر | Qasim ibn Qutlubugha (d. 879) | Musnad | 256 | Arabic | `musnad_uqba_ibn_amir_ibn_qutlubugha` |
| **al-Jami' — Ma'mar ibn Rashid** | الجامع لمعمر بن راشد | Ma'mar ibn Rashid (d. 154) | Jami' | 1,645 | Arabic | `al_jami_mamar_ibn_rashid` |
| **al-Jami' fi al-Hadith — Ibn Wahb** | الجامع في الحديث لابن وهب | 'Abd Allah ibn Wahb (d. 197) | Jami' | 693 | Arabic | `al_jami_fi_al_hadith_ibn_wahb` |
| **al-Mu'jam al-Saghir — al-Tabarani** | المعجم الصغير للطبراني | al-Tabarani (d. 360) | Mu'jam | 1,195 | Arabic | `al_mujam_al_saghir_al_tabarani` |
| **al-Mu'jam al-Awsat — al-Tabarani** | المعجم الأوسط للطبراني | al-Tabarani (d. 360) | Mu'jam | 9,721 | Arabic | `al_mujam_al_awsat_al_tabarani` |
| **Mashyakhat Ibn Tahman** | مشيخة ابن طهمان | Ibrahim ibn Tahman (d. 163) | Mashyakha | 206 | Arabic | `mashyakhat_ibn_tahman` |
| **Mu'jam Abi Ya'la** | معجم أبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | Mu'jam | 331 | Arabic | `mujam_abi_yala` |
| **Mu'jam Ibn al-A'rabi** | معجم ابن الأعرابي | Ibn al-A'rabi (d. 340) | Mu'jam | 2,420 | Arabic | `mujam_ibn_al_arabi` |
| **Mu'jam al-Sahaba — Ibn Qani'** | معجم الصحابة لابن قانع | Ibn Qani' al-Baghdadi (d. 351) | Mu'jam | 1,975 | Arabic | `mujam_al_sahaba_ibn_qani` |
| **Mu'jam Asami Shuyukh Abi Bakr al-Isma'ili** | معجم أسامي شيوخ أبي بكر الإسماعيلي | Abu Bakr al-Isma'ili (d. 371) | Mu'jam | 419 | Arabic | `mujam_asami_shuyukh_abi_bakr_al_ismaili` |
| **Mu'jam Ibn al-Muqri'** | معجم ابن المقرئ | Abu Bakr ibn al-Muqri' (d. 381) | Mu'jam | 1,354 | Arabic | `mujam_ibn_al_muqri` |
| **Mu'jam al-Shuyukh — Ibn Jumay' al-Saydawi** | معجم الشيوخ لابن جميع الصيداوي | Ibn Jumay' al-Saydawi (d. 402) | Mu'jam | 389 | Arabic | `mujam_al_shuyukh_ibn_jumay_al_saydawi` |
| **al-'Umda min al-Fawa'id (Mashyakhat Shuhda)** | العمدة من الفوائد والآثار الصحاح في مشيخة شهدة | Shuhda bint Ahmad al-Dinawari (d. 574) | Mashyakha | 111 | Arabic | `al_umda_min_al_fawaid_mashyakhat_shuhda` |
| **Mashyakhat Muhammad al-Razi Ibn al-Hattab — al-Silafi** | مشيخة محمد الرازي ابن الحطاب | Abu Tahir al-Silafi (d. 576) | Mashyakha | 112 | Arabic | `mashyakhat_muhammad_al_razi_ibn_al_hattab_al_silafi` |
| **Mu'jam al-Safar — al-Silafi** | معجم السفر للسلفي | Abu Tahir al-Silafi (d. 576) | Mu'jam | 249 | Arabic | `mujam_al_safar_al_silafi` |
| **al-Mu'jam al-Mukhtass bi-l-Muhaddithin — al-Dhahabi** | المعجم المختص بالمحدثين الذهبي | al-Dhahabi (d. 748) | Mu'jam | 112 | Arabic | `al_mujam_al_mukhtass_bi_l_muhaddithin_al_dhahabi` |
| **al-Muntakhab min Mu'jam Shuyukh Ibn al-Sam'ani** | المنتخب من معجم شيوخ ابن السمعاني | Ibn al-Sam'ani (d. 562) | Mu'jam | 169 | Arabic | `al_muntakhab_min_mujam_shuyukh_ibn_al_samani` |
| **Mu'jam Ashab al-Qadi Abi 'Ali al-Sadafi — Ibn al-Abbar** | معجم أصحاب القاضي أبي علي الصدفي | Ibn al-Abbar al-Quda'i (d. 658) | Mu'jam | 181 | Arabic | `mujam_ashab_al_qadi_abi_ali_al_sadafi_ibn_al_abbar` |
| **Mashyakhat Ibn Jama'a** | مشيخة ابن جماعة | Ibn Jama'a (d. 739) | Mashyakha | 271 | Arabic | `mashyakhat_ibn_jamaa` |
| **Mashyakhat Ibn al-Bukhari** | مشيخة ابن البخاري | Ahmad ibn Muhammad al-Zahiri (d. 696) | Mashyakha | 858 | Arabic | `mashyakhat_ibn_al_bukhari` |
| **Mu'jam al-Shuyukh al-Kabir — al-Dhahabi** | معجم الشيوخ الكبير للذهبي | al-Dhahabi (d. 748) | Mu'jam | 797 | Arabic | `mujam_al_shuyukh_al_kabir_al_dhahabi` |
| **Mu'jam al-Shuyukh — Taj al-Din al-Subki** | معجم الشيوخ لتاج الدين السبكي | Taj al-Din al-Subki (d. 771) | Mu'jam | 446 | Arabic | `mujam_al_shuyukh_taj_al_din_al_subki` |
| **Hadith Isma'il ibn Ja'far** | حديث إسماعيل بن جعفر | Isma'il ibn Ja'far (d. 180) | Juz' | 472 | Arabic | `hadith_ismail_ibn_jafar` |
| **Juz' Abi al-Jahm** | جزء أبي جهم البغدادي | Abu al-Jahm al-Baghdadi (d. 228) | Juz' | 111 | Arabic | `juz_abi_al_jahm` |
| **Hadith Yahya ibn Ma'in (riwayat al-Marwazi)** | حديث يحيى بن معين رواية أبي بكر المروزي | Yahya ibn Ma'in (d. 233) | Juz' | 205 | Arabic | `hadith_yahya_ibn_main_riwayat_al_marwazi` |
| **Juz' Luwayn al-Missisi** | جزء من حديث لوين المصيصي | Muhammad ibn Sulayman Luwayn (d. 246) | Juz' | 121 | Arabic | `juz_luwayn_al_missisi` |
| **Hadith Hisham ibn 'Ammar** | حديث هشام بن عمار | Hisham ibn 'Ammar (d. 245) | Juz' | 144 | Arabic | `hadith_hisham_ibn_ammar` |
| **Juz' Hanbal ibn Ishaq** | جزء حنبل بن إسحاق | Hanbal ibn Ishaq (d. 273) | Juz' | 102 | Arabic | `juz_hanbal_ibn_ishaq` |
| **al-Awa'il — Ibn Abi 'Asim** | الأوائل لابن أبي عاصم | Ibn Abi 'Asim (d. 287) | Juz' | 190 | Arabic | `al_awail_ibn_abi_asim` |
| **al-Mafarid 'an Rasul Allah — Abu Ya'la** | المفاريد عن رسول الله صلى الله عليه وسلم لأبي يعلى الموصلي | Abu Ya'la al-Mawsili (d. 307) | Juz' | 114 | Arabic | `al_mafarid_an_rasul_allah_abu_yala` |
| **Fawa'id Ibn al-Bakhtari (juz' 11)** | الجزء الحادي عشر من فوائد ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | Fawa'id | 166 | Arabic | `fawaid_ibn_al_bakhtari_juz_11` |
| **Hadith Ibn al-Bakhtari (juz' 4)** | الجزء الرابع من حديث ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | Juz' | 240 | Arabic | `hadith_ibn_al_bakhtari_juz_4` |
| **Six Majalis of the Amali of Ibn al-Bakhtari** | جزء فيه ستة مجالس من أمالي ابن البختري | Abu Ja'far ibn al-Bakhtari (d. 339) | Amali | 132 | Arabic | `six_majalis_of_the_amali_of_ibn_al_bakhtari` |
| **Fawa'id Abi Muhammad al-Fakihi** | فوائد أبي محمد الفاكهي | al-Fakihi (d. 353) | Fawa'id | 282 | Arabic | `fawaid_abi_muhammad_al_fakihi` |
| **al-Ghaylaniyyat — Abu Bakr al-Shafi'i** | الفوائد الشهير بالغيلانيات لأبي بكر الشافعي | Abu Bakr al-Shafi'i (d. 354) | Fawa'id | 1,108 | Arabic | `al_ghaylaniyyat_abu_bakr_al_shafii` |
| **Turuq Hadith Man Kadhaba 'Alayya — al-Tabarani** | طرق حديث من كذب علي متعمدا للطبراني | al-Tabarani (d. 360) | Juz' | 177 | Arabic | `turuq_hadith_man_kadhaba_alayya_al_tabarani` |
| **Juz' al-Alf Dinar — al-Qati'i** | جزء الألف دينار للقطيعي | Abu Bakr al-Qati'i (d. 368) | Juz' | 317 | Arabic | `juz_al_alf_dinar_al_qatii` |
| **Juz' ma rawahu Abu al-Zubayr 'an ghayr Jabir — Abu al-Shaykh** | جزء ما رواه أبي الزبير عن غير جابر | Abu al-Shaykh al-Isbahani (d. 369) | Juz' | 128 | Arabic | `juz_ma_rawahu_abu_al_zubayr_an_ghayr_jabir_abu_al_shaykh` |
| **Fawa'id Ibn Hayyan — Abu al-Shaykh** | فوائد ابن حيان | Abu al-Shaykh al-Isbahani (d. 369) | Fawa'id | 137 | Arabic | `fawaid_ibn_hayyan_abu_al_shaykh` |
| **Ghara'ib Malik ibn Anas — Ibn al-Muzaffar** | غرائب مالك بن أنس | Muhammad ibn al-Muzaffar (d. 379) | Juz' | 177 | Arabic | `gharaib_malik_ibn_anas_ibn_al_muzaffar` |
| **Hadith Abi al-Fadl al-Zuhri** | حديث أبي الفضل الزهري | al-Hasan ibn 'Ali al-Jawhari (d. 381) | Juz' | 712 | Arabic | `hadith_abi_al_fadl_al_zuhri` |
| **al-Fawa'id al-Muntaqat 'an al-Shuyukh al-'Awali — al-Harbi** | الفوائد المنتقاة عن الشيوخ العوالي للحربي | 'Ali ibn 'Umar al-Harbi (d. 386) | Fawa'id | 151 | Arabic | `al_fawaid_al_muntaqat_an_al_shuyukh_al_awali_al_harbi` |
| **Juz' Abi al-Tahir al-Dhuhli** | جزء أبي الطاهر | Abu al-Tahir al-Dhuhli (d. 393) | Juz' | 154 | Arabic | `juz_abi_al_tahir_al_dhuhli` |
| **Juz' Ibn Marduyah min Hadith al-Tabarani** | جزء فيه ما انتقى ابن مردويه على أبي القاسم الطبراني لابن مردويه | Ibn Marduyah (d. 410) | Juz' | 169 | Arabic | `juz_ibn_marduyah_min_hadith_al_tabarani` |
| **al-Arba'un fi Shuyukh al-Sufiyya — al-Malini** | الأربعون في شيوخ الصوفية للماليني | Ahmad ibn Muhammad al-Malini (d. 412) | Arba'un (forty) | 136 | Arabic | `al_arbaun_fi_shuyukh_al_sufiyya_al_malini` |
| **Fawa'id Tammam al-Razi** | فوائد تمام الرازي | Tammam ibn Muhammad al-Razi (d. 414) | Fawa'id | 1,690 | Arabic | `fawaid_tammam_al_razi` |
| **Fawa'id al-'Iraqiyyin — al-Naqqash** | فوائد العراقيين للنقاش | 'Ali ibn 'Amr al-Naqqash (d. 414) | Fawa'id | 110 | Arabic | `fawaid_al_iraqiyyin_al_naqqash` |
| **al-Arba'un al-Sughra — al-Bayhaqi** | الأربعون الصغرى للبيهقي | al-Bayhaqi (d. 458) | Arba'un (forty) | 110 | Arabic | `al_arbaun_al_sughra_al_bayhaqi` |
| **al-Mihrawaniyyat** | المهروانيات والفوائد المنتخبة الصحاح والغرائب ليوسف بن محمد | Yusuf ibn Muhammad al-Mihrawani (d. 468) | Fawa'id | 173 | Arabic | `al_mihrawaniyyat` |
| **al-Arba'un al-Murattaba 'ala Tabaqat al-Arba'in — Ibn al-Mufaddal** | الأربعين المرتبة على طبقات الأربعين لابن المفضل المقدسي | 'Ali ibn al-Mufaddal al-Maqdisi (d. 611) | Arba'un (forty) | 207 | Arabic | `al_arbaun_al_murattaba_ala_tabaqat_al_arbain_ibn_al_mufaddal` |
| **Juz' min Hadith Abi Bakr ibn al-Muqri'** | جزء من حديث أبي بكر بن المقرئ | Muhammad ibn 'Abd al-Rahman al-Muqri' (d. 618) | Juz' | 187 | Arabic | `juz_min_hadith_abi_bakr_ibn_al_muqri` |
| **'Awali Malik — riwayat Ibn al-Hajib** | عوالي مالك بن أنس رواية ابن الحاجب | 'Umar ibn al-Hajib al-Amini (d. 630) | Juz' | 101 | Arabic | `awali_malik_riwayat_ibn_al_hajib` |
| **'Awali Malik — Abu Ahmad al-Hakim** | عوالي مالك بن أنس لأبي أحمد الحاكم | Abu Ahmad al-Hakim (d. 378) | Juz' | 236 | Arabic | `awali_malik_abu_ahmad_al_hakim` |
| **al-Awa'il — Abu 'Aruba al-Harrani** | الأوائل | Abu 'Aruba al-Harrani (d. 318) | Juz' | 123 | Arabic | `al_awail_abu_aruba_al_harrani` |
| **Juz' min Nuskhat Ibrahim ibn Sa'd** | جزء من نسخة إبراهيم بن سعد | 'Abd al-Wahhab ibn Manda (d. 475) | Juz' | 104 | Arabic | `juz_min_nuskhat_ibrahim_ibn_sad` |
| **Fawa'id Ibn Bishran (juz' 1-2)** | الجزء الأول والثاني من فوائد ابن بشران | Abu al-Husayn ibn Bishran (d. 415) | Fawa'id | 160 | Arabic | `fawaid_ibn_bishran_juz_1_2` |
| **al-Athar al-Marwiyya fi al-At'ima al-Sariyya — Ibn Bashkuwal** | الآثار المروية في الأطعمة العطرية | Ibn Bashkuwal (d. 578) | Juz' | 127 | Arabic | `al_athar_al_marwiyya_fi_al_atima_al_sariyya_ibn_bashkuwal` |
| **al-Arba'un min al-Musawat — Ibn 'Asakir** | الأربعون حديثا من المساواة | Ibn 'Asakir al-Dimashqi (d. 571) | Arba'un (forty) | 121 | Arabic | `al_arbaun_min_al_musawat_ibn_asakir` |
| **al-Tuyuriyyat** | الطيوريات | Abu al-Hasan al-Tuyuri (d. 500) | Fawa'id | 510 | Arabic | `al_tuyuriyyat` |
| **Juz' Abi al-'Abbas ibn 'Ism** | جزء أبي العباس بن عصم | Abu al-'Abbas ibn 'Ism (d. 405) | Juz' | 101 | Arabic | `juz_abi_al_abbas_ibn_ism` |
| **Juz' al-Hasan ibn Rashiq** | جزء الحسن بن رشيق | al-Hasan ibn Rashiq (d. 370) | Juz' | 100 | Arabic | `juz_al_hasan_ibn_rashiq` |
| **Fawa'id Ibn Akhi Mimi al-Daqqaq** | فوائد ابن أخي ميمي الدقاق | Ibn Akhi Mimi al-Daqqaq (d. 390) | Fawa'id | 617 | Arabic | `fawaid_ibn_akhi_mimi_al_daqqaq` |
| **Ahadith 'Affan ibn Muslim** | أحاديث عفان بن مسلم | 'Affan ibn Muslim al-Saffar (d. 219) | Juz' | 318 | Arabic | `ahadith_affan_ibn_muslim` |
| **Juz' Sa'dan ibn Nasr** | جزء أبي عثمان سعدان بن نصر بن منصور المخرمي | Sa'dan ibn Nasr al-Mukharrimi (d. 265) | Juz' | 144 | Arabic | `juz_sadan_ibn_nasr` |
| **Musnad Abi Hurayra (juz' 2) — Ibrahim ibn Harb** | الجزء الثاني من مسند أبي هريرة | Ibrahim ibn Harb al-'Askari (d. 282) | Juz' | 100 | Arabic | `musnad_abi_hurayra_juz_2_ibrahim_ibn_harb` |
| **al-Ahadith al-Mi'a — Ibn Tulun** | الأحاديث المائة للحافظ العلامة محمد بن علي بن طولون | Muhammad ibn 'Ali ibn Tulun (d. 953) | Juz' | 100 | Arabic | `al_ahadith_al_mia_ibn_tulun` |
| **Bughyat al-Multamis — al-'Ala'i** | بغية الملتمس | al-'Ala'i (d. 761) | Juz' | 101 | Arabic | `bughyat_al_multamis_al_alai` |
| **Nazm al-La'ali bi-l-Mi'a al-'Awali — Ibn Hajar** | نظم الآلي بالمائة العوالي | Ibn Hajar al-'Asqalani (d. 852) | Juz' | 118 | Arabic | `nazm_al_laali_bi_l_mia_al_awali_ibn_hajar` |
| **al-Amali fi Athar al-Sahaba — 'Abd al-Razzaq** | الأمالي في آثار الصحابة لعبد الرزاق الصنعاني | 'Abd al-Razzaq al-San'ani (d. 211) | Amali | 194 | Arabic | `al_amali_fi_athar_al_sahaba_abd_al_razzaq` |
| **Amali Abi Ishaq al-Hashimi** | أمالي أبي إسحاق | Ibrahim ibn 'Abd al-Samad al-Hashimi (d. 325) | Amali | 104 | Arabic | `amali_abi_ishaq_al_hashimi` |
| **Amali al-Mahamili (riwayat Ibn Yahya al-Bayyi')** | أمالي المحاملي رواية ابن يحيى البيع | al-Husayn ibn Isma'il al-Mahamili (d. 330) | Amali | 526 | Arabic | `amali_al_mahamili_riwayat_ibn_yahya_al_bayyi` |
| **Amali Ibn Sam'un al-Wa'iz** | أمالي ابن سمعون الواعظ | Ibn Sam'un al-Wa'iz (d. 387) | Amali | 342 | Arabic | `amali_ibn_samun_al_waiz` |
| **Amali Ibn Bishran** | أمالي ابن بشران | Abu al-Qasim ibn Bishran (d. 430) | Amali | 988 | Arabic | `amali_ibn_bishran` |
| **Amali Ibn Bishran (other majalis)** | أمالي ابن بشران ( مجالس أخرى ) | 'Abd al-Malik ibn Bishran (d. 431) | Amali | 1,026 | Arabic | `amali_ibn_bishran_other_majalis` |
| **Majalis min Amali Ibn Manda** | مجالس من أمالي أبي عبد الله بن منده | Abu 'Abd Allah ibn Manda (d. 395) | Amali | 418 | Arabic | `majalis_min_amali_ibn_manda` |
| | | **143 books** | **342,411** | | |

## 📘 Shia hadith collections

Folder: `hadith/shia/`. The Four Books: al-Kafi in its eight volumes with al-Majlisi's grade on nearly every hadith (*Mir'at al-'Uqul*, 13,931) and al-Behbudi's selection (*Sahih al-Kafi*), al-Saduq's *Man La Yahduruhu al-Faqih* and al-Tusi's *Tahdhib al-Ahkam* and *al-Istibsar* (in Arabic, from the OpenITI corpus); and fifteen more works of al-Saduq, al-Mufid, Ibn Qulawayh, al-Nu'mani, al-Tusi, al-Ahwazi and al-Muhsini, in Arabic and English.

al-Saduq and al-Tusi name only the man they took a hadith from and give their own road to him at the end of the book, in their *Mashyakha*: al-Saduq's is the last entry of al-Faqih; al-Tusi's, which the OpenITI copies leave out, is beside each of his two books in `mashyakha.json` (`isnady-mashyakha/1`), his words from the printed edition. isnady draws these roads at the head of the chains ("رويته عن"); the books' texts are not changed.

| Book | | Compiler | Genre | Hadith | Languages | Import id |
|---|---|---|---|--:|---|---|
| **al-Kafi — al-Kulayni** | الكافي | al-Kulayni (d. 329) | Jami' | 14,241 | Arabic, English | `al_kafi_al_kulayni` |
| **Man La Yahduruhu al-Faqih — al-Saduq** | من لا يحضره الفقيه | al-Saduq (d. 381) | Ahkam (hadith of the rulings) | 5,967 | Arabic | `man_la_yahduruhu_al_faqih_al_shaykh_al_saduq` |
| **Tahdhib al-Ahkam — al-Tusi** | تهذيب الأحكام | al-Tusi (d. 460) | Ahkam (hadith of the rulings) | 13,932 | Arabic | `tahdhib_al_ahkam_al_shaykh_al_tusi` |
| **al-Istibsar — al-Tusi** | الاستبصار | al-Tusi (d. 460) | Ahkam (hadith of the rulings) | 5,514 | Arabic | `al_istibsar_al_shaykh_al_tusi` |
| **Ikhtiyar Ma'rifat al-Rijal (its reports) — al-Kashshi** | اختيار معرفة الرجال (أخباره) | al-Kashshi (4th century), al-Tusi's selection | Book on one subject | 1,162 | Arabic | `akhbar_al_rijal_al_kashshi` |
| **ʿUyun Akhbar al-Rida — al-Saduq** | عيون أخبار الرضا | al-Saduq (d. 381) | Book on one subject | 954 | Arabic, English | `uyun_akhbar_al_rida_al_shaykh_al_saduq` |
| **al-Amali — al-Saduq** | الأمالي (الصدوق) | al-Saduq (d. 381) | Amali | 1,082 | Arabic, English | `al_amali_al_shaykh_al_saduq` |
| **al-Khisal — al-Saduq** | الخصال | al-Saduq (d. 381) | Book on one subject | 1,282 | Arabic, English | `al_khisal_al_shaykh_al_saduq` |
| **al-Tawhid — al-Saduq** | التوحيد | al-Saduq (d. 381) | Book on one subject | 575 | Arabic, English | `al_tawhid_al_shaykh_al_saduq` |
| **Ma'ani al-Akhbar — al-Saduq** | معاني الأخبار | al-Saduq (d. 381) | Book on one subject | 832 | Arabic, English | `maani_al_akhbar_al_shaykh_al_saduq` |
| **Thawab al-A'mal wa 'Iqab al-A'mal — al-Saduq** | ثواب الأعمال وعقاب الأعمال | al-Saduq (d. 381) | Book on one subject | 1,107 | Arabic, English | `thawab_al_amal_wa_iqab_al_amal_al_shaykh_al_saduq` |
| **Sifat al-Shi'a — al-Saduq** | صفات الشيعة | al-Saduq (d. 381) | Book on one subject | 71 | Arabic, English | `sifat_al_shia_al_shaykh_al_saduq` |
| **Fada'il al-Shi'a — al-Saduq** | فضائل الشيعة | al-Saduq (d. 381) | Book on one subject | 45 | Arabic, English | `fadail_al_shia_al_shaykh_al_saduq` |
| **al-Amali — al-Mufid** | الأمالي (المفيد) | al-Mufid (d. 413) | Amali | 387 | Arabic, English | `al_amali_al_shaykh_al_mufid` |
| **Kamil al-Ziyarat — Ibn Qulawayh** | كامل الزيارات | Ibn Qulawayh al-Qummi (d. 368) | Book on one subject | 750 | Arabic, English | `kamil_al_ziyarat_ibn_qulawayh_al_qummi` |
| **Kitab al-Ghayba — al-Nu'mani** | كتاب الغيبة (النعماني) | al-Nu'mani (d. c. 360) | Book on one subject | 468 | Arabic, English | `kitab_al_ghayba_ibn_abi_zaynab_al_numani` |
| **Kitab al-Ghayba — al-Tusi** | كتاب الغيبة (الطوسي) | al-Tusi (d. 460) | Book on one subject | 774 | Arabic, English | `kitab_al_ghayba_al_shaykh_al_tusi` |
| **Kitab al-Mu'min — al-Ahwazi** | كتاب المؤمن | al-Husayn b. Sa'id al-Ahwazi | Book on one subject | 201 | Arabic, English | `kitab_al_mumin_al_husayn_ibn_said_al_ahwazi` |
| **Kitab al-Zuhd — al-Ahwazi** | كتاب الزهد | al-Husayn b. Sa'id al-Ahwazi | Book on one subject | 290 | Arabic, English | `kitab_al_zuhd_al_husayn_ibn_said_al_ahwazi` |
| **Mu'jam al-Ahadith al-Mu'tabara — al-Muhsini** | معجم الأحاديث المعتبرة | Asif al-Muhsini | Selection (muntakhab) | 555 | Arabic, English | `mujam_al_ahadith_al_mutabara_asif_al_muhsini` |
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
| 120 hadith books after the Six — Ibn Hibban, al-Nasa'i's Kubra, al-Daraqutni, the musnads of al-Tayalisi, Ibn Rahawayh, al-Humaydi, al-Bazzar and Abu Ya'la, al-Tabarani's Awsat and Saghir, the mu'jams, mashyakhas, ajza' and amali — text, numbers and pages | [hadith-kg](https://huggingface.co/datasets/emadjumaah/hadith-kg) by Emad Jumaah | CC BY 4.0 |
| al-Tusi's Mashyakha of al-Tahdhib and al-Istibsar | the printed edition (Dar al-Kutub al-Islamiyya; al-Tahdhib with the Sharh al-Mashyakha of Hasan al-Musawi al-Kharsan), as [lib.eshia.ir](https://lib.eshia.ir) gives it | not stated |
| The Qur'an — the Arabic and the translations | fawazahmed0/quran-api; the Arabic from tanzil.net, the translations from Tanzil, QuranEnc and others, each named in catalog.json | The Unlicense (the collection); Tanzil's text verbatim, as its terms ask |

isnady itself is MIT-licensed: [bayramkotan/isnady](https://github.com/bayramkotan/isnady).
