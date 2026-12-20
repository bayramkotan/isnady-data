# isnady IDs

One name for each hadith, the same in every app, every language and every edition of the data, that never changes.

    MUS.1196.2    Sahih Muslim 1196, its second narration (Fu'ad 'Abd al-Baqi's numbering)
    BUK.1         Sahih al-Bukhari 1 (the numbering of Fath al-Bari)
    TBK.10.10000  al-Tabarani, al-Mu'jam al-Kabir, volume 10, number 10000
    MUS.M.5       the fifth report of Muslim's introduction (al-Muqaddima)

An ID is the book's code and the hadith's number in the edition the literature cites the book by, so it reads as the
citation it already is: nothing new is numbered. The numbers of the other editions stay beside it; the ID replaces
none of them. It opens the hadith at isnady.net/h/MUS.1196.2 and in a search box of any of the apps.

Why it never breaks:

* there is no running number over all the books: an ID holds only its own book's code and number, so a book added
  later starts in a code of its own and no other ID moves;
* a code is given once, never changed and never given to another book (books.json only grows; a book taken out keeps
  its code, retired);
* a hadith keeps the ID it was first given (`<CODE>.json`: each ID and the hadith's number in isnady-data): when the
  data is rebuilt or an edition is added, the ID stays; one whose hadith is gone is kept under `retired` and never
  given to another hadith;
* when the number in the cited edition is not known, the ID has isnady-data's number with `D` before it
  (`MUS.D128`); it stays, the edition's number being added beside it when it is known;
* Latin capitals, digits and dots only, compared without regard to case.

`tools/isnady_ids.py` of isnady gives the new hadith their IDs; `tools/publish_database.py` checks that none is lost
and puts them into the ready database and every pack (`hadith_refs`, scheme `isnady`).

| Code | Book | | IDs follow | Since |
|---|---|---|---|---|
| `ABD` | Sunan Abi Dawud | سنن أبي داود | the common numbering, 1-5274 (as sunnah.com) | 2026-12-20 |
| `ADB` | al-Adab al-Mufrad | الأدب المفرد | the numbering of isnady-data's source | 2026-12-20 |
| `AHM` | Musnad Ahmad ibn Hanbal | مسند أحمد بن حنبل | the numbering of isnady-data's source (1-26363), not al-Risala's | 2026-12-20 |
| `ARZ` | al-Musannaf — 'Abd al-Razzaq | المصنف | the numbering of isnady-data's source (1-21033) | 2026-12-20 |
| `BAY` | al-Sunan al-Kubra — al-Bayhaqi | السنن الكبرى | the numbering of isnady-data's source | 2026-12-20 |
| `BUK` | Sahih al-Bukhari | صحيح البخاري | Fath al-Bari numbering (Fu'ad 'Abd al-Baqi), 1-7563 | 2026-12-20 |
| `BUL` | Bulugh al-Maram | بلوغ المرام | the numbering of isnady-data's source | 2026-12-20 |
| `DAR` | Sunan al-Darimi | سنن الدارمي | the numbering of isnady-data's source (1-3367), not Dar al-Mughni's | 2026-12-20 |
| `DH40` | Forty Hadith of Shah Waliullah Dehlawi | أربعون الدهلوي | 1-40 | 2026-12-20 |
| `HAK` | al-Mustadrak 'ala al-Sahihayn | المستدرك على الصحيحين | the numbering of isnady-data's source | 2026-12-20 |
| `IAS` | al-Musannaf — Ibn Abi Shayba | المصنف | the numbering of isnady-data's source | 2026-12-20 |
| `IBM` | Sunan Ibn Majah | سنن ابن ماجه | Fu'ad 'Abd al-Baqi, 1-4341 | 2026-12-20 |
| `KHZ` | Sahih Ibn Khuzayma | صحيح ابن خزيمة | the numbering of isnady-data's source (1-3079) | 2026-12-20 |
| `MAL` | Muwatta Malik | موطأ مالك | the numbering of isnady-data's source (Yahya's recension) | 2026-12-20 |
| `MSK` | Mishkat al-Masabih | مشكاة المصابيح | the numbering of isnady-data's source | 2026-12-20 |
| `MUS` | Sahih Muslim | صحيح مسلم | Fu'ad 'Abd al-Baqi, 1-3033 with its narrations; al-Muqaddima as M | 2026-12-20 |
| `NAS` | Sunan al-Nasa'i | سنن النسائي | al-Mujtaba, 1-5758 (as sunnah.com; some printings differ by a few) | 2026-12-20 |
| `NW40` | Forty Hadith of al-Nawawi | الأربعون النووية | al-Nawawi's own, 1-42 | 2026-12-20 |
| `QD40` | Forty Hadith Qudsi | الأربعون القدسية | 1-40 | 2026-12-20 |
| `RIY` | Riyad al-Salihin | رياض الصالحين | 1-1896 | 2026-12-20 |
| `SHM` | al-Shama'il al-Muhammadiyya | الشمائل المحمدية | the numbering of isnady-data's source | 2026-12-20 |
| `TBK` | al-Mu'jam al-Kabir — al-Tabarani | المعجم الكبير | volume and number | 2026-12-20 |
| `TIR` | Jami' al-Tirmidhi | جامع الترمذي | Ahmad Shakir's numbering, 1-3956 (as sunnah.com) | 2026-12-20 |
| `AMF` | al-Amali — al-Mufid | الأمالي (المفيد) | the numbering of isnady-data's source | 2026-12-20 |
| `AMS` | al-Amali — al-Saduq | الأمالي (الصدوق) | the numbering of isnady-data's source | 2026-12-20 |
| `FDS` | Fada'il al-Shi'a — al-Saduq | فضائل الشيعة | the numbering of isnady-data's source | 2026-12-20 |
| `FQH` | Man La Yahduruhu al-Faqih — al-Saduq | من لا يحضره الفقيه | the numbering of isnady-data's source | 2026-12-20 |
| `GHN` | Kitab al-Ghayba — al-Nu'mani | كتاب الغيبة (النعماني) | the numbering of isnady-data's source | 2026-12-20 |
| `GHT` | Kitab al-Ghayba — al-Tusi | كتاب الغيبة (الطوسي) | the numbering of isnady-data's source | 2026-12-20 |
| `IST` | al-Istibsar — al-Tusi | الاستبصار | volume and number | 2026-12-20 |
| `KAF` | al-Kafi — al-Kulayni | الكافي | volume and number | 2026-12-20 |
| `KHS` | al-Khisal — al-Saduq | الخصال | the numbering of isnady-data's source | 2026-12-20 |
| `KSH` | Ikhtiyar Ma'rifat al-Rijal (its reports) — al-Kashshi | اختيار معرفة الرجال (أخباره) | the numbering of isnady-data's source | 2026-12-20 |
| `KZY` | Kamil al-Ziyarat — Ibn Qulawayh | كامل الزيارات | the numbering of isnady-data's source | 2026-12-20 |
| `MAN` | Ma'ani al-Akhbar — al-Saduq | معاني الأخبار | the numbering of isnady-data's source | 2026-12-20 |
| `MJM` | Mu'jam al-Ahadith al-Mu'tabara — al-Muhsini | معجم الأحاديث المعتبرة | the numbering of isnady-data's source | 2026-12-20 |
| `MUM` | Kitab al-Mu'min — al-Ahwazi | كتاب المؤمن | the numbering of isnady-data's source | 2026-12-20 |
| `SFS` | Sifat al-Shi'a — al-Saduq | صفات الشيعة | the numbering of isnady-data's source | 2026-12-20 |
| `THW` | Thawab al-A'mal wa 'Iqab al-A'mal — al-Saduq | ثواب الأعمال وعقاب الأعمال | the numbering of isnady-data's source | 2026-12-20 |
| `THZ` | Tahdhib al-Ahkam — al-Tusi | تهذيب الأحكام | volume and number | 2026-12-20 |
| `TWH` | al-Tawhid — al-Saduq | التوحيد | the numbering of isnady-data's source | 2026-12-20 |
| `UYN` | ʿUyun Akhbar al-Rida — al-Saduq | عيون أخبار الرضا | volume and number | 2026-12-20 |
| `ZHD` | Kitab al-Zuhd — al-Ahwazi | كتاب الزهد | the numbering of isnady-data's source | 2026-12-20 |
