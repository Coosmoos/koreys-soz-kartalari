# 단어 — Koreyscha so'z kartalari (Claude uchun eslatma)

Bitta sahifali ilova: `index.html` (HTML + CSS + JS bitta faylda), `sw.js` (offline), `manifest.webmanifest`, `icons/`, `seed-20-35.json` (20–35-darslar: grammatika + so'zlar).
GitHub Pages: https://coosmoos.github.io/koreys-soz-kartalari/ — `main` ga push qilinsa ~1 daqiqada yangilanadi.

## Token tejash qoidalari (foydalanuvchi talabi)
- Butun faylni o'qima. Kerakli joyni `grep -n "/\* ===== "` (bo'lim belgilari) yoki funksiya nomi bilan top, faqat o'sha qismni `sed -n` bilan o'qi.
- Faylni qayta yozma — faqat o'zgargan blokni almashtir (python `replace` + `assert count==1`).
- Har o'zgarishdan keyin: `node --check` (sintaksis) va takroriy nom tekshiruvi:
  `grep -oE "^(async )?function [A-Za-z0-9_]+" index.html | awk '{print $NF}' | sort | uniq -d` (bo'sh bo'lishi shart — bir xil nom oldin "Takror" tugmasini buzgan).
- Faqat o'zgargan qism uchun test yurgiz, hammasini emas.
- Javob qisqa, o'zbekcha, kod chatga chiqarilmaydi.
- `sw.js` dagi `CACHE` versiyasini har deployda oshir.

## Xavfsizlik
- Repo ochiq. Hech qachon kalit/token/parol/email qo'shma. Push oldidan:
  `grep -nEi 'GOCSPX|client_secret|AIza[0-9A-Za-z_-]{20,}|ghp_|@gmail' index.html sw.js`
- `GOOGLE_CLIENT_ID` ochiq ma'lumot (maxfiy emas). Gemini kaliti faqat foydalanuvchi brauzerida / Drive appdata'da.
- Commit muallifi: `Coosmoos <Coosmoos@users.noreply.github.com>`.

## Bo'limlar (index.html ichida `/* ===== nom ===== */`)
storage (IndexedDB: cards, grammar, kv) · helpers · images (Openverse/Wikimedia) · Gemini (`gemini()`, `patient()` qayta urinish, model avtomatik tanlash) ·
add flow (so'z: Gemini / ChatGPT natijasini joylash; skan rejimlari) · folders · spaced repetition (`schedule`) · review · practice · library (mavzu papkalari, `sortByTheme`) ·
GRAMMATIKA (`renderGrammar` ro'yxat, `renderGramAdd` qo'shish paneli, `fixCloze`, `gramQuestions`, test) · SONLAR · STATISTIKA va GOOGLE SHEETS · Google Drive sinxronlash (`syncNow`, tombstone'lar) ·
Google hisobi (Gmail ko'rsatish/almashtirish) · PWA · darslik to'plami (`applySeed`, deterministik id: `L20-1`, `w-…`, `t-…`) · tabs & init.

- Ovoz: `speak` (qurilma, `koVoice`/LS voiceName), `aiSpeak/aiTTS` (Gemini TTS, IndexedDB "danEo-audio" kesh), `data-ai` ✨ tugma, LS mute/aiVoice/aiPrefer. Papka rangi `f.color` (`--fc`), menyu foni LS ui.navBg.
- TOPIK 400: seed `topik[]` (id `v-…`, papkalar `t-topik-fel` / `t-topik-sifat`, `topik` daraja 1/3/5, note'da shakllar); applySeed kuniga 20 tadan `due` bilan qo'shadi, tombstone'larni hurmat qiladi. Manba: /home/claude/seed/verbs.txt, adjs.txt, conj.py.
- Audio darslar: `audio/*.m4a` (AAC 48k mono) + `audio.json` [{id,lesson,title,sub,file,dur,ch[{t,l,g?}]}] (boblar whisper-small transkripti bo'yicha taxminiy); `apPlay/apBar/apMount/apTopicHTML` (Mashq, Sonlar, grammatika mavzusi), Media Session, joy LS "apPos", oflayn — IndexedDB "file|id"; sw.js /audio/ ni keshlamaydi.
- Gap mashqi: `sentences.json` (20–62-darslar, 1680 gap {t,ko,b,p,uz,en,n} + `stories[]` har dars hikoyasi {id,lesson,title,uz,en,lines[{ko,p,g,uz,en}]}; Gemini hikoya audiosi `storyKey`, `storyAudioUI`; Docs hujjatidan eksport), `renderSP/makeSPQ/speakSeq`, LS "ttsRate".
- 19-mavzu (raqamlar, sana, hafta kunlari, -번째): /home/claude/seed/g19.py, papka `t-sonlar`, so'zlar lesson=19; build13.py.
- Seed so'zlarida `examples` (manba: /home/claude/seed/wex1-4.txt + sentences.json, build12.py); applySeed misolsiz kartaga qo'shadi. Grammatikada `#fastScroll` (▲ ▼ + sudraladigan rels).
- Grammatika matni `mdLite` (rangli bo'limlar `.md-box c0-4`, jadval `|`, koreyscha `.md-k`, [talaffuz] `.md-pr`, XATO/TO'G'RI ranglari).
- Dizayn: `<style>` oxiridagi `dizayn v2` va `sozlanadigan ko.rinish` bloklari; `applyUI/uiBlock` (LS "ui": accent, nav, icons, pos, fpos). Papka tanlagich `#fPick` + `.flist`. Grammatika: `gRecs/markRead` (tavsiya, `g.seen`), `startGTest(20)` (usage turi), `logG` → statDays "g:<id>", `gStatsHTML`.

## Ma'lumot modeli
- Karta: `{id, ko, roman, uz, en, pos, note, examples[{ko,roman,uz,en}], img, folder, lesson, due, reps, interval, ease, lapses, mod}`
- Grammatika: `{id, num, title, name_uz, level, meaning, form[], explanation, examples[], mistakes[], compare, quiz[{sentence(___), base, answer, options[4], uz}], qa[], …SRS}`
- Har o'zgarish `persist*/saveFolders/removeCard/removeGram` orqali (mod + sync).
- 55–62-darslar: manba /home/claude/seed/L55 (g1.py, g2.py grammatika + 🎬 Hayotiy vaziyat; w.txt so'zlar+misol; en55-62.txt; sents.py; st.py hikoyalar; pron.py talaffuz qoidalari) → build14.py, keyin build12.py. Yangi papkalar t-telefon, t-sevgi. gLinks 19, 20–69 va o'nlikli 70.x–110.x raqamlarni bog'laydi.
- Grammatika `form` misollariga o'zbekcha tarjima: /home/claude/seed/tr/dict.txt → build15.py (build14/12 dan keyin oxirida yurgiz).
- **Manba fayllar endi yo'q** (/home/claude/seed konteyner bilan o'chgan): grammatika/so'zlarni to'g'ridan-to'g'ri `seed-20-35.json` da python bilan tahrirla, so'ng `SEED_ID` ni oshir. O'chirilgan savolga ehtiyot bo'l: quiz har yangilanishda almashtiriladi, faqat `mine:1` (Gemini qo'shgan) saqlanadi; `g.edited` bo'lsa title/meaning/explanation saqlanadi; o'chirilgan mavzu/so'z (tombstone) qaytmaydi.
- 18.1–18.8 "Asoslar" (은/는·이/가, fe'l+는/ㄴ/ㄹ+ot, 못, -지만/-는데, -(으)면서, 보다, 만/밖에/도/마다, -(으)세요). Har mavzuda (39, 40 dan tashqari) 🎬 Hayotiy vaziyat, ➕ izoh va mistakes bor.
- Bosh sahifa — Takror: "Bugungi reja" (`planItems/planHTML/planWire`), kunlik yangi so'z me'yori LS newN/newDay (`newLeft`), yangi so'z tanishuvi (`introDone`), `twins` (bir xil so'z birga), undo, erkin ko'rishda oraliq uzaymaydi. Orqaga → Takror, u yerda chiqish so'raladi.
- Test variantlari: `farGrams` (o'xshash mavzular chalg'ituvchi bo'lmaydi), so'z mashqida `uzSet` bo'yicha ma'nosi ustma-ust tushganlar chiqarib tashlanadi. Mashq turlari: mc-ko, mc-uz, mc-ls (eshitib), hard, type.
- Tezkor tugmalar (`quickHTML/quickWire`: Hikoyalar, So'zlar mavzu/dars) Takror va Mashq tepasida; `spFrom` — hikoyalardan qaytish joyi.
- So'z yasovchi qo'shimchalar (-장, -원, -하다, 불- …): `AFX` konstantasi (index.html) → papka id `S:<id>`, so'zlar ko bo'yicha yig'iladi (mavjud kartalar ham); yangi so'zlar seed'da papka `t-yasama`, qo'shimcha kartasi id `w-sfx-<id>`. Lug'at guruhi LS libGroup="affix".
- Hikoyalar: har darsga ikkita — `L<n>` (oddiy) va `L<n>b` (`lvl:2`, murakkabroq, 9 gap); `stories[]` da yonma-yon turadi.
- Vaqt iboralari: papka `t-vaqtibora` (⏳, 114 so'z; yangilari id `w-vq…`, note "⏳ …"), `lesson` — ibora uchraydigan dars; darsda uchramaganlarida lesson yo'q (yangi so'z navbatida 63-o'rin). Fasl/ob-havo `t-vaqt` da qoldi.
- Daraja testi: `level.json` (128 savol, har darajaga 32: g12 v8 r6 l6; `o[0]` — to'g'ri javob, `g` — grammatika raqami), bo'lim `DARAJA TESTI` (`lv*`, `renderLV`). Qoida: 10 savoldan 7+ → keyingi daraja; 5–6 → yana 5 savol (15 dan 10+); aks holda to'xtaydi. LS: lvRun (davom), lvHist, lvLast, lvSeen, lvNoL. Tugma `lvBtn()` — tezkor tugmalar ostida.
- Tahlil: bo'lim `TAHLIL VA MASLAHAT` (`an*`, `renderAN`, lv.view="an", tugma `data-anopen`). `guide.json`: `g[]` B1–B2 qisqa qo'llanma (id = level.json savol id), `c{}` grammatika savollari turi (p/z/b/q). Manba: lvLast/lvHist + kartalar + statDays; gap mashqi turlari `~uz/~cloze/~listen/~order` kalitida (`logSub`, umumiy hisobga kirmaydi). LS: anPlan (7 kunlik reja).
- Grammatika ikki qism (LS gPart ib/tk, gTkL daraja): Ibrat darslari (18–62, tegilmaydi; yangi darslar shu yerga qo'shiladi) va TOPIK 1–6 (`T<daraja>-<n>`, num `101.1`…`601.12`, ko'rinishi `gn()` → "3급·5", dars yozuvi `lsn()`). Bo'lim `TOPIK 1–6 qismi` (`isTk`, `tkL`, `tkGo`). TOPIK gaplari `t:"301.5"`, hikoyalar `L301`/`L301b`.
- So'z darajasi: `wlevel.json` {ko(bo'shliqsiz): 1–6}, `tlv(c)`, lug'at guruhi "topik" → papka id `K:<n>`. Manba: Milliy til instituti A/B/C + TOPIK 초급/중급 ro'yxati, 1/2, 3/4, 5/6 bo'linishi so'z chastotasi bo'yicha taxminiy. Yangi so'zlar papkasi `t-topik-yangi` (id `w-tk…`).
- Kompyuter ko'rinishi: `<style>` oxiridagi `kompyuter (1024px+)` bloki (chap menyu, ikki ustun); telefon CSS'iga tegilmaydi. Klaviatura: `kompyuter klaviaturasi` bo'limi (1–6, Enter, /, Esc). Sinxronda `prog` (mergeProg: lvHist, lvLast, lvSeen, stRead, planSt, anPlan, newDay).
- O'zlashtirish testi (foiz): bo'lim `DARAJA BO'YICHA O'ZLASHTIRISH TESTI` (`tx*`, lv.view tx/txs/txq/txr, `data-txopen="<daraja|0>"`). Savollar: daraja grammatikasi `quiz`, `tlv` so'zlari, `exam.json` (68 ta: r/l/v) + `level.json` (r/l/v), TOPIK gaplari. LS: txHist {daraja:[{at,pct,n,sk}]}, txM {kalit:[to'g'ri,vaqt]} (g:/v:/b:/s:), txRun, txN. 80%+ = daraja egallangan.
- Tungi rejim: LS ui.theme auto/light/dark → `html[data-theme=dark]`. CSS'da qattiq rang yozma: fon uchun `var(--paper)` yoki `--b-<hex>`, matn uchun `--t-<hex>` (ikkisi `:root` va `tungi rejim` blokida juft). `--inkbg` — to'q tugma foni. Grammatika bo'limlari LS gPart: rv (takror) / ib / tk (`.gp-tab`). Sozlamalar: `.set-g` akkordeon, ochiq bo'lim LS setOpen.
- TOPIK darajasi: bitta ro'yxat, `tkMap()` {L:{daraja:[mavzular]}, m:{id:[daraja,tartib]}}, `tkNo(g)`; ko'rinishi «2급 13-dars» (`gn`). Ibratda ham bor dars yonida `ibTag` («IB 45.2-dars»). 1급 da 101.x oldin, boshqa darajalarda Ibrat mavzulari oldin. `tkHead` — 3 qadam (darslar, so'zlar, 80%+ test). `gRead(g)` = o'qilgan.
- O'zlashtirish testi v2: javob avtomatik o'tmaydi (`txQView`: raqamlar qatori, Oldingi/Keyingi; `txEnd` — yakunlash sahifasi; javobsiz = xato). Natija `txResView`: hamma savol (Hammasi/Xato/To'g'ri), dars teglari (`x.n` — exam.json/level.json r/l savollarida qo'lda bog'langan grammatika raqamlari), kalit so'zlar `txKW`. So'zlar testi: `lv.m="w"`, `txBuildW`, savol turlari w/u/h, LS txRunW, txNW, txHist["w1".."w6"]; so'z holati umumiy txM "v:".
- Daraja testi endi 6급 gacha (A1–C2): 5–6급 g/v savollari level.json da, v/r/l exam.json dan (`LVB` ikkisini birlashtiradi). Bosqich ichida (`r.b` dan) orqaga/oldinga yurish mumkin, bosqich oxirida `lvNext` tekshiradi, javobsiz = -1.
- Xatolarimni yopish: bo'lim `XATOLARIMNI YOPISH` (`fx*`, lv.view="txx", `[data-fxopen]`). Har test oxirida `fxMark` xatolarni LS `fx` ga yozadi (sinxronda `m` yangisi yutadi). O'qilgani `g.seen`/`c.last` dan aniqlanadi; o'qilgach ertasiga test (`fxState().T`), 1-to'g'ri → 3 kun, 2-to'g'ri → yopildi, xato → qaytadi. Kunlik rejada `fix` bandi (birinchi), LS txRunF (m="f").
- Maslahatdagi so'z tugmalari (`anGo` words/hard/new) sessiya emas, Lug'at ko'rinishidagi ro'yxat ochadi: `openAnList`, `anList`, libFolder "N:<k>" (papka sarlavhalari `.lib-gh`), orqaga → maslahat.
- Takrordan ichkariga kirilganda qaytish: `[data-rvhome]` (sessiya), `gHome` (rejadan ochilgan mavzu), `spFrom="review"`; Takror menyusini qayta bosish ham sessiyani yopadi. Test/xato so'zlari ham `openAnList` ro'yxatida (`anList.lv` — qaytish joyi). `#updBtn` — kompyuterdagi Yangilash (SW update + reload).
- So'z kartalari hech qayerda birdan ochilmaydi (foydalanuvchi talabi): `startSession` → `sessionQueue` + `openAnList(k,nom,emoji,so'zlar,{back,cram})`; kartalar faqat `runSession`/`txLearn` (ro'yxatdagi tugma). Lug'at papkasidan Takrorlash to'g'ridan boshlanadi (ro'yxat allaqachon ko'ringan).
- Qaytish joyi: `spFrom` = "review" yoki `{l,go}` (`spLbl`, `spExit`); so'z mashqida `pr.bk={l,go}` (`prExit`). Yangi kirish joyi qo'shilsa, albatta qaytish joyini ber. Gap mashqi rejadan ham sozlash ekranidan (savollar soni, LS spN) boshlanadi.
- Gap so'zlari: `sentences.json` da `w` = lug'at kalitlari, `dict{kalit:[uz,en]}`; bir so'zning boshqa ma'nosi `so'z#2` kaliti (ko'rsatishda # dan keyingisi olinadi). Yangi gap qo'shilganda `w` ni o'zak boshi bo'yicha moslama (손님 → 손 xatosi bo'lgan): kiwipiepy bilan ajrat va ma'noni gapdagi tarjimaga solishtir.
- 63+ Ibrat darslari: kompakt manba `/home/claude/work/ib/a*.txt` → `build22.py <SEED_ID>` → `gloss22.py yoz` (yangi so'zlar `dd.txt`, kontekst `rr.py`). Konteyner o'chsa JSON'da tahrirla. Id `L63-1`, so'zlar `w-ib…`, papkalar `t-maqol`, `t-sinonim` (keyin `t-hanja`, `t-idioma`). N.1 mavzu matni oxirida darsning barcha so'zlari jadvali; so'z misollari N.1 gap mashqiga kiradi. **101-dars** qo'shilganda TOPIK 1급 `101.x`/`L101` bilan to'qnashadi (faqat 101; 102–110 emas) — avval TOPIK 1급 raqamini ko'chir.
- Qiyin belgisi (★): `c.star` / `g.star` (vaqt, 0 = yo'q; karta bilan sinxronlanadi, applySeed tegmaydi), bo'lim `QIYIN BELGISI`. `starBtn(k,o,big)` + `[data-star]`, `starFirst`, `hardN`, `starDue`, `starHalf` (TOPIK testlarida yarmigacha). Belgilangani: papka/grammatika ro'yxatida, takrorda, mashqda, gap testida birinchi; oraliq 3 kundan oshmaydi. Yig'ma joy `openHub(from)` = libFolder "★" (`data-hub`), gaplari `starSents` (sel "★"; gapi yo'q so'zga karta misoli, `t:"★"`). Qaytish: `hubFrom`, `hubBk()`, `gBk` (grammatika testi), `gHome={l,go}`. Yangi so'z/mavzu ro'yxati qo'shilsa ★ tugma va tartibni ham qo'sh.
- 67–74-darslar qo'shildi (manba `ib/a67.txt`, `a71.txt`; slaydlar foydalanuvchi yuborgan PDF'lardan). Tushuntirish uslubi (foydalanuvchi talabi): «🧠 Ko'z oldingizga keltiring» obrazi + jadval + 🎬 Hayotiy vaziyat + ➕ darsda aytilmagan narsalar + 1 soniyada eslab qolish; juda sodda, yosh bola ham tushunsin. Slayddagi noto'g'ri tarjimalarni to'g'rilab yoz.
- Oldin uchragan so'z yangi darsda takrorlansa, yangi karta ochilmaydi: `seed.les` {ko:[darslar]} → applySeed kartaga `c.les` yozadi; dars papkasi/hikoya/mavzu so'zlari `inL(c,N)` bilan yig'iladi (`c.lesson===N` yozma).
- Kam mashqli mavzular (18.x, 19, 19.1, 55.2, 58.3 …): qo'shimcha gap+savol+hikoya `/home/claude/work/ib/e18.txt` → `build18.py <SEED_ID>` (yozuvlarda `x:1`, hikoyada `t` = mavzu raqami). Tartib: build22 → **build18** → gloss22. Mavzu gaplari `topicSents(num)` = o'z gaplari + shu mavzu ishlatilgan hikoya gaplari; hikoya tugmasi `topicStory(num)`; testga `say` turi (o'zbekcha ma'no → to'g'ri koreyscha gap, 8 tagacha) avtomatik qo'shiladi. Yangi mavzuda kamida 6 gap, 6+ savol va hikoya bo'lsin.
