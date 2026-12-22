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
| `AAR` | al-Awa'il — Abu 'Aruba al-Harrani | الأوائل | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ABD` | Sunan Abi Dawud | سنن أبي داود | the common numbering, 1-5274 (as sunnah.com) | 2026-12-20 |
| `ABH` | Musnad 'Abd ibn Humayd | مسند عبد بن حميد | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ADB` | al-Adab al-Mufrad | الأدب المفرد | the numbering of isnady-data's source | 2026-12-20 |
| `AFN` | Ahadith 'Affan ibn Muslim | أحاديث عفان بن مسلم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AHM` | Musnad Ahmad ibn Hanbal | مسند أحمد بن حنبل | the numbering of isnady-data's source (1-26363), not al-Risala's | 2026-12-20 |
| `AHN` | Musnad Abi Hanifa (riwayat al-Haskafi) | مسند أبي حنيفة رواية الحصكفي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AHR` | Musnad Abi Hurayra (juz' 2) — Ibrahim ibn Harb | الجزء الثاني من مسند أبي هريرة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AHU` | Musnad Abi Hanifa (riwayat Abi Nu'aym) | مسند أبي حنيفة رواية أبي نعيم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AIH` | Amali Abi Ishaq al-Hashimi | أمالي أبي إسحاق | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AIS` | Musnad 'A'isha — Ibn Abi Dawud | مسند عائشة لابن أبي داود | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AJH` | Juz' Abi al-Jahm | جزء أبي جهم البغدادي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ALA` | Bughyat al-Multamis — al-'Ala'i | بغية الملتمس | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ALF` | Juz' al-Alf Dinar — al-Qati'i | جزء الألف دينار للقطيعي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AMH` | 'Awali Malik — riwayat Ibn al-Hajib | عوالي مالك بن أنس رواية ابن الحاجب | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AMK` | 'Awali Malik — Abu Ahmad al-Hakim | عوالي مالك بن أنس لأبي أحمد الحاكم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ARA` | al-Amali fi Athar al-Sahaba — 'Abd al-Razzaq | الأمالي في آثار الصحابة لعبد الرزاق الصنعاني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ARB` | Mu'jam Ibn al-A'rabi | معجم ابن الأعرابي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ARZ` | al-Musannaf — 'Abd al-Razzaq | المصنف | the numbering of isnady-data's source (1-21033) | 2026-12-20 |
| `ATH` | Juz' Abi al-Tahir al-Dhuhli | جزء أبي الطاهر | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ATM` | al-Athar al-Marwiyya fi al-At'ima al-Sariyya — Ibn Bashkuwal | الآثار المروية في الأطعمة العطرية | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AWA` | al-Awa'il — Ibn Abi 'Asim | الأوائل لابن أبي عاصم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AWN` | Mustakhraj Abi 'Awana | مستخرج أبي عوانة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `AZB` | Juz' ma rawahu Abu al-Zubayr 'an ghayr Jabir — Abu al-Shaykh | جزء ما رواه أبي الزبير عن غير جابر | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BAY` | al-Sunan al-Kubra — al-Bayhaqi | السنن الكبرى | the numbering of isnady-data's source | 2026-12-20 |
| `BGH` | Bughyat al-Bahith 'an Zawa'id Musnad al-Harith — al-Haythami | بغية الباحث عن زوائد مسند الحارث | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BKA` | Fawa'id Ibn al-Bakhtari (juz' 11) | الجزء الحادي عشر من فوائد ابن البختري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BKB` | Hadith Ibn al-Bakhtari (juz' 4) | الجزء الرابع من حديث ابن البختري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BKC` | Six Majalis of the Amali of Ibn al-Bakhtari | جزء فيه ستة مجالس من أمالي ابن البختري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BSA` | Amali Ibn Bishran | أمالي ابن بشران | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BSB` | Amali Ibn Bishran (other majalis) | أمالي ابن بشران ( مجالس أخرى ) | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BSF` | Fawa'id Ibn Bishran (juz' 1-2) | الجزء الأول والثاني من فوائد ابن بشران | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BUK` | Sahih al-Bukhari | صحيح البخاري | Fath al-Bari numbering (Fu'ad 'Abd al-Baqi), 1-7563 | 2026-12-20 |
| `BUL` | Bulugh al-Maram | بلوغ المرام | the numbering of isnady-data's source | 2026-12-20 |
| `BYA` | al-Arba'un al-Sughra — al-Bayhaqi | الأربعون الصغرى للبيهقي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BYM` | al-Madkhal ila al-Sunan al-Kubra — al-Bayhaqi | المدخل إلى السنن الكبرى للبيهقي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BYR` | Ma'rifat al-Sunan wa-l-Athar — al-Bayhaqi | معرفة السنن والآثار للبيهقي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BYS` | al-Sunan al-Saghir — al-Bayhaqi | السنن الصغير للبيهقي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BZR` | al-Bahr al-Zakhkhar (Musnad al-Bazzar) | البحر الزخار بمسند البزار | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `BZX` | al-Bahr al-Zakhkhar (Musnad al-Bazzar), volumes 10-13 | البحر الزخار بمسند البزار 10-13 | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `DAR` | Sunan al-Darimi | سنن الدارمي | the numbering of isnady-data's source (1-3367), not Dar al-Mughni's | 2026-12-20 |
| `DH40` | Forty Hadith of Shah Waliullah Dehlawi | أربعون الدهلوي | 1-40 | 2026-12-20 |
| `DMK` | al-Mu'jam al-Mukhtass bi-l-Muhaddithin — al-Dhahabi | المعجم المختص بالمحدثين الذهبي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `DMQ` | Mu'jam al-Shuyukh al-Kabir — al-Dhahabi | معجم الشيوخ الكبير للذهبي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `DRQ` | Sunan al-Daraqutni | سنن الدارقطني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `DWQ` | Musnad Sa'd ibn Abi Waqqas — al-Dawraqi | مسند سعد بن أبي وقاص للدورقي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `FHY` | Fawa'id Ibn Hayyan — Abu al-Shaykh | فوائد ابن حيان | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `FKH` | Fawa'id Abi Muhammad al-Fakihi | فوائد أبي محمد الفاكهي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `GHY` | al-Ghaylaniyyat — Abu Bakr al-Shafi'i | الفوائد الشهير بالغيلانيات لأبي بكر الشافعي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `GML` | Ghara'ib Malik ibn Anas — Ibn al-Muzaffar | غرائب مالك بن أنس | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `HAK` | al-Mustadrak 'ala al-Sahihayn | المستدرك على الصحيحين | the numbering of isnady-data's source | 2026-12-20 |
| `HAM` | Hadith Hisham ibn 'Ammar | حديث هشام بن عمار | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `HIB` | Sahih Ibn Hibban | صحيح ابن حبان | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `HMD` | Musnad al-Humaydi | مسند الحميدي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `HNB` | Juz' Hanbal ibn Ishaq | جزء حنبل بن إسحاق | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `HRB` | al-Fawa'id al-Muntaqat 'an al-Shuyukh al-'Awali — al-Harbi | الفوائد المنتقاة عن الشيوخ العوالي للحربي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `IAS` | al-Musannaf — Ibn Abi Shayba | المصنف | the numbering of isnady-data's source | 2026-12-20 |
| `IBB` | Mashyakhat Ibn al-Bukhari | مشيخة ابن البخاري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `IBM` | Sunan Ibn Majah | سنن ابن ماجه | Fu'ad 'Abd al-Baqi, 1-4341 | 2026-12-20 |
| `IBS` | Juz' min Nuskhat Ibrahim ibn Sa'd | جزء من نسخة إبراهيم بن سعد | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `IJF` | Hadith Isma'il ibn Ja'far | حديث إسماعيل بن جعفر | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `IMN` | Hadith Yahya ibn Ma'in (riwayat al-Marwazi) | حديث يحيى بن معين رواية أبي بكر المروزي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ISA` | Juz' Abi al-'Abbas ibn 'Ism | جزء أبي العباس بن عصم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ISM` | Mu'jam Asami Shuyukh Abi Bakr al-Isma'ili | معجم أسامي شيوخ أبي بكر الإسماعيلي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ITH` | Ithaf al-Khiyara al-Mahara — al-Busiri | إتحاف الخيرة المهرة بزوائد المسانيد العشرة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JAD` | Musnad Ibn al-Ja'd | مسند ابن الجعد | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JMA` | Mashyakhat Ibn Jama'a | مشيخة ابن جماعة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JMY` | Mu'jam al-Shuyukh — Ibn Jumay' al-Saydawi | معجم الشيوخ لابن جميع الصيداوي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JRD` | al-Muntaqa — Ibn al-Jarud | المنتقى من السنن المسندة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JWH` | al-Jami' fi al-Hadith — Ibn Wahb | الجامع في الحديث لابن وهب | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `JWM` | Musnad al-Muwatta' — al-Jawhari | مسند الموطأ للجوهري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `KHZ` | Sahih Ibn Khuzayma | صحيح ابن خزيمة | the numbering of isnady-data's source (1-3079) | 2026-12-20 |
| `KSF` | Kashf al-Astar 'an Zawa'id al-Bazzar — al-Haythami | كشف الأستار | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `LWN` | Juz' Luwayn al-Missisi | جزء من حديث لوين المصيصي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MAL` | Muwatta Malik | موطأ مالك | the numbering of isnady-data's source (Yahya's recension) | 2026-12-20 |
| `MAM` | al-Jami' — Ma'mar ibn Rashid | الجامع لمعمر بن راشد | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MAT` | Mukhtasar al-Ahkam (Mustakhraj 'ala Jami' al-Tirmidhi) — al-Tusi | مختصر الأحكام المستخرج على جامع الترمذي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MBR` | Musnad 'Abd Allah ibn al-Mubarak | مسند عبد الله بن المبارك | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MFD` | al-Arba'un al-Murattaba 'ala Tabaqat al-Arba'in — Ibn al-Mufaddal | الأربعين المرتبة على طبقات الأربعين لابن المفضل المقدسي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MFR` | al-Mafarid 'an Rasul Allah — Abu Ya'la | المفاريد عن رسول الله صلى الله عليه وسلم لأبي يعلى الموصلي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MHM` | Amali al-Mahamili (riwayat Ibn Yahya al-Bayyi') | أمالي المحاملي رواية ابن يحيى البيع | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MHR` | al-Mihrawaniyyat | المهروانيات والفوائد المنتخبة الصحاح والغرائب ليوسف بن محمد | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MIM` | Fawa'id Ibn Akhi Mimi al-Daqqaq | فوائد ابن أخي ميمي الدقاق | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MIS` | Musnad Ibn Abi Shayba | مسند ابن أبي شيبة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MKD` | Turuq Hadith Man Kadhaba 'Alayya — al-Tabarani | طرق حديث من كذب علي متعمدا للطبراني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MKH` | al-Ahadith al-Mukhtara — al-Diya' al-Maqdisi | الأحاديث المختارة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MLN` | al-Arba'un fi Shuyukh al-Sufiyya — al-Malini | الأربعون في شيوخ الصوفية للماليني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MND` | Majalis min Amali Ibn Manda | مجالس من أمالي أبي عبد الله بن منده | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MQJ` | Juz' min Hadith Abi Bakr ibn al-Muqri' | جزء من حديث أبي بكر بن المقرئ | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MQR` | Mu'jam Ibn al-Muqri' | معجم ابن المقرئ | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MQS` | al-Maqsad al-'Ali fi Zawa'id Abi Ya'la — al-Haythami | المقصد العلي في زوائد أبي يعلى الموصلي جزء | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MRD` | Juz' Ibn Marduyah min Hadith al-Tabarani | جزء فيه ما انتقى ابن مردويه على أبي القاسم الطبراني لابن مردويه | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MRZ` | Musnad Abi Bakr al-Siddiq — al-Marwazi | مسند أبي بكر الصديق للمروزي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MSF` | Musnad al-Shafi'i | مسند الشافعي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MSK` | Mishkat al-Masabih | مشكاة المصابيح | the numbering of isnady-data's source | 2026-12-20 |
| `MSW` | al-Arba'un min al-Musawat — Ibn 'Asakir | الأربعون حديثا من المساواة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MTL` | al-Matalib al-'Aliya — Ibn Hajar | المطالب العالية بزوائد المسانيد الثمانية لابن حجر | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MUS` | Sahih Muslim | صحيح مسلم | Fu'ad 'Abd al-Baqi, 1-3033 with its narrations; al-Muqaddima as M | 2026-12-20 |
| `MWS` | al-Muwatta' — riwayat Muhammad ibn al-Hasan al-Shaybani | موطأ مالك برواية محمد بن الحسن الشيباني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MWW` | al-Muwatta' — 'Abd Allah ibn Wahb | موطأ عبد الله بن وهب | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `MWZ` | al-Muwatta' — riwayat Abi Mus'ab al-Zuhri | موطأ مالك برواية أبي مصعب الزهري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `NAS` | Sunan al-Nasa'i | سنن النسائي | al-Mujtaba, 1-5758 (as sunnah.com; some printings differ by a few) | 2026-12-20 |
| `NQS` | Fawa'id al-'Iraqiyyin — al-Naqqash | فوائد العراقيين للنقاش | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `NSK` | al-Sunan al-Kubra — al-Nasa'i | السنن الكبرى للنسائي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `NUM` | al-Musnad al-Mustakhraj 'ala Sahih Muslim — Abu Nu'aym | المسند المستخرج على صحيح مسلم لأبي نعيم | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `NW40` | Forty Hadith of al-Nawawi | الأربعون النووية | al-Nawawi's own, 1-42 | 2026-12-20 |
| `NZM` | Nazm al-La'ali bi-l-Mi'a al-'Awali — Ibn Hajar | نظم الآلي بالمائة العوالي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `QD40` | Forty Hadith Qudsi | الأربعون القدسية | 1-40 | 2026-12-20 |
| `QDI` | Musnad al-Shihab — al-Quda'i | مسند الشهاب | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `QNI` | Mu'jam al-Sahaba — Ibn Qani' | معجم الصحابة لابن قانع | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `RHW` | Musnad Ishaq ibn Rahawayh | مسند إسحاق بن راهويه | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `RIY` | Riyad al-Salihin | رياض الصالحين | 1-1896 | 2026-12-20 |
| `RSQ` | Juz' al-Hasan ibn Rashiq | جزء الحسن بن رشيق | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `RYN` | Musnad al-Ruyani | مسند الروياني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `RZI` | Mashyakhat Muhammad al-Razi Ibn al-Hattab — al-Silafi | مشيخة محمد الرازي ابن الحطاب | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SBK` | Mu'jam al-Shuyukh — Taj al-Din al-Subki | معجم الشيوخ لتاج الدين السبكي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SDF` | Mu'jam Ashab al-Qadi Abi 'Ali al-Sadafi — Ibn al-Abbar | معجم أصحاب القاضي أبي علي الصدفي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SDN` | Juz' Sa'dan ibn Nasr | جزء أبي عثمان سعدان بن نصر بن منصور المخرمي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SFR` | Mu'jam al-Safar — al-Silafi | معجم السفر للسلفي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SHD` | al-'Umda min al-Fawa'id (Mashyakhat Shuhda) | العمدة من الفوائد والآثار الصحاح في مشيخة شهدة | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SHM` | al-Shama'il al-Muhammadiyya | الشمائل المحمدية | the numbering of isnady-data's source | 2026-12-20 |
| `SHS` | al-Musnad — al-Haytham ibn Kulayb al-Shashi | المسند للشاشي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SMA` | al-Muntakhab min Mu'jam Shuyukh Ibn al-Sam'ani | المنتخب من معجم شيوخ ابن السمعاني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SMN` | Sunan Sa'id ibn Mansur | سنن سعيد بن منصور | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SMU` | Amali Ibn Sam'un al-Wa'iz | أمالي ابن سمعون الواعظ | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SNJ` | Musnad al-Shafi'i (tartib Sanjar) | مسند الإمام الشافعي ( ترتيب سنجر) | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SNM` | al-Sunan al-Ma'thura — al-Shafi'i (riwayat al-Muzani) | السنن المأثورة رواية المزني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `SRJ` | Musnad al-Sarraj | مسند السراج | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TBA` | al-Mu'jam al-Awsat — al-Tabarani | المعجم الأوسط للطبراني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TBK` | al-Mu'jam al-Kabir — al-Tabarani | المعجم الكبير | volume and number | 2026-12-20 |
| `TBS` | al-Mu'jam al-Saghir — al-Tabarani | المعجم الصغير للطبراني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `THM` | Mashyakhat Ibn Tahman | مشيخة ابن طهمان | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TIR` | Jami' al-Tirmidhi | جامع الترمذي | Ahmad Shakir's numbering, 1-3956 (as sunnah.com) | 2026-12-20 |
| `TLN` | al-Ahadith al-Mi'a — Ibn Tulun | الأحاديث المائة للحافظ العلامة محمد بن علي بن طولون | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TMM` | Fawa'id Tammam al-Razi | فوائد تمام الرازي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TRS` | Musnad 'Abd Allah ibn 'Umar — Abu Umayya al-Tarsusi | مسند عبد الله بن عمر للطرسوسي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TSH` | Musnad al-Shamiyyin — al-Tabarani | مسند الشاميين للطبراني | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TYL` | Musnad Abi Dawud al-Tayalisi | مسند أبي داود الطيالسي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `TYR` | al-Tuyuriyyat | الطيوريات | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `UQB` | Musnad 'Uqba ibn 'Amir — Ibn Qutlubugha | مسند عقبة بن عامر | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `YLA` | Musnad Abi Ya'la al-Mawsili | مسند أبي يعلى الموصلي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `YLM` | Mu'jam Abi Ya'la | معجم أبي يعلى الموصلي | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ZHR` | Hadith Abi al-Fadl al-Zuhri | حديث أبي الفضل الزهري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `ZJJ` | Amali al-Zajjaji | أمالي الزجاج | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 (retired 2026-12-21) |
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
| `SHJ` | al-Amali al-Khamisiyya — al-Shajari | الأمالي الخميسية للشجري | the numbering of isnady-data's source (hadith-kg) | 2026-12-20 |
| `THW` | Thawab al-A'mal wa 'Iqab al-A'mal — al-Saduq | ثواب الأعمال وعقاب الأعمال | the numbering of isnady-data's source | 2026-12-20 |
| `THZ` | Tahdhib al-Ahkam — al-Tusi | تهذيب الأحكام | volume and number | 2026-12-20 |
| `TWH` | al-Tawhid — al-Saduq | التوحيد | the numbering of isnady-data's source | 2026-12-20 |
| `UYN` | ʿUyun Akhbar al-Rida — al-Saduq | عيون أخبار الرضا | volume and number | 2026-12-20 |
| `ZHD` | Kitab al-Zuhd — al-Ahwazi | كتاب الزهد | the numbering of isnady-data's source | 2026-12-20 |
| `RBH` | Musnad al-Rabi' ibn Habib | مسند الربيع بن حبيب | the numbering of isnady-data's source (hadith-kg) | 2026-12-21 |
| `ZYD` | Musnad Zayd ibn 'Ali | مسند زيد | the numbering of isnady-data's source (hadith-kg) | 2026-12-21 |
