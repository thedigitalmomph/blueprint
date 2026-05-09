# blueprint
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0"/>
<meta name="theme-color" content="#3D1F12"/>
<meta name="description" content="The Digital Mom Blueprint — Kumita online as a stay-at-home mom. No camera, no experience, no laptop needed. P199 lang, isang beses bayad."/>
<meta property="og:title" content="The Digital Mom Blueprint 🌸"/>
<meta property="og:description" content="Earn online as a stay-at-home mom. P199 lang. No camera. No experience. 30 minutes a day."/>
<meta property="og:type" content="website"/>
<title>The Digital Mom Blueprint — Kumita Online as a Nanay 🌸</title>

<style>
/* ─── RESET ──────────────────────────────────────────────── */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;-webkit-text-size-adjust:100%}
img{max-width:100%;display:block}
a{text-decoration:none}
button{border:none;cursor:pointer;font-family:inherit}

/* ─── TOKENS ─────────────────────────────────────────────── */
:root{
  --cr: #FDF6EE;
  --bl: #F2D9CC;
  --ro: #C9735A;
  --dr: #8B3A2A;
  --te: #D4623E;
  --br: #3D1F12;
  --mu: #7A5C50;
  --lm: #B89A8E;
  --go: #C49A52;
  --wh: #FFFFFF;
  --gr: #4A7C59;
  --lg: #E8F2EB;
  --ow: #FAF3EC;
  --ink:#1A0A04;

  --fs-xs:12px; --fs-sm:14px; --fs-base:16px;
  --fs-md:18px; --fs-lg:22px; --fs-xl:28px;
  --fs-2xl:36px; --fs-3xl:48px;

  --r-sm:10px; --r-md:16px; --r-lg:22px; --r-xl:32px;
  --shadow: 0 4px 24px rgba(61,31,18,.10);
  --shadow-lg: 0 8px 48px rgba(61,31,18,.16);
}

/* ─── BASE ───────────────────────────────────────────────── */
body{
  background:var(--cr);
  color:var(--br);
  font-family: 'Georgia', 'Times New Roman', serif;
  font-size:var(--fs-base);
  line-height:1.75;
  overflow-x:hidden;
}
.sans{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif}
h1,h2,h3,h4{line-height:1.2;font-family:'Georgia','Times New Roman',serif}
p{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;line-height:1.75}

/* ─── LAYOUT ─────────────────────────────────────────────── */
.wrap{width:100%;max-width:860px;margin:0 auto;padding:0 18px}
.wrap-wide{width:100%;max-width:1080px;margin:0 auto;padding:0 18px}
.section{padding:56px 0}
.s-cream{background:var(--cr)}
.s-white{background:var(--wh)}
.s-blush{background:var(--bl)}
.s-brown{background:var(--br)}
.s-off{background:var(--ow)}
.s-terra{background:var(--te)}

/* ─── ANNOUNCE BAR ───────────────────────────────────────── */
#announce{
  background:var(--br);
  color:var(--bl);
  text-align:center;
  padding:9px 16px;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);
  font-weight:600;
  letter-spacing:.06em;
}
#announce em{color:var(--go);font-style:normal;font-weight:700}

/* ─── HERO ───────────────────────────────────────────────── */
#hero{
  background:var(--br);
  padding:60px 18px 70px;
  text-align:center;
  position:relative;
  overflow:hidden;
}
#hero::before{
  content:'';position:absolute;inset:0;pointer-events:none;
  background:
    radial-gradient(ellipse 60% 60% at 20% 10%,rgba(196,154,82,.14),transparent),
    radial-gradient(ellipse 50% 50% at 80% 90%,rgba(212,98,62,.12),transparent);
}
.hero-chip{
  display:inline-block;
  border:1px solid var(--go);color:var(--go);
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:10px;font-weight:700;letter-spacing:.18em;text-transform:uppercase;
  padding:5px 16px;border-radius:20px;margin-bottom:24px;
}
#hero h1{
  font-size:clamp(28px,7vw,58px);
  font-weight:900;color:var(--wh);
  max-width:820px;margin:0 auto 10px;
}
#hero h1 em{color:var(--go);font-style:italic}
.hero-sub{
  font-size:clamp(15px,3vw,20px);
  color:var(--bl);max-width:620px;margin:0 auto 36px;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-weight:300;
}
.price-pill{
  display:inline-block;
  background:rgba(255,255,255,.07);
  border:1px solid rgba(196,154,82,.4);
  border-radius:var(--r-lg);
  padding:20px 36px;
  margin-bottom:28px;
}
.price-was{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--lm);
  text-decoration:line-through;letter-spacing:.05em;
}
.price-now{
  font-size:clamp(44px,10vw,60px);
  font-weight:900;color:var(--go);
  line-height:1.05;
}
.price-save{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);color:#7EBF8E;
  font-weight:600;margin-top:4px;
}

/* ─── BUTTONS ────────────────────────────────────────────── */
.btn{
  display:inline-block;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-base);font-weight:700;
  padding:16px 36px;border-radius:50px;
  letter-spacing:.03em;
  transition:transform .18s,filter .18s,box-shadow .18s;
  white-space:nowrap;text-align:center;cursor:pointer;
}
.btn:active{transform:scale(.97)}
.btn-terra{background:var(--te);color:var(--wh);box-shadow:0 4px 20px rgba(212,98,62,.35)}
.btn-terra:hover{filter:brightness(1.08);box-shadow:0 6px 28px rgba(212,98,62,.45)}
.btn-white{background:var(--wh);color:var(--te);box-shadow:0 4px 20px rgba(0,0,0,.15)}
.btn-white:hover{filter:brightness(.97)}
.btn-green{background:var(--gr);color:var(--wh);box-shadow:0 4px 20px rgba(74,124,89,.35)}
.btn-green:hover{filter:brightness(1.08)}
.btn-gold{background:var(--go);color:var(--br);box-shadow:0 4px 20px rgba(196,154,82,.4)}
.btn-gold:hover{filter:brightness(1.06)}
.btn-sm{font-size:var(--fs-sm);padding:12px 26px}
.btn-full{display:block;width:100%}

.hero-note{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);color:var(--lm);margin-top:12px;
}

/* ─── TRUST STRIP ────────────────────────────────────────── */
#trust{
  background:var(--wh);
  border-top:1px solid var(--bl);border-bottom:1px solid var(--bl);
  padding:18px;
}
.trust-row{
  display:flex;flex-wrap:wrap;justify-content:center;gap:10px;
}
.trust-chip{
  background:var(--ow);border:1px solid var(--bl);
  border-radius:40px;padding:7px 16px;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);font-weight:600;color:var(--mu);
}

/* ─── SECTION LABELS ─────────────────────────────────────── */
.eyebrow{
  display:block;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:10px;font-weight:700;letter-spacing:.18em;text-transform:uppercase;
  color:var(--ro);margin-bottom:12px;
}
.s-brown .eyebrow{color:var(--go)}
.divider{width:44px;height:3px;background:var(--go);border-radius:2px;margin:18px auto}

/* ─── PAIN GRID ──────────────────────────────────────────── */
.pain-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
  gap:16px;margin-top:36px;
}
.pain-card{
  background:var(--wh);border-radius:var(--r-md);
  padding:22px;border-left:4px solid var(--ro);
}
.pain-card .icon{font-size:24px;margin-bottom:8px}
.pain-card strong{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-base);color:var(--br);display:block;margin-bottom:6px;
}
.pain-card p{font-size:var(--fs-sm);color:var(--mu)}

/* ─── BIG QUOTE ──────────────────────────────────────────── */
.big-q{
  font-size:clamp(20px,4vw,34px);
  font-style:italic;text-align:center;
  max-width:700px;margin:0 auto;color:var(--br);line-height:1.45;
}
.big-q em{color:var(--ro);font-style:normal}

/* ─── WHAT GRID ──────────────────────────────────────────── */
.what-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:40px;margin-top:36px;align-items:start;
}
@media(max-width:640px){.what-grid{grid-template-columns:1fr}}

.check-list{list-style:none;margin:18px 0}
.check-list li{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--br);
  padding:9px 0 9px 28px;position:relative;
  border-bottom:1px solid rgba(0,0,0,.05);
}
.check-list li::before{content:'✓';position:absolute;left:0;color:var(--gr);font-weight:700}

.cross-list{list-style:none;margin:18px 0}
.cross-list li{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--mu);
  padding:8px 0 8px 28px;position:relative;
}
.cross-list li::before{content:'✕';position:absolute;left:0;color:var(--ro);font-weight:700}

.hi-box{
  background:var(--bl);border-left:5px solid var(--ro);
  border-radius:var(--r-md);padding:24px 28px;margin:24px 0;
}
.hi-box p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-base);color:var(--br);
}

/* ─── STEPS ──────────────────────────────────────────────── */
.steps{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:20px;margin-top:40px;
}
.step-card{
  background:var(--wh);border-radius:var(--r-lg);
  padding:32px 24px;text-align:center;
  border:1px solid var(--bl);box-shadow:var(--shadow);
}
.step-num{
  width:52px;height:52px;border-radius:50%;
  background:var(--br);color:var(--go);
  font-size:22px;font-weight:900;
  display:flex;align-items:center;justify-content:center;
  margin:0 auto 18px;
}
.step-card h3{font-size:var(--fs-md);margin-bottom:10px;color:var(--br)}
.step-card p{font-size:var(--fs-sm);color:var(--mu)}

/* ─── TESTIMONIALS ───────────────────────────────────────── */
.testi-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
  gap:20px;margin-top:40px;
}
.testi-card{
  background:var(--wh);border-radius:var(--r-md);
  padding:28px;border:1px solid var(--bl);
  position:relative;box-shadow:var(--shadow);
}
.testi-card::before{
  content:'\201C';
  font-size:64px;color:var(--bl);line-height:1;
  position:absolute;top:8px;left:16px;
}
.stars{color:var(--go);font-size:var(--fs-sm);letter-spacing:2px;margin-bottom:4px}
.testi-text{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--br);font-style:italic;
  padding-top:22px;margin-bottom:16px;line-height:1.7;
}
.testi-name{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-weight:700;font-size:var(--fs-sm);color:var(--ro);
}
.testi-role{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);color:var(--mu);
}

/* ─── ABOUT ──────────────────────────────────────────────── */
.about-inner{
  display:grid;grid-template-columns:180px 1fr;
  gap:36px;align-items:start;
}
@media(max-width:560px){.about-inner{grid-template-columns:1fr}}
.avatar{
  width:160px;height:160px;border-radius:50%;
  background:var(--bl);border:5px solid var(--wh);
  display:flex;align-items:center;justify-content:center;
  font-size:60px;overflow:hidden;flex-shrink:0;box-shadow:var(--shadow);
}

/* ─── PRODUCT BOX ────────────────────────────────────────── */
.product-main{
  background:var(--br);border-radius:var(--r-lg);
  padding:36px;color:var(--cr);margin-bottom:20px;
  box-shadow:var(--shadow-lg);
}
.product-main h3{font-size:var(--fs-lg);color:var(--go);margin-bottom:12px}
.product-main p{color:var(--bl);font-size:var(--fs-sm);margin-bottom:18px}
.feat-list{list-style:none}
.feat-list li{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--cr);
  padding:8px 0 8px 24px;position:relative;
  border-bottom:1px solid rgba(255,255,255,.07);
}
.feat-list li::before{content:'→';position:absolute;left:0;color:var(--go)}

/* ─── BONUS GRID ─────────────────────────────────────────── */
.bonus-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
  gap:16px;
}
.bonus-card{
  background:var(--wh);border-radius:var(--r-md);
  padding:24px;border:1px solid var(--bl);box-shadow:var(--shadow);
}
.bonus-tag{
  display:inline-block;background:var(--bl);color:var(--dr);
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:10px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;
  padding:3px 12px;border-radius:20px;margin-bottom:12px;
}
.bonus-card h4{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-base);font-weight:700;margin-bottom:8px;color:var(--br);
}
.bonus-card p{font-size:var(--fs-sm);color:var(--mu)}
.bonus-val{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);color:var(--ro);font-weight:700;margin-top:10px;
}

/* ─── VALUE TABLE ────────────────────────────────────────── */
.val-table{width:100%;border-collapse:collapse;margin:24px 0}
.val-table tr{border-bottom:1px solid var(--bl)}
.val-table td{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  padding:11px 8px;font-size:var(--fs-sm);
}
.val-table td:last-child{text-align:right;color:var(--ro);font-weight:600}
.val-total{
  background:var(--br);color:var(--cr);border-radius:var(--r-sm);
  padding:18px 24px;display:flex;justify-content:space-between;align-items:center;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-base);font-weight:600;
}
.val-price{font-size:var(--fs-xl);color:var(--go);font-weight:900}
.val-your{
  text-align:center;margin-top:18px;
}
.val-your p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--mu);margin-bottom:4px;
}
.val-big{
  font-size:clamp(44px,10vw,60px);color:var(--te);font-weight:900;line-height:1;
}

/* ─── GUARANTEE ──────────────────────────────────────────── */
.guarantee{
  background:var(--wh);border:2px solid var(--gr);
  border-radius:var(--r-xl);padding:44px 32px;
  text-align:center;max-width:600px;margin:0 auto;
  box-shadow:var(--shadow);
}
.g-icon{
  width:72px;height:72px;border-radius:50%;
  background:var(--lg);display:flex;align-items:center;justify-content:center;
  margin:0 auto 18px;font-size:32px;
}
.guarantee h3{font-size:var(--fs-lg);color:var(--gr);margin-bottom:12px}
.guarantee p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--mu);margin-bottom:10px;
}
.g-ok{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--gr);font-weight:700;
}

/* ─── CHECKOUT PLATFORMS ─────────────────────────────────── */
.platform-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
  gap:18px;max-width:580px;margin:0 auto;
}
.platform-card{
  background:rgba(255,255,255,.07);
  border:1px solid rgba(196,154,82,.4);
  border-radius:var(--r-lg);
  padding:30px 24px;text-align:center;
}
.platform-card .p-icon{font-size:36px;margin-bottom:14px}
.platform-card h4{
  color:var(--go);font-size:var(--fs-lg);margin-bottom:8px;
}
.platform-card p{
  color:var(--bl);font-size:var(--fs-xs);line-height:1.7;margin-bottom:20px;
}
.trust-icons{
  display:flex;flex-wrap:wrap;justify-content:center;gap:18px;
  background:rgba(255,255,255,.05);
  border:1px solid rgba(196,154,82,.2);
  border-radius:var(--r-md);padding:18px;margin-top:28px;
}
.trust-ico{text-align:center}
.trust-ico .i{font-size:20px;display:block;margin-bottom:4px}
.trust-ico span{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:10px;font-weight:600;color:var(--bl);display:block;
}
.platform-note{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--bl);text-align:center;margin-top:20px;
}
.platform-note strong{color:var(--go)}

/* ─── ORDER STEPS ────────────────────────────────────────── */
.order-steps{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:18px;margin-top:36px;
}
.order-step{text-align:center}
.order-num{
  width:44px;height:44px;border-radius:50%;
  background:var(--go);color:var(--br);
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-md);font-weight:700;
  display:flex;align-items:center;justify-content:center;margin:0 auto 12px;
}
.order-step p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--bl);
}
.order-step strong{color:var(--go)}

/* ─── FAQ ────────────────────────────────────────────────── */
.faq-item{border-bottom:1px solid var(--bl);padding:20px 0}
.faq-q{
  font-size:var(--fs-base);color:var(--br);
  cursor:pointer;display:flex;
  justify-content:space-between;align-items:center;gap:12px;
  font-family:'Georgia','Times New Roman',serif;
}
.faq-arr{
  width:28px;height:28px;border-radius:50%;flex-shrink:0;
  background:var(--bl);
  display:flex;align-items:center;justify-content:center;
  font-size:12px;transition:transform .25s,background .25s;
}
.faq-a{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--mu);
  padding-top:12px;max-height:0;overflow:hidden;
  transition:max-height .35s ease,padding .25s;
}
.faq-item.open .faq-a{max-height:300px;padding-top:12px}
.faq-item.open .faq-arr{transform:rotate(180deg);background:var(--br);color:var(--cr)}

/* ─── CTA SECTION ────────────────────────────────────────── */
#final-cta{
  background:var(--br);
  padding:72px 18px;text-align:center;
  position:relative;overflow:hidden;
}
#final-cta::before{
  content:'';position:absolute;inset:0;pointer-events:none;
  background:radial-gradient(ellipse at center,rgba(196,154,82,.1),transparent 65%);
}
#final-cta h2{color:var(--cr);font-size:clamp(24px,5vw,44px);margin-bottom:12px}
#final-cta h2 em{color:var(--go)}
#final-cta p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  color:var(--bl);font-size:var(--fs-base);
  margin-bottom:32px;max-width:520px;margin-left:auto;margin-right:auto;
}
.closing-quote{
  margin-top:48px;border-top:1px solid rgba(255,255,255,.1);padding-top:36px;
}
.closing-quote p{
  color:var(--go);font-size:clamp(16px,3vw,22px);
  font-style:italic;max-width:580px;margin:0 auto;line-height:1.55;
}
.closing-quote small{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-sm);color:var(--mu);display:block;margin-top:10px;
}

/* ─── FOOTER ─────────────────────────────────────────────── */
footer{
  background:var(--ink);color:var(--mu);
  text-align:center;padding:28px 18px;
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  font-size:var(--fs-xs);line-height:1.8;
}
footer a{color:var(--mu)}

/* ─── STICKY BAR ─────────────────────────────────────────── */
#sticky{
  position:fixed;bottom:0;left:0;right:0;
  background:var(--br);
  border-top:1px solid rgba(196,154,82,.3);
  padding:12px 16px;
  display:flex;justify-content:center;align-items:center;gap:14px;
  z-index:1000;
  transform:translateY(100%);
  transition:transform .3s ease;
}
#sticky.show{transform:translateY(0)}
#sticky p{
  font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  color:var(--bl);font-size:var(--fs-sm);
}
@media(max-width:480px){#sticky p{display:none}}

/* ─── REVEAL ─────────────────────────────────────────────── */
.rv{opacity:0;transform:translateY(22px);transition:opacity .55s,transform .55s}
.rv.in{opacity:1;transform:translateY(0)}

/* ─── MOBILE FIXES ───────────────────────────────────────── */
@media(max-width:480px){
  .section{padding:44px 0}
  .product-main{padding:24px}
  .guarantee{padding:32px 20px}
  .val-total{flex-direction:column;gap:6px;text-align:center}
  .btn{font-size:var(--fs-sm);padding:15px 28px}
  .trust-icons{gap:12px}
  #sticky{padding:10px 12px;gap:10px}
}
@media(max-width:360px){
  #hero h1{font-size:26px}
  .price-now{font-size:40px}
}
</style>
</head>
<body>

<!-- ANNOUNCE BAR -->
<div id="announce" class="sans">
  ⏳ Limited-Time Offer — <em>Save ₱2,800 Today</em> — Only ₱199 While Slots Last
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-chip">Introducing · The Digital Mom Blueprint</div>
  <h1>Finally, <em>A Simple Way</em> for Stay-at-Home Moms to Earn Online</h1>
  <p class="hero-sub">
    The step-by-step blueprint helping Filipino moms build real digital income from their phone — during nap time, after bedtime, or in between chores.
  </p>
  <div class="price-pill">
    <div class="price-was sans">Regular Price: ₱2,999</div>
    <div class="price-now">₱199</div>
    <div class="price-save sans">✓ You're saving ₱2,800 today</div>
  </div>
  <br/>
  <a href="#order" class="btn btn-terra">Get Instant Access Now →</a>
  <p class="hero-note sans">🔒 One-time payment · No monthly fees · Instant digital access</p>
</section>

<!-- TRUST STRIP -->
<div id="trust">
  <div class="trust-row">
    <span class="trust-chip">👩‍👧 Trusted by 1,000+ Moms</span>
    <span class="trust-chip">⭐ 4.9/5 Rating</span>
    <span class="trust-chip">💳 One-Time ₱199</span>
    <span class="trust-chip">✅ 7-Day Guarantee</span>
    <span class="trust-chip">📱 Phone Only</span>
  </div>
</div>

<!-- PAIN -->
<section class="section s-off">
  <div class="wrap">
    <span class="eyebrow rv">Sound Familiar?</span>
    <h2 class="rv" style="font-size:clamp(22px,4vw,38px);max-width:680px">
      You're the heart of the home — but you want to be more than that.
    </h2>
    <div class="divider"></div>
    <p class="rv sans" style="color:var(--mu);max-width:680px;margin-bottom:8px">
      You love your family. You chose to stay home. But deep inside, you wish you had your own source of income — something that's yours, that doesn't require asking anyone for grocery money or feeling like a burden.
    </p>
    <div class="pain-grid">
      <div class="pain-card rv">
        <div class="icon">😮‍💨</div>
        <strong>Walang sariling kita</strong>
        <p>Every peso comes from your husband. You want financial independence — even a little — without leaving the kids.</p>
      </div>
      <div class="pain-card rv">
        <div class="icon">😰</div>
        <strong>Hindi mo alam san magsimula</strong>
        <p>You've tried "online business" tips but they're confusing, too expensive, or require tons of followers.</p>
      </div>
      <div class="pain-card rv">
        <div class="icon">😔</div>
        <strong>Wala kang oras para sa sarili</strong>
        <p>Between chores, breastfeeding, and running after toddlers — you barely get 30 minutes to breathe.</p>
      </div>
      <div class="pain-card rv">
        <div class="icon">📸</div>
        <strong>Ayaw mong magpakita online</strong>
        <p>You've thought about selling content — pero natatakot kang ma-judge or maging "influencer" type.</p>
      </div>
    </div>
  </div>
</section>

<!-- BIG QUOTE -->
<section class="section s-white" style="padding:44px 18px">
  <div class="wrap">
    <p class="big-q rv">
      "What if being a full-time mom <em>and</em> earning online weren't two different things — but the same life?"
    </p>
  </div>
</section>

<!-- WHAT IS IT -->
<section class="section s-blush">
  <div class="wrap">
    <span class="eyebrow rv">What is The Digital Mom Blueprint?</span>
    <div class="what-grid">
      <div class="rv">
        <h2 style="font-size:clamp(22px,3.5vw,34px);margin-bottom:14px">
          The complete earning system built for moms — not influencers.
        </h2>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm);margin-bottom:12px">
          The Digital Mom Blueprint is a proven, step-by-step system showing you exactly how to create and sell simple digital products from your phone — no experience, no camera, no huge following required.
        </p>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm)">
          This isn't MLM. It's not "pa-like, pa-share." It's a real, behind-the-scenes digital business that runs while you're putting the kids to sleep.
        </p>
        <ul class="check-list" style="margin-top:18px">
          <li>Build a quiet digital income stream from your phone</li>
          <li>Sell products even while you're cooking or nursing</li>
          <li>Earn your first sale within your first week</li>
          <li>Own something 100% yours — no boss, no quota</li>
          <li>Work 30 minutes a day and still see results</li>
        </ul>
      </div>
      <div class="rv">
        <h4 class="sans" style="font-size:var(--fs-base);color:var(--ro);margin-bottom:10px;font-weight:700">Hindi na kailangan:</h4>
        <ul class="cross-list">
          <li>Mag-vlog o lumabas sa camera</li>
          <li>Mag-recruit ng tao para kumita</li>
          <li>Mag-invest ng malaking puhunan</li>
          <li>Maging techie o matalino sa computer</li>
          <li>Mayroon laptop — phone mo na ang sapat</li>
          <li>Maging "influencer" or sikat online</li>
        </ul>
        <div class="hi-box" style="margin-top:20px">
          <p><strong>Ito ay para sa inyo —</strong> mga nanay, ina, asawa, at ate na naghahanap ng paraan para kumita nang hindi kailangang lisanin ang pamilya.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="section s-white">
  <div class="wrap">
    <span class="eyebrow rv" style="text-align:center;display:block">How It Works</span>
    <h2 class="rv" style="font-size:clamp(22px,4vw,40px);text-align:center">
      Three simple steps to your first digital sale
    </h2>
    <div class="divider"></div>
    <div class="steps">
      <div class="step-card rv">
        <div class="step-num">1</div>
        <h3>Set Up Your Digital Store</h3>
        <p>Follow our 15-minute setup guide to launch your own digital storefront — no website needed, no coding, no monthly fees. Just a phone and the right template.</p>
      </div>
      <div class="step-card rv">
        <div class="step-num">2</div>
        <h3>Post with Ready-Made Content</h3>
        <p>Use our plug-and-play caption templates and AI prompt pack to create posts that attract buyers — in Tagalog, Taglish, or however you naturally talk.</p>
      </div>
      <div class="step-card rv">
        <div class="step-num">3</div>
        <h3>Collect Payments Quietly</h3>
        <p>Receive GCash payments straight to your wallet — no credit card setup, no complicated apps. Makatanggap ka ng bayad habang natutulog ang mga bata.</p>
      </div>
    </div>
  </div>
</section>

<!-- WHY IT WORKS -->
<section class="section s-brown">
  <div class="wrap">
    <span class="eyebrow rv">Why This Works</span>
    <h2 class="rv" style="color:var(--cr);font-size:clamp(22px,3.5vw,36px);margin-bottom:18px">
      Most "earn online" courses were designed for single, tech-savvy 20-somethings.
    </h2>
    <p class="sans rv" style="color:var(--bl);font-size:var(--fs-base);margin-bottom:20px">
      Not for a nanay who's already juggling 10 things at once. That's exactly why most moms give up — not because they're not smart enough, but because the system wasn't built for them.
    </p>
    <div class="hi-box rv" style="background:rgba(255,255,255,.07);border-left-color:var(--go)">
      <p style="color:var(--cr)">The Digital Mom Blueprint works because it's built around <strong style="color:var(--go)">your actual life</strong> — stolen moments between feeds, chores, and school runs. Every step is designed to fit into a 30-minute window, not a 4-hour deep work session.</p>
    </div>
    <p class="sans rv" style="color:var(--bl);font-size:var(--fs-sm)">
      We use a simple combination of <strong style="color:var(--go)">done-for-you digital products + AI content tools + a proven posting system</strong> to help you build momentum — without burning out, without showing your face, and without needing anyone's permission.
    </p>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="section s-off">
  <div class="wrap-wide">
    <span class="eyebrow rv" style="text-align:center;display:block">Real Moms. Real Results.</span>
    <h2 class="rv" style="font-size:clamp(22px,4vw,36px);text-align:center">
      Here's what happened when they finally took the step
    </h2>
    <div class="testi-grid">
      <div class="testi-card rv">
        <div class="stars">★★★★★</div>
        <p class="testi-text">"I made my first ₱750 sale in 4 days! Nag-aalaga pa ko sa aking 2 taong gulang na anak. Hindi ako naniniwala na kaya kong kumita nang walang trabaho. Sabi ko nga sa asawa ko — kaya ko pala 'to!"</p>
        <div class="testi-name">Maricel G.</div>
        <div class="testi-role">Stay-at-home mom, Laguna</div>
      </div>
      <div class="testi-card rv">
        <div class="stars">★★★★★</div>
        <p class="testi-text">"I was scared na scam ulit 'to. But for ₱199, I figured what do I have to lose? Na-setup ko sa isang araw. Nagkaroon ako ng ₱1,200 sa first week pa lang. Sobrang worth it."</p>
        <div class="testi-name">Jennelyn R.</div>
        <div class="testi-role">Full-time nanay of 3, Cebu</div>
      </div>
      <div class="testi-card rv">
        <div class="stars">★★★★★</div>
        <p class="testi-text">"Ang pinaka-maganda dito — walang camera. I hate going on video pero yung system na 'to works. Kumikita ako nang tahimik lang. My husband couldn't believe it when I showed him my GCash history."</p>
        <div class="testi-name">Ana Marie T.</div>
        <div class="testi-role">Breastfeeding mom, Nueva Ecija</div>
      </div>
      <div class="testi-card rv">
        <div class="stars">★★★★★</div>
        <p class="testi-text">"Nag-try na ako ng networking, dropshipping, lahat — di naging successful. 'To lang ang nag-work para sa akin. Super simple, super clear ang steps. Kahit hindi ko alam ang tech — natuto agad."</p>
        <div class="testi-name">Cristina L.</div>
        <div class="testi-role">Housewife, Batangas</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="section s-white">
  <div class="wrap">
    <span class="eyebrow rv">About Your Guide</span>
    <div class="about-inner">
      <div class="rv" style="display:flex;justify-content:center">
        <div class="avatar">👩‍💻</div>
      </div>
      <div class="rv">
        <h2 style="font-size:clamp(22px,3vw,32px);margin-bottom:12px">
          Hi, I'm The Digital Mom.
        </h2>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm);margin-bottom:12px">
          I'm a stay-at-home mom who — a few years ago — felt trapped. I loved being home with my kids, but I hated feeling financially dependent. I tried everything: buy-and-sell, dropshipping, networking — and I failed at most of them.
        </p>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm);margin-bottom:12px">
          Then I discovered digital products. No inventory. No deliveries. No MLM. Just create once, sell forever — from my phone, while my kids napped.
        </p>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm);margin-bottom:12px">
          Within my first month, I earned ₱8,400. Nothing life-changing — but it was <em>mine</em>. That feeling of sending my husband a GCash transfer for the first time? Walang kapalit 'yan.
        </p>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-sm)">
          I built The Digital Mom Blueprint so that every nanay who is ready to start — but doesn't know how — has a clear, proven path forward. You don't need experience. You just need this blueprint and 30 minutes a day.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- WHAT'S INSIDE -->
<section class="section s-off">
  <div class="wrap">
    <span class="eyebrow rv" style="text-align:center;display:block">What's Inside</span>
    <h2 class="rv" style="font-size:clamp(22px,4vw,38px);text-align:center">
      Everything you need to launch — starting today
    </h2>
    <div class="divider"></div>
    <div style="margin-top:36px">
      <div class="product-main rv">
        <h3>📘 The Digital Mom Blueprint (₱1,999 Value)</h3>
        <p>The complete, step-by-step system for building your digital product income from scratch. Designed for moms — not marketers.</p>
        <ul class="feat-list">
          <li>The <strong>"Mom-Proof" digital product formula</strong> — what to sell and why it practically sells itself</li>
          <li>How to set up your store in <strong>one afternoon</strong> — no website, no tech skills needed</li>
          <li>The <strong>30-minute daily routine</strong> that builds steady income around your family schedule</li>
          <li>The exact pricing strategy that makes buyers say yes immediately</li>
          <li>How to get your first sale even if you have zero followers</li>
        </ul>
      </div>
      <div class="bonus-grid">
        <div class="bonus-card rv">
          <span class="bonus-tag">Bonus #1</span>
          <h4>🗂️ Quick-Start Checklist</h4>
          <p>From setup to first sale — no guessing what to do next.</p>
          <div class="bonus-val">Valued at ₱699</div>
        </div>
        <div class="bonus-card rv">
          <span class="bonus-tag">Bonus #2</span>
          <h4>✍️ 60 Caption Templates</h4>
          <p>Scroll-stopping Taglish captions — copy, tweak, and post.</p>
          <div class="bonus-val">Valued at ₱899</div>
        </div>
        <div class="bonus-card rv">
          <span class="bonus-tag">Bonus #3</span>
          <h4>🤖 45 AI Prompt Pack</h4>
          <p>ChatGPT prompts that generate your posts in seconds.</p>
          <div class="bonus-val">Valued at ₱999</div>
        </div>
        <div class="bonus-card rv">
          <span class="bonus-tag">Bonus #4</span>
          <h4>💬 Mom Earner Community</h4>
          <p>Private group of moms on the same journey — share wins, ask questions.</p>
          <div class="bonus-val">Valued at ₱799</div>
        </div>
        <div class="bonus-card rv">
          <span class="bonus-tag">Bonus #5</span>
          <h4>📊 GCash Income Tracker</h4>
          <p>Track daily earnings, goals, and progress — simple and clear.</p>
          <div class="bonus-val">Valued at ₱499</div>
        </div>
        <div class="bonus-card rv">
          <span class="bonus-tag">Special Bonus</span>
          <h4>🎁 Resell Rights Included</h4>
          <p>Resell this blueprint to other moms and keep 100% of the earnings.</p>
          <div class="bonus-val">Priceless</div>
        </div>
      </div>

      <div class="rv" style="background:var(--wh);border-radius:var(--r-md);padding:28px;margin-top:24px;border:1px solid var(--bl)">
        <table class="val-table">
          <tr><td>📘 The Digital Mom Blueprint</td><td>₱1,999</td></tr>
          <tr><td>🗂️ Quick-Start Checklist</td><td>₱699</td></tr>
          <tr><td>✍️ 60 Caption Templates</td><td>₱899</td></tr>
          <tr><td>🤖 AI Prompt Pack</td><td>₱999</td></tr>
          <tr><td>💬 Community Access</td><td>₱799</td></tr>
          <tr><td>📊 GCash Income Tracker</td><td>₱499</td></tr>
          <tr><td>🎁 Resell Rights</td><td>Priceless</td></tr>
        </table>
        <div class="val-total">
          <span>Total Value</span>
          <span class="val-price">₱5,894+</span>
        </div>
        <div class="val-your">
          <p>Your price today — one time, no tricks:</p>
          <div class="val-big">₱199</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- MID CTA -->
<section class="section s-terra" style="padding:44px 18px;text-align:center" id="order">
  <div class="wrap">
    <h2 class="rv" style="color:var(--wh);font-size:clamp(22px,4vw,38px);margin-bottom:10px">
      Ready to start earning as a Digital Mom?
    </h2>
    <p class="sans rv" style="color:rgba(255,255,255,.85);margin-bottom:28px">
      Get instant access to everything for just ₱199 — today only.
    </p>
    <a href="#checkout" class="btn btn-white rv">Yes! I Want This Now →</a>
  </div>
</section>

<!-- GUARANTEE -->
<section class="section s-white">
  <div class="wrap">
    <div class="guarantee rv">
      <div class="g-icon">🛡️</div>
      <h3>100% Money-Back Guarantee</h3>
      <div class="divider"></div>
      <p>Try the entire Digital Mom Blueprint — follow the steps, use the templates, set up your store. If within 7 days you don't feel confident that this can work for you, simply email us and we will refund every single peso.</p>
      <p>No questions asked. No guilt. No complicated process. <strong>Just send us a message and your refund is done.</strong></p>
      <p class="g-ok" style="margin-top:12px">Zero risk. 100% upside. You have nothing to lose.</p>
    </div>
  </div>
</section>

<!-- WHY SO CHEAP -->
<section class="section s-off">
  <div class="wrap">
    <span class="eyebrow rv">Why Only ₱199?</span>
    <h2 class="rv" style="font-size:clamp(20px,3.5vw,34px);margin-bottom:18px">
      Because every nanay deserves a fair shot.
    </h2>
    <p class="sans rv" style="color:var(--mu);margin-bottom:12px">
      I know you've been burned before. MLMs that drained your money. Courses that overpromised and underdelivered. Gurus who charged ₱10,000 for information you could've gotten for free.
    </p>
    <p class="sans rv" style="color:var(--mu);margin-bottom:12px">
      That's not what this is. I priced this at ₱199 because I wanted to make it impossible to say "hindi ko kaya." I want you to try it. I want you to see it works.
    </p>
    <p class="sans rv" style="color:var(--mu)">
      ₱199 is one milk purchase. One impulse Shopee order. The difference is, this one might change your life.
    </p>
  </div>
</section>

<!-- CHECKOUT -->
<section class="section s-brown" id="checkout">
  <div class="wrap">
    <span class="eyebrow rv">Get Instant Access</span>
    <h2 class="rv" style="color:var(--cr);font-size:clamp(22px,3.5vw,36px);margin-bottom:8px">
      3 steps — done in under 2 minutes
    </h2>
    <p class="sans rv" style="color:var(--bl);margin-bottom:36px">
      No complicated process. Just click, pay, and get instant access to everything.
    </p>

    <div class="order-steps rv">
      <div class="order-step">
        <div class="order-num">1</div>
        <p>Click your preferred <strong>checkout platform</strong> below.</p>
      </div>
      <div class="order-step">
        <div class="order-num">2</div>
        <p>Complete your <strong>₱199 payment</strong> — GCash, Maya, card accepted.</p>
      </div>
      <div class="order-step">
        <div class="order-num">3</div>
        <p><strong>Instant access</strong> delivered automatically to your email. 🎉</p>
      </div>
    </div>

    <!-- PLATFORM CARDS -->
    <div style="margin-top:48px">
      <p class="sans rv" style="color:var(--go);font-size:10px;font-weight:700;letter-spacing:.18em;text-align:center;margin-bottom:22px;text-transform:uppercase">Choose Your Checkout Platform</p>

      <div class="platform-grid rv">
        <!-- PAYHIP -->
        <div class="platform-card">
          <div class="p-icon">🛒</div>
          <h4>Payhip</h4>
          <p>Secure checkout. Accepts PayPal, credit/debit card. Instant digital delivery to your email.</p>
          <a href="https://payhip.com/b/ZNyjU" target="_blank" rel="noopener" class="btn btn-terra btn-full">
            Buy on Payhip →
          </a>
        </div>
        <!-- RAKET PH -->
        <div class="platform-card">
          <div class="p-icon">🇵🇭</div>
          <h4>Raket.ph</h4>
          <p>100% Filipino platform. Accepts GCash, Maya, and all local payment methods. Pinoy-friendly!</p>
          <a href="https://www.raket.ph/thedigitalmomph/products/the-digital-mom-blueprint?src=share" target="_blank" rel="noopener" class="btn btn-green btn-full">
            Buy on Raket.ph →
          </a>
        </div>
      </div>

      <!-- TRUST ICONS -->
      <div class="trust-icons rv">
        <div class="trust-ico"><span class="i">🔒</span><span>Secure Checkout</span></div>
        <div class="trust-ico"><span class="i">⚡</span><span>Instant Delivery</span></div>
        <div class="trust-ico"><span class="i">🛡️</span><span>7-Day Guarantee</span></div>
        <div class="trust-ico"><span class="i">📱</span><span>GCash &amp; Maya</span></div>
        <div class="trust-ico"><span class="i">♾️</span><span>Lifetime Access</span></div>
        <div class="trust-ico"><span class="i">🎁</span><span>Resell Rights</span></div>
      </div>

      <p class="platform-note rv" style="margin-top:20px">
        Not sure which? <strong>Raket.ph for GCash/Maya · Payhip for PayPal/Card</strong>
      </p>

      <div class="rv" style="text-align:center;margin-top:32px">
        <a href="https://payhip.com/b/ZNyjU" target="_blank" rel="noopener" class="btn btn-gold">
          Get Instant Access — ₱199 Only →
        </a>
        <p class="sans" style="color:var(--mu);font-size:var(--fs-xs);margin-top:10px">
          🔒 One-time payment · No hidden fees · Instant access · 7-Day Money-Back Guarantee
        </p>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="section s-white">
  <div class="wrap">
    <span class="eyebrow rv">Frequently Asked Questions</span>
    <h2 class="rv" style="font-size:clamp(20px,3.5vw,34px);margin-bottom:8px">
      You probably have questions. Here are the answers.
    </h2>
    <div class="divider"></div>
    <div style="margin-top:28px">
      <div class="faq-item rv">
        <div class="faq-q">"Wala talaga akong experience. Kaya ba nito?" <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">Yes — 100%. This was made specifically for moms starting from zero. No background, no skills, no followers needed. The blueprint walks you through everything from scratch, step by step, in plain language.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"Phone lang meron ako. Kailangan ba ng laptop?" <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">Phone lang — sapat na. Everything inside the blueprint is optimized for mobile use. No laptop, no desktop. Just your smartphone and the steps inside.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"Wala akong oras. Lagi akong abala sa bahay." <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">The entire system was built for moms na abalang abala. You only need 30 minutes a day — during nap time, after the kids sleep, or while something's boiling on the stove. Dito sa blueprint, ang life mo ang boss, hindi ang schedule.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"Baka scam ito. Marami na akong natry na hindi gumana." <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">We understand. That's why there's a 7-day money-back guarantee. If you follow the steps and it doesn't feel right — email us and we'll return your ₱199 immediately. Walang tanong. Zero risk para sa iyo.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"Kailangan ko bang magpakita sa camera?" <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">Never. This entire system is built for moms who prefer to stay behind the scenes. No vlogging, no Instagram lives, no "Hi guys!" — just a smart, quiet digital business that runs on autopilot.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"May monthly fee ba?" <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">None. One-time payment of ₱199. That's it. Walang recurring charges, walang hidden fees. Access is yours forever.</div>
      </div>
      <div class="faq-item rv">
        <div class="faq-q">"Kailan ko matatanggap ang access?" <span class="faq-arr">▼</span></div>
        <div class="faq-a sans">Immediately after your payment is confirmed, you'll receive your access link via email — automatically. No waiting. Magsisimula ka na ngayong gabi kung gusto mo.</div>
      </div>
    </div>
  </div>
</section>

<!-- FINAL CTA -->
<section id="final-cta">
  <div class="wrap">
    <h2 class="rv">Your family deserves a mom who is <em>thriving</em>, not just surviving.</h2>
    <p class="rv">
      For ₱199 — less than a Jollibee family meal — you get the complete system, the templates, the community, and the confidence that you can finally do this.
    </p>
    <a href="#checkout" class="btn btn-terra rv">Claim My Digital Mom Blueprint →</a>
    <p class="sans rv" style="color:var(--mu);font-size:var(--fs-xs);margin-top:12px">
      Limited slots at this price · 🔒 100% Secure · Instant Access · 7-Day Guarantee
    </p>
    <div class="closing-quote rv">
      <p>"Ang pinaka-magandang regalo na maibibigay mo sa iyong pamilya — ay ang pinakamalakas na bersyon mo."</p>
      <small>— The Digital Mom 🌸</small>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p style="margin-bottom:8px">© 2025 The Digital Mom Blueprint. All rights reserved.</p>
  <p><a href="#">Privacy Policy</a> &nbsp;|&nbsp; <a href="#">Terms of Service</a> &nbsp;|&nbsp; <a href="mailto:youremail@gmail.com">Contact Us</a></p>
  <p style="margin-top:10px;max-width:580px;margin-left:auto;margin-right:auto;line-height:1.7">
    Results mentioned are not typical and depend on individual effort and application. This product is intended for educational and informational purposes only.
  </p>
</footer>

<!-- STICKY BAR -->
<div id="sticky">
  <p>🌸 The Digital Mom Blueprint — ₱199 Only</p>
  <a href="#checkout" class="btn btn-terra btn-sm">Get Access →</a>
</div>

<script>
(function(){
  // ── FAQ accordion
  document.querySelectorAll('.faq-item').forEach(function(item){
    item.querySelector('.faq-q').addEventListener('click',function(){
      var open = item.classList.contains('open');
      document.querySelectorAll('.faq-item').forEach(function(i){i.classList.remove('open')});
      if(!open) item.classList.add('open');
    });
  });

  // ── Scroll reveal
  var ios = new IntersectionObserver(function(entries){
    entries.forEach(function(e){
      if(e.isIntersecting){e.target.classList.add('in');ios.unobserve(e.target)}
    });
  },{threshold:0.08,rootMargin:'0px 0px -30px 0px'});
  document.querySelectorAll('.rv').forEach(function(el){ios.observe(el)});

  // ── Sticky bar
  var sticky = document.getElementById('sticky');
  var hero   = document.getElementById('hero');
  window.addEventListener('scroll',function(){
    sticky.classList.toggle('show', window.scrollY > hero.offsetHeight);
  },{passive:true});
})();
</script>
</body>
</html>
