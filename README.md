<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>قرآنک لرننگ سینٹر</title>
<meta name="description" content="قرآن، تجوید کے قواعد، مخارج، دعائیں، نماز کا طریقہ اور آن لائن داخلہ۔">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Noto+Naskh+Arabic:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#eef2ee; --card:#fbfcfa; --ink:#12302b; --soft:#4a615c; --line:#cdd9d3;
  --gold:#a87a1f; --deep:#0f3d36; --on-deep:#f3efe0;
  --izhar:#2f6aa8; --idgham:#2a7a4b; --iqlab:#b0561a; --ikhfa:#85388c;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#0d1a18; --card:#142623; --ink:#e8efe9; --soft:#a5b9b2; --line:#2a4540;
  --gold:#d8aa4a; --deep:#0a2a25; --on-deep:#f3efe0;
  --izhar:#6fa8e0; --idgham:#5fc088; --iqlab:#e38d4f; --ikhfa:#c783cf;}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:64px}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Noto Naskh Arabic",serif;font-size:1.1rem;line-height:2;
  padding-bottom:env(safe-area-inset-bottom,0px)}
.ar{font-family:"Amiri",serif;font-size:1.7rem;line-height:2.2}
a{color:inherit}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}

nav{position:sticky;top:0;z-index:5;background:var(--deep);display:flex;gap:4px;overflow-x:auto;padding:8px 10px;
  scrollbar-width:none}
nav a{color:var(--on-deep);text-decoration:none;padding:2px 14px;border-radius:99px;white-space:nowrap;font-size:1rem}
nav a:hover{background:rgba(255,255,255,.12)}

header{background:var(--deep);color:var(--on-deep);padding:48px 20px 56px;text-align:center}
header .ar{font-size:2.4rem;margin:0;color:#e9c46a}
header h1{margin:6px 0 8px;font-size:2rem;line-height:1.6}
header p{max-width:34rem;margin:0 auto 22px;opacity:.9}
.btn{display:inline-block;background:#e9c46a;color:#1b2a26;font-weight:700;text-decoration:none;
  padding:6px 22px;border-radius:10px;margin:4px}
.btn.alt{background:transparent;color:var(--on-deep);border:2px solid #e9c46a}

main{max-width:46rem;margin:0 auto;padding:0 16px}
section{padding:40px 0 8px}
h2{font-size:1.7rem;margin:0 0 4px;line-height:1.7}
.lead{color:var(--soft);margin:0 0 20px}

.legend{display:flex;flex-wrap:wrap;gap:8px;margin:0 0 22px}
.legend a{text-decoration:none;font-weight:600;padding:0 14px;border-radius:99px;
  border:2px solid var(--c);color:var(--ink);background:color-mix(in srgb,var(--c) 14%,transparent)}

.rule{background:var(--card);border:1px solid var(--line);border-right:8px solid var(--c);
  border-radius:12px;padding:18px 18px 12px;margin:0 0 18px}
.rule h3{margin:0;font-size:1.35rem;line-height:1.8}
.rule h3 small{font-weight:400;color:var(--soft);font-size:1rem}
.letters{font-family:"Amiri",serif;font-size:1.9rem;letter-spacing:.35em;color:var(--c);font-weight:700;margin:2px 0}
.rule p{margin:4px 0}
.ex{display:flex;flex-wrap:wrap;gap:10px;margin:8px 0 6px}
.ex span{font-family:"Amiri",serif;font-size:1.6rem;padding:0 16px;border-radius:10px;
  background:color-mix(in srgb,var(--c) 12%,transparent);border:1px solid color-mix(in srgb,var(--c) 35%,transparent)}
.note{border-top:1px dashed var(--line);margin-top:10px;padding-top:6px;color:var(--soft);font-size:1rem}

.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
.soon{background:var(--card);border:1px dashed var(--line);border-radius:12px;padding:12px 16px;text-align:center}
.soon b{display:block}
.soon span{color:var(--soft);font-size:.95rem}

.box{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px}
footer{margin-top:48px;background:var(--deep);color:var(--on-deep);text-align:center;padding:24px 16px calc(24px + env(safe-area-inset-bottom,0px));font-size:1rem}
.wa{position:fixed;bottom:calc(16px + env(safe-area-inset-bottom,0px));left:16px;background:#1f9d55;color:#fff;
  text-decoration:none;font-weight:700;padding:4px 18px;border-radius:99px;box-shadow:0 2px 8px rgba(0,0,0,.3);z-index:6}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<nav aria-label="مینو">
  <a href="#home">ہوم</a>
  <a href="#tajweed">تجوید</a>
  <a href="#soon">آنے والے حصے</a>
  <a href="#admission">داخلہ</a>
  <a href="#contact">رابطہ</a>
</nav>

<header id="home">
  <p class="ar">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</p>
  <h1>قرآنک لرننگ سینٹر</h1>
  <p>صحیح تلاوت سیکھیے: تجوید کے قواعد، مخارج، دعائیں، نماز کا طریقہ اور چھ کلمے، آسان اردو میں۔</p>
  <a class="btn" href="#admission">داخلہ لیں</a>
  <a class="btn alt" href="#tajweed">قواعد پڑھیں</a>
</header>

<main>

<section id="tajweed">
  <h2>نون ساکن اور تنوین کے احکام</h2>
  <p class="lead">جب نون ساکن (نْ) یا تنوین (ـً ـٍ ـٌ) کے بعد کوئی حرف آئے تو حرف کے مطابق چار حکم بنتے ہیں۔ ہر حکم کا اپنا رنگ ہے تاکہ یاد رکھنا آسان ہو۔</p>

  <div class="legend">
    <a href="#izhar" style="--c:var(--izhar)">اظہار</a>
    <a href="#idgham" style="--c:var(--idgham)">ادغام</a>
    <a href="#iqlab" style="--c:var(--iqlab)">اقلاب</a>
    <a href="#ikhfa" style="--c:var(--ikhfa)">اخفاء</a>
  </div>

  <article class="rule" id="izhar" style="--c:var(--izhar)">
    <h3>۱۔ اظہار <small>(صاف پڑھنا)</small></h3>
    <p>نون ساکن یا تنوین کے بعد حلق کے چھ حروف میں سے کوئی حرف آئے تو نون کو غنہ کے بغیر، صاف اور واضح پڑھا جاتا ہے۔</p>
    <div class="letters" dir="rtl">ء ہ ع ح غ خ</div>
    <div class="ex"><span>مَنْ آمَنَ</span><span>مِنْ خَيْرٍ</span><span>عَلِيمٌ حَكِيمٌ</span></div>
  </article>

  <article class="rule" id="idgham" style="--c:var(--idgham)">
    <h3>۲۔ ادغام <small>(ملا کر پڑھنا)</small></h3>
    <p>نون ساکن یا تنوین کے بعد ان چھ حروف میں سے کوئی حرف آئے تو نون اگلے حرف میں مل جاتا ہے۔ یہ حروف "یَرْمَلُونَ" میں جمع ہیں۔</p>
    <div class="letters" dir="rtl">ی ر م ل و ن</div>
    <p><b>غنہ کے ساتھ:</b> ی، ن، م، و (حروفِ "ینمو")</p>
    <div class="ex"><span>مَنْ يَقُولُ</span><span>مِنْ وَالٍ</span><span>مِنْ مَالٍ</span></div>
    <p><b>غنہ کے بغیر:</b> ل، ر</p>
    <div class="ex"><span>مِنْ رَبِّهِمْ</span><span>مِنْ لَدُنْهُ</span></div>
    <p class="note">استثنا: اگر نون ساکن اور ادغام والا حرف ایک ہی لفظ میں ہوں تو ادغام نہیں ہوتا، اظہار ہی ہوتا ہے۔ جیسے: دُنْيَا، بُنْيَانٌ، صِنْوَانٌ، قِنْوَانٌ۔</p>
  </article>

  <article class="rule" id="iqlab" style="--c:var(--iqlab)">
    <h3>۳۔ اقلاب <small>(بدل دینا)</small></h3>
    <p>نون ساکن یا تنوین کے بعد حرف "ب" آئے تو نون کو میم سے بدل کر غنہ کے ساتھ چھپا کر پڑھا جاتا ہے۔ ہونٹ ہلکے سے ملتے ہیں۔</p>
    <div class="letters">ب</div>
    <div class="ex"><span>مِنْ بَعْدِ</span><span>سَمِيعٌ بَصِيرٌ</span><span>أَنْبِئْهُمْ</span></div>
  </article>

  <article class="rule" id="ikhfa" style="--c:var(--ikhfa)">
    <h3>۴۔ اخفاء <small>(چھپا کر پڑھنا)</small></h3>
    <p>نون ساکن یا تنوین کے بعد باقی پندرہ حروف میں سے کوئی حرف آئے تو نون کو غنہ کے ساتھ آدھا چھپا کر پڑھا جاتا ہے۔ غنہ تقریباً دو حرکات کے برابر ہوتا ہے۔</p>
    <div class="letters" dir="rtl">ت ث ج د ذ ز س ش ص ض ط ظ ف ق ک</div>
    <div class="ex"><span>مِنْ تَحْتِ</span><span>أَنْتُمْ</span><span>مَنْ كَانَ</span></div>
    <p class="note">یاد رکھنے کا مصرع: صِفْ ذَا ثَنَا كَمْ جَادَ شَخْصٌ قَدْ سَمَا، دُمْ طَيِّبًا زِدْ فِي تُقًى ضَعْ ظَالِمَا</p>
  </article>
</section>

<section id="soon">
  <h2>آنے والے حصے</h2>
  <p class="lead">یہ حصے مرحلہ وار شامل ہوں گے۔</p>
  <div class="grid">
    <div class="soon"><b>میم ساکن</b><span>اخفائے شفوی، ادغام، اظہار</span></div>
    <div class="soon"><b>غنہ</b><span>مشدد نون اور میم</span></div>
    <div class="soon"><b>حروفِ مدّہ اور مد</b><span>طبعی، متصل، منفصل، لازم</span></div>
    <div class="soon"><b>مخارج</b><span>جوف، حلق، لسان، شفتین، خیشوم</span></div>
    <div class="soon"><b>دعائیں</b><span>عربی، ترجمہ، آڈیو</span></div>
    <div class="soon"><b>نماز کا طریقہ</b><span>وضو سے سلام تک</span></div>
    <div class="soon"><b>چھ کلمے</b><span>متن، ترجمہ، تلفظ</span></div>
  </div>
</section>

<section id="admission">
  <h2>داخلہ</h2>
  <p class="lead">کورسز: ناظرہ، تجوید، حفظ۔ نیچے دیے گئے فارم کو پُر کریں، ہم آپ سے رابطہ کریں گے۔</p>
  <div class="box">
    <a class="btn" style="background:var(--deep);color:var(--on-deep)" href="https://forms.gle/YOUR_FORM_LINK" target="_blank" rel="noopener">داخلہ فارم کھولیں</a>
    <p style="margin:8px 0 0;color:var(--soft);font-size:1rem">فارم میں نام، عمر، شہر، موبائل نمبر، کورس اور وقت کی پسند پوچھی جاتی ہے۔</p>
  </div>
</section>

<section id="contact">
  <h2>رابطہ</h2>
  <div class="box">
    <p style="margin:0">واٹس ایپ: <a href="https://wa.me/92XXXXXXXXXX" dir="ltr">+92 XXX XXXXXXX</a></p>
    <p style="margin:0">یوٹیوب: <a href="https://youtube.com/@YOUR_CHANNEL" dir="ltr" target="_blank" rel="noopener">@YOUR_CHANNEL</a></p>
  </div>
</section>

</main>

<footer>© قرآنک لرننگ سینٹر۔ تمام مواد کسی مستند قاری کی نگرانی میں پڑھیں۔</footer>
<a class="wa" href="https://wa.me/92XXXXXXXXXX">واٹس ایپ</a>

</body>
</html>
