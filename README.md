<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Angielski Agata Lasyk – Łagiewniki | Korepetycje dla dzieci i dorosłych</title>
<meta name="description" content="Korepetycje z języka angielskiego w Łagiewnikach. Agata Lasyk – lekcje dla dzieci i dorosłych, stacjonarnie i online. Tel: 782 560 940">
<meta property="og:title" content="Angielski Agata Lasyk – Łagiewniki">
<meta property="og:description" content="Angielski dla dzieci i dorosłych w Łagiewnikach. Stacjonarnie i online. Zadzwoń: 782 560 940">
<meta property="og:type" content="website">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
:root{
  --teal:#0D7377;
  --teal-dark:#085C60;
  --teal-deep:#053D40;
  --teal-mid:#14A3A8;
  --teal-light:#E0F5F5;
  --amber:#F5A623;
  --amber-dark:#D4891A;
  --amber-pale:#FEF3DC;
  --coral:#FF6B6B;
  --coral-pale:#FFF0F0;
  --cream:#FAFAF7;
  --white:#FFFFFF;
  --text:#1A2424;
  --text-muted:#5A7070;
  --border:#E5EEEE;
  --r:12px;
  --shadow:0 2px 20px rgba(13,115,119,.08);
  --shadow-md:0 8px 32px rgba(13,115,119,.12);
  --shadow-lg:0 16px 56px rgba(13,115,119,.18);
}
body{font-family:'Plus Jakarta Sans',sans-serif;background:var(--cream);color:var(--text);overflow-x:hidden;line-height:1.6}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-track{background:var(--teal-light)}
::-webkit-scrollbar-thumb{background:var(--teal-mid);border-radius:3px}

/* ══ NAV ══ */
#nav{position:fixed;top:0;left:0;right:0;z-index:1000;padding:0 48px;height:70px;display:flex;align-items:center;justify-content:space-between;transition:all .3s}
#nav.scrolled{background:rgba(5,61,64,.97);backdrop-filter:blur(16px);box-shadow:0 2px 24px rgba(0,0,0,.25)}
.nav-brand{display:flex;align-items:center;gap:12px;text-decoration:none}
.nav-brand-dot{width:36px;height:36px;border-radius:10px;background:var(--amber);display:flex;align-items:center;justify-content:center;font-size:18px}
.nav-brand-text{display:flex;flex-direction:column;line-height:1.1}
.nav-brand-name{font-family:'Cormorant Garamond',serif;font-size:19px;color:var(--white);font-weight:600}
.nav-brand-sub{font-size:10px;color:rgba(255,255,255,.55);letter-spacing:1.8px;text-transform:uppercase}
.nav-links{display:flex;align-items:center;gap:6px;list-style:none}
.nav-links a{color:rgba(255,255,255,.72);text-decoration:none;font-size:14px;padding:8px 16px;border-radius:8px;transition:all .2s;font-weight:400}
.nav-links a:hover{color:var(--white);background:rgba(255,255,255,.1)}
.nav-phone{background:var(--amber);color:var(--teal-deep)!important;font-weight:600!important;border-radius:8px;display:flex;align-items:center;gap:6px}
.nav-phone:hover{background:var(--amber-dark)!important;transform:translateY(-1px)}

/* ══ HERO ══ */
#hero{min-height:100vh;background:var(--teal-deep);position:relative;overflow:hidden;display:flex;align-items:center}
.hero-shapes{position:absolute;inset:0;pointer-events:none}
.hero-blob{position:absolute;border-radius:50%;filter:blur(70px)}
.hb1{width:600px;height:600px;background:rgba(20,163,168,.15);right:-120px;top:-100px}
.hb2{width:400px;height:400px;background:rgba(245,166,35,.08);left:30%;bottom:-80px}
.hb3{width:250px;height:250px;background:rgba(255,107,107,.06);left:-60px;top:40%}
.hero-grid-bg{position:absolute;inset:0;opacity:.035;background-image:linear-gradient(rgba(255,255,255,.8) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.8) 1px,transparent 1px);background-size:48px 48px}
.hero-inner{max-width:1160px;margin:0 auto;padding:120px 48px 80px;display:grid;grid-template-columns:1fr 420px;gap:72px;align-items:center;position:relative;z-index:2;width:100%}

.hero-eyebrow{display:inline-flex;align-items:center;gap:8px;background:rgba(245,166,35,.15);border:1px solid rgba(245,166,35,.3);color:var(--amber);font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;padding:7px 16px;border-radius:20px;margin-bottom:24px}
.hero-eyebrow::before{content:'';width:6px;height:6px;border-radius:50%;background:var(--amber);animation:blink 2s infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
h1.hero-h1{font-family:'Cormorant Garamond',serif;font-size:clamp(48px,6vw,80px);color:var(--white);line-height:1.06;font-weight:700;margin-bottom:22px}
h1.hero-h1 em{color:var(--amber);font-style:italic}
.hero-desc{font-size:18px;color:rgba(255,255,255,.62);line-height:1.8;margin-bottom:40px;font-weight:300;max-width:500px}
.hero-btns{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:52px}
.btn-amber{background:var(--amber);color:var(--teal-deep);padding:16px 32px;border-radius:10px;text-decoration:none;font-size:16px;font-weight:700;display:inline-flex;align-items:center;gap:10px;transition:all .25s;box-shadow:0 6px 24px rgba(245,166,35,.35);letter-spacing:.2px}
.btn-amber:hover{background:var(--amber-dark);transform:translateY(-2px);box-shadow:0 10px 32px rgba(245,166,35,.45)}
.btn-outline{color:rgba(255,255,255,.8);padding:16px 28px;border-radius:10px;text-decoration:none;font-size:16px;font-weight:400;border:1.5px solid rgba(255,255,255,.22);transition:all .25s;display:inline-flex;align-items:center;gap:8px}
.btn-outline:hover{border-color:var(--amber);color:var(--amber)}
.hero-pills{display:flex;gap:12px;flex-wrap:wrap}
.hero-pill{display:flex;align-items:center;gap:7px;background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.1);color:rgba(255,255,255,.65);font-size:13px;padding:8px 14px;border-radius:20px}
.hero-pill-icon{font-size:14px}

/* Hero card */
.hero-card{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.12);border-radius:24px;padding:36px;backdrop-filter:blur(24px)}
.hc-photo{width:100%;aspect-ratio:1;border-radius:18px;background:linear-gradient(135deg,var(--teal-mid),var(--teal));display:flex;align-items:center;justify-content:center;font-size:72px;margin-bottom:24px;position:relative;overflow:hidden}
.hc-photo-label{position:absolute;bottom:12px;font-size:12px;color:rgba(255,255,255,.35);letter-spacing:.5px}
.hc-name{font-family:'Cormorant Garamond',serif;font-size:26px;color:var(--white);font-weight:600;margin-bottom:3px}
.hc-role{font-size:12px;color:var(--amber);letter-spacing:2px;text-transform:uppercase;margin-bottom:20px}
.hc-divider{height:1px;background:rgba(255,255,255,.08);margin:18px 0}
.hc-contacts{display:flex;flex-direction:column;gap:10px}
.hc-contact{display:flex;align-items:center;gap:10px;color:rgba(255,255,255,.65);font-size:14px;text-decoration:none;transition:color .2s}
.hc-contact:hover{color:var(--amber)}
.hc-ci{width:32px;height:32px;border-radius:8px;background:rgba(255,255,255,.07);display:grid;place-items:center;font-size:14px;flex-shrink:0}
.hc-loc{display:flex;align-items:flex-start;gap:10px;font-size:14px;color:rgba(255,255,255,.55);margin-bottom:6px}
.loc-dot{width:7px;height:7px;border-radius:50%;background:var(--teal-mid);flex-shrink:0;margin-top:5px}

/* ══ SHARED ══ */
.section{padding:96px 48px}
.container{max-width:1160px;margin:0 auto}
.s-tag{display:inline-block;font-size:11px;font-weight:700;letter-spacing:3px;text-transform:uppercase;color:var(--teal-mid);margin-bottom:10px}
.s-title{font-family:'Cormorant Garamond',serif;font-size:clamp(34px,4vw,54px);color:var(--teal-deep);line-height:1.12;font-weight:700;margin-bottom:14px}
.s-lead{color:var(--text-muted);font-size:17px;line-height:1.78;max-width:560px;font-weight:300;margin-bottom:56px}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:72px;align-items:start}
.three-col{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}

/* ══ OFERTA TABS ══ */
#oferta{background:var(--white)}
.tab-bar{display:flex;background:var(--cream);border-radius:14px;padding:5px;gap:3px;margin-bottom:56px;box-shadow:var(--shadow);width:fit-content}
.tab-btn{padding:11px 26px;border-radius:10px;border:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:14px;font-weight:500;color:var(--text-muted);background:transparent;transition:all .25s;white-space:nowrap;display:flex;align-items:center;gap:7px}
.tab-btn.active{background:var(--teal);color:var(--white);box-shadow:0 4px 16px rgba(13,115,119,.3)}
.tab-pane{display:none;animation:fadeIn .3s ease}
.tab-pane.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.offer-card{background:var(--cream);border-radius:18px;padding:34px 28px;border:1.5px solid var(--border);transition:all .28s;position:relative;overflow:hidden}
.offer-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:3px;background:var(--teal-mid);transform:scaleX(0);transform-origin:left;transition:transform .3s}
.offer-card:hover{border-color:var(--teal-mid);transform:translateY(-5px);box-shadow:var(--shadow-md)}
.offer-card:hover::after{transform:scaleX(1)}
.oc-icon{width:54px;height:54px;border-radius:14px;background:var(--teal-light);display:flex;align-items:center;justify-content:center;font-size:26px;margin-bottom:18px}
.offer-card h3{font-family:'Cormorant Garamond',serif;font-size:22px;color:var(--teal-deep);margin-bottom:10px;font-weight:600}
.offer-card p{font-size:15px;color:var(--text-muted);line-height:1.72}
.oc-badge{display:inline-flex;align-items:center;gap:6px;margin-top:16px;font-size:12px;font-weight:600;padding:5px 12px;border-radius:20px}
.oc-badge.teal{background:var(--teal-light);color:var(--teal-dark)}
.oc-badge.amber{background:var(--amber-pale);color:var(--amber-dark)}
.oc-badge.coral{background:var(--coral-pale);color:var(--coral)}

/* ══ O MNIE ══ */
#omnie{background:linear-gradient(160deg,var(--teal-light) 0%,var(--cream) 60%)}
.about-photo{background:linear-gradient(145deg,var(--teal),var(--teal-mid));border-radius:24px;aspect-ratio:4/5;display:flex;align-items:center;justify-content:center;font-size:80px;max-width:400px;position:relative;overflow:hidden}
.about-photo-label{position:absolute;bottom:16px;font-size:12px;color:rgba(255,255,255,.3);letter-spacing:.5px}
.about-badge{position:absolute;bottom:-18px;right:-18px;width:130px;height:130px;border-radius:20px;background:var(--amber);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;box-shadow:var(--shadow-md)}
.ab-num{font-family:'Cormorant Garamond',serif;font-size:42px;color:var(--teal-deep);font-weight:700;line-height:1}
.ab-txt{font-size:11px;color:var(--teal-deep);font-weight:600;text-align:center;letter-spacing:.3px}
.about-text .s-title{font-size:clamp(30px,3.5vw,46px)}
.about-p{font-size:16px;color:var(--text-muted);line-height:1.82;margin-bottom:18px;font-weight:300}
.cred-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:28px}
.cred{display:flex;align-items:flex-start;gap:10px;background:var(--white);border-radius:12px;padding:14px 16px;box-shadow:var(--shadow)}
.cred-check{width:22px;height:22px;border-radius:6px;background:var(--teal);display:grid;place-items:center;flex-shrink:0;margin-top:1px}
.cred-check svg{width:12px;height:12px;stroke:white;fill:none;stroke-width:2.5}
.cred span{font-size:14px;color:var(--text-muted);line-height:1.5}
.about-quote{background:var(--teal-deep);border-radius:18px;padding:32px 36px;margin-top:28px;position:relative}
.aq-mark{position:absolute;top:14px;left:26px;font-family:'Cormorant Garamond',serif;font-size:72px;color:var(--amber);opacity:.5;line-height:1}
.aq-text{font-family:'Cormorant Garamond',serif;font-size:20px;color:rgba(255,255,255,.88);font-style:italic;line-height:1.65;padding-top:26px}

/* ══ LEKCJE ══ */
#lekcje{background:var(--white)}
.step{display:flex;gap:22px;padding:26px 0;border-bottom:1px solid var(--border)}
.step:last-child{border:none}
.step-left{display:flex;flex-direction:column;align-items:center;flex-shrink:0}
.step-circle{width:50px;height:50px;border-radius:50%;background:var(--teal);display:grid;place-items:center;font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;color:var(--white);flex-shrink:0}
.step-line{width:2px;flex:1;background:var(--border);margin:6px 0;min-height:16px}
.step:last-child .step-line{display:none}
.step-body h4{font-size:17px;font-weight:600;color:var(--teal-dark);margin-bottom:8px}
.step-body p{font-size:15px;color:var(--text-muted);line-height:1.72}
.info-sticky{background:var(--cream);border-radius:20px;padding:34px;position:sticky;top:88px;border:1.5px solid var(--border)}
.info-sticky-title{font-family:'Cormorant Garamond',serif;font-size:24px;color:var(--teal-deep);margin-bottom:22px;font-weight:600}
.ir{display:flex;align-items:flex-start;gap:13px;padding:13px 0;border-bottom:1px solid var(--border);font-size:14px;color:var(--text-muted)}
.ir:last-of-type{border:none}
.ir-icon{width:36px;height:36px;border-radius:10px;background:var(--teal-light);display:grid;place-items:center;font-size:16px;flex-shrink:0}
.ir strong{display:block;color:var(--teal-dark);font-size:13px;font-weight:600;margin-bottom:2px}
.avail{display:flex;align-items:center;gap:8px;background:#E8F8F5;color:#0D7377;padding:13px 16px;border-radius:10px;font-size:14px;font-weight:500;margin-top:18px;border:1px solid rgba(13,115,119,.15)}
.avail-dot{width:8px;height:8px;border-radius:50%;background:#0D7377;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(.8)}}

/* ══ CENNIK ══ */
#cennik{background:var(--teal-deep);position:relative;overflow:hidden}
#cennik::before{content:'';position:absolute;inset:0;background-image:radial-gradient(circle at 1px 1px,rgba(255,255,255,.03) 1px,transparent 0);background-size:36px 36px}
#cennik .s-tag{color:var(--amber)}
#cennik .s-title{color:var(--white)}
#cennik .s-lead{color:rgba(255,255,255,.5)}
.pricing-wrap{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;position:relative;z-index:1;margin-bottom:48px}
.pc{border-radius:22px;padding:38px 30px;transition:all .28s;position:relative;overflow:hidden}
.pc-base{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1)}
.pc-base:hover{background:rgba(255,255,255,.08);transform:translateY(-4px);box-shadow:0 16px 48px rgba(0,0,0,.2)}
.pc-featured{background:var(--amber);border:2px solid var(--amber)}
.pc-featured:hover{transform:translateY(-4px);box-shadow:0 16px 48px rgba(245,166,35,.4)}
.pc-top-badge{position:absolute;top:-1px;left:50%;transform:translateX(-50%);background:var(--coral);color:var(--white);font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;padding:5px 18px;border-radius:0 0 12px 12px;white-space:nowrap}
.pc-icon{width:52px;height:52px;border-radius:14px;display:grid;place-items:center;font-size:24px;margin-bottom:20px}
.pc-base .pc-icon{background:rgba(255,255,255,.08)}
.pc-featured .pc-icon{background:rgba(5,61,64,.15)}
.pc-name{font-size:14px;font-weight:600;color:rgba(255,255,255,.6);letter-spacing:.5px;text-transform:uppercase;margin-bottom:8px}
.pc-featured .pc-name{color:var(--teal-deep);opacity:.7}
.pc-price{display:flex;align-items:flex-end;gap:6px;margin-bottom:6px}
.pc-amount{font-family:'Cormorant Garamond',serif;font-size:64px;color:var(--white);font-weight:700;line-height:1}
.pc-featured .pc-amount{color:var(--teal-deep)}
.pc-unit{font-size:15px;color:rgba(255,255,255,.45);margin-bottom:10px;font-weight:300}
.pc-featured .pc-unit{color:rgba(5,61,64,.6)}
.pc-divider{height:1px;background:rgba(255,255,255,.1);margin:18px 0}
.pc-featured .pc-divider{background:rgba(5,61,64,.15)}
.pc-desc{font-size:14px;color:rgba(255,255,255,.55);line-height:1.7}
.pc-featured .pc-desc{color:var(--teal-deep);opacity:.75}
.pc-list{list-style:none;display:flex;flex-direction:column;gap:9px;margin-top:18px}
.pc-list li{display:flex;align-items:flex-start;gap:8px;font-size:14px;color:rgba(255,255,255,.6)}
.pc-featured .pc-list li{color:var(--teal-deep);opacity:.8}
.pc-list li::before{content:'✓';color:var(--teal-mid);font-weight:700;flex-shrink:0;margin-top:1px}
.pc-featured .pc-list li::before{color:var(--teal-deep)}
.pc-btn{display:block;text-align:center;margin-top:24px;padding:13px 20px;border-radius:10px;text-decoration:none;font-size:14px;font-weight:600;transition:all .2s;border:1.5px solid rgba(255,255,255,.2);color:rgba(255,255,255,.8)}
.pc-base .pc-btn:hover{background:rgba(255,255,255,.08);border-color:var(--amber);color:var(--amber)}
.pc-featured .pc-btn{background:var(--teal-deep);color:var(--white);border-color:transparent}
.pc-featured .pc-btn:hover{background:var(--teal);transform:translateY(-1px)}
.pricing-note{text-align:center;color:rgba(255,255,255,.3);font-size:13px;line-height:1.8;position:relative;z-index:1;max-width:560px;margin:0 auto}

/* ══ FAQ ══ */
#faq{background:var(--cream)}
.faq-grid{display:grid;grid-template-columns:1fr 1.2fr;gap:80px;align-items:start}
.faq-intro .s-lead{margin-bottom:32px}
.faq-contact-nudge{background:var(--teal);border-radius:18px;padding:28px;color:var(--white)}
.fcn-title{font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;margin-bottom:10px}
.fcn-text{font-size:14px;color:rgba(255,255,255,.7);line-height:1.65;margin-bottom:20px}
.fcn-btn{display:inline-flex;align-items:center;gap:8px;background:var(--amber);color:var(--teal-deep);padding:12px 22px;border-radius:10px;text-decoration:none;font-size:14px;font-weight:700;transition:all .2s}
.fcn-btn:hover{background:var(--amber-dark);transform:translateY(-1px)}
.faq-items{display:flex;flex-direction:column;gap:0}
.faq-item{border-bottom:1px solid var(--border);overflow:hidden}
.faq-item:first-child{border-top:1px solid var(--border)}
.faq-q{width:100%;padding:20px 0;display:flex;align-items:center;justify-content:space-between;gap:16px;background:none;border:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:16px;font-weight:500;color:var(--teal-deep);text-align:left;transition:color .2s}
.faq-q:hover{color:var(--teal-mid)}
.faq-q-icon{width:28px;height:28px;border-radius:8px;background:var(--teal-light);display:grid;place-items:center;flex-shrink:0;transition:all .3s;color:var(--teal);font-size:18px;font-weight:300}
.faq-item.open .faq-q-icon{background:var(--teal);color:var(--white);transform:rotate(45deg)}
.faq-a{max-height:0;overflow:hidden;transition:max-height .35s ease,padding .35s ease}
.faq-a-inner{font-size:15px;color:var(--text-muted);line-height:1.75;padding-bottom:20px;font-weight:300}
.faq-item.open .faq-a{max-height:300px}

/* ══ MAPA + KONTAKT ══ */
#kontakt{background:var(--white)}
.contact-layout{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:start}
.contact-head .s-title{font-size:clamp(30px,3.5vw,46px);margin-bottom:14px}
.contact-head p{font-size:16px;color:var(--text-muted);line-height:1.75;margin-bottom:32px;font-weight:300}
.cways{display:flex;flex-direction:column;gap:12px;margin-bottom:28px}
.cway{display:flex;align-items:center;gap:14px;padding:18px 20px;background:var(--cream);border-radius:14px;border:1.5px solid var(--border);text-decoration:none;transition:all .25s}
.cway:hover{border-color:var(--teal-mid);transform:translateX(5px);box-shadow:var(--shadow)}
.cway-ic{width:44px;height:44px;border-radius:12px;background:var(--teal);display:grid;place-items:center;font-size:20px;flex-shrink:0}
.cway strong{display:block;font-size:16px;color:var(--teal-deep);font-weight:600;margin-bottom:2px}
.cway span{font-size:13px;color:var(--text-muted)}
/* Mapa Google */
.map-wrap{border-radius:20px;overflow:hidden;box-shadow:var(--shadow-md);border:1.5px solid var(--border)}
.map-wrap iframe{display:block;width:100%;height:300px;border:none}
.map-label{background:var(--teal);padding:16px 20px;display:flex;align-items:center;gap:12px}
.map-label-icon{font-size:20px}
.map-label-text strong{display:block;font-size:14px;color:var(--white);font-weight:600}
.map-label-text span{font-size:12px;color:rgba(255,255,255,.65)}
/* Form */
.contact-form-box{background:var(--cream);border-radius:22px;padding:40px;border:1.5px solid var(--border);box-shadow:var(--shadow)}
.cfb-title{font-family:'Cormorant Garamond',serif;font-size:28px;color:var(--teal-deep);margin-bottom:5px;font-weight:600}
.cfb-sub{font-size:14px;color:var(--text-muted);margin-bottom:28px}
.field{margin-bottom:18px}
.field label{display:block;font-size:13px;font-weight:600;color:var(--teal-dark);margin-bottom:6px;letter-spacing:.3px}
.field input,.field textarea,.field select{width:100%;padding:13px 16px;border:1.5px solid var(--border);border-radius:10px;font-family:'Plus Jakarta Sans',sans-serif;font-size:15px;color:var(--text);background:var(--white);transition:all .2s;outline:none;appearance:none}
.field input:focus,.field textarea:focus,.field select:focus{border-color:var(--teal-mid);box-shadow:0 0 0 3px rgba(13,115,119,.08)}
.field textarea{resize:vertical;min-height:100px;line-height:1.6}
.field-row{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.form-btn{width:100%;background:var(--teal);color:var(--white);border:none;padding:16px;border-radius:10px;font-family:'Plus Jakarta Sans',sans-serif;font-size:16px;font-weight:700;cursor:pointer;transition:all .25s;margin-top:4px;letter-spacing:.3px}
.form-btn:hover{background:var(--teal-mid);transform:translateY(-1px);box-shadow:0 6px 20px rgba(13,115,119,.3)}

/* ══ FOOTER ══ */
footer{background:var(--teal-deep);padding:52px 48px 28px}
.footer-top{max-width:1160px;margin:0 auto;display:flex;align-items:flex-start;justify-content:space-between;gap:40px;flex-wrap:wrap;padding-bottom:40px;border-bottom:1px solid rgba(255,255,255,.08)}
.footer-brand-name{font-family:'Cormorant Garamond',serif;font-size:22px;color:var(--white);font-weight:600;margin-bottom:6px}
.footer-brand-desc{font-size:13px;color:rgba(255,255,255,.4);max-width:260px;line-height:1.6}
.footer-nav h5{font-size:11px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,.35);margin-bottom:14px}
.footer-nav a{display:block;color:rgba(255,255,255,.55);text-decoration:none;font-size:14px;margin-bottom:8px;transition:color .2s}
.footer-nav a:hover{color:var(--amber)}
.footer-contact-item{display:flex;align-items:center;gap:10px;color:rgba(255,255,255,.55);font-size:14px;text-decoration:none;margin-bottom:10px;transition:color .2s}
.footer-contact-item:hover{color:var(--amber)}
.footer-bottom{max-width:1160px;margin:24px auto 0;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px}
.footer-copy{font-size:12px;color:rgba(255,255,255,.25)}
.footer-fb{display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.06);color:rgba(255,255,255,.5);text-decoration:none;font-size:13px;padding:8px 16px;border-radius:8px;transition:all .2s;border:1px solid rgba(255,255,255,.08)}
.footer-fb:hover{background:rgba(255,255,255,.1);color:var(--white)}

/* ══ REVEAL ══ */
.reveal{opacity:0;transform:translateY(24px);transition:opacity .6s ease,transform .6s ease}
.reveal.visible{opacity:1;transform:none}
.rd1{transition-delay:.1s}.rd2{transition-delay:.2s}.rd3{transition-delay:.3s}

/* ══ MOBILE ══ */
@media(max-width:900px){
  #nav{padding:0 20px}
  .nav-links{display:none}
  .hero-inner,.two-col,.contact-layout,.faq-grid{grid-template-columns:1fr}
  .three-col,.pricing-wrap,.cred-grid,.field-row{grid-template-columns:1fr}
  .section{padding:72px 24px}
  .hero-inner{padding:100px 24px 60px}
  .about-badge{bottom:-10px;right:8px;width:110px;height:110px}
  .tab-bar{overflow-x:auto;width:100%}
}
</style>
</head>
<body>

<!-- ── NAV ── -->
<nav id="nav">
  <a href="#hero" class="nav-brand">
    <div class="nav-brand-dot">🇬🇧</div>
    <div class="nav-brand-text">
      <span class="nav-brand-name">Agata Lasyk</span>
      <span class="nav-brand-sub">Angielski · Łagiewniki</span>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#oferta">Oferta</a></li>
    <li><a href="#omnie">O mnie</a></li>
    <li><a href="#lekcje">Jak to działa</a></li>
    <li><a href="#cennik">Cennik</a></li>
    <li><a href="#faq">FAQ</a></li>
    <li><a href="tel:782560940" class="nav-phone">📞 782 560 940</a></li>
  </ul>
</nav>

<!-- ── HERO ── -->
<section id="hero">
  <div class="hero-shapes">
    <div class="hero-blob hb1"></div>
    <div class="hero-blob hb2"></div>
    <div class="hero-blob hb3"></div>
  </div>
  <div class="hero-grid-bg"></div>
  <div class="hero-inner">
    <div>
      <div class="hero-eyebrow">📍 Łagiewniki, ul. Słowiańska 12a</div>
      <h1 class="hero-h1">Angielski,<br>który <em>naprawdę</em><br>lubisz uczyć się</h1>
      <p class="hero-desc">Prowadzę lekcje angielskiego dla dzieci i dorosłych — stacjonarnie w Łagiewnikach i online. Uczymy się w sposób, który angażuje, motywuje i daje realne efekty.</p>
      <div class="hero-btns">
        <a href="tel:782560940" class="btn-amber">📞 Zadzwoń teraz</a>
        <a href="#oferta" class="btn-outline">Poznaj ofertę ↓</a>
      </div>
      <div class="hero-pills">
        <div class="hero-pill"><span class="hero-pill-icon">✅</span> Dzieci od kl. 1</div>
        <div class="hero-pill"><span class="hero-pill-icon">✅</span> Dorośli & matura</div>
        <div class="hero-pill"><span class="hero-pill-icon">✅</span> Online & stacjonarnie</div>
        <div class="hero-pill"><span class="hero-pill-icon">✅</span> Warsztaty & grupy</div>
      </div>
    </div>
    <div class="hero-card">
      <div class="hc-photo"><span style="opacity:.2;font-size:72px">🧑‍🏫</span><span class="hc-photo-label">Zdjęcie Agaty</span></div>
      <div class="hc-name">Agata Lasyk</div>
      <div class="hc-role">Nauczyciel języka angielskiego</div>
      <div class="hc-loc"><span class="loc-dot"></span>Łagiewniki, ul. Słowiańska 12a</div>
      <div class="hc-loc"><span class="loc-dot" style="background:var(--amber)"></span>Zajęcia online — cała Polska</div>
      <div class="hc-divider"></div>
      <div class="hc-contacts">
        <a href="tel:782560940" class="hc-contact"><div class="hc-ci">📞</div>782 560 940</a>
        <a href="mailto:agatakasiuk@o2.pl" class="hc-contact"><div class="hc-ci">✉️</div>agatakasiuk@o2.pl</a>
        <a href="https://www.facebook.com/p/Angielski-Agata-Lasyk-100090887115100/" target="_blank" class="hc-contact"><div class="hc-ci">👍</div>Angielski Agata Lasyk</a>
      </div>
    </div>
  </div>
</section>

<!-- ── OFERTA ── -->
<section id="oferta" class="section">
  <div class="container">
    <div class="reveal">
      <span class="s-tag">Oferta</span>
      <h2 class="s-title">Dla kogo uczę?</h2>
      <p class="s-lead">Angielski dla każdego — od pierwszego słówka w podstawówce po maturę rozszerzoną i konwersacje dla dorosłych.</p>
    </div>
    <div class="tab-bar reveal rd1">
      <button class="tab-btn active" data-tab="dzieci">🎒 Dzieci</button>
      <button class="tab-btn" data-tab="mlodziez">📚 Młodzież</button>
      <button class="tab-btn" data-tab="dorosli">👔 Dorośli</button>
      <button class="tab-btn" data-tab="warsztaty">🎃 Warsztaty</button>
    </div>
    <div class="tab-pane active" id="tab-dzieci">
      <div class="three-col">
        <div class="offer-card reveal"><div class="oc-icon">🌱</div><h3>Maluszki (kl. 1–3)</h3><p>Pierwsze słowa przez piosenki, gry i zabawy. Lekcje 45-minutowe dopasowane do uwagi dziecka — bez stresu, z radością.</p><span class="oc-badge teal">✓ Stacjonarnie</span></div>
        <div class="offer-card reveal rd1"><div class="oc-icon">📖</div><h3>Klasy 4–6</h3><p>Nadrabianie zaległości, bieżący materiał szkolny, ćwiczenie gramatyki i słownictwa. Spokojnie i systematycznie.</p><span class="oc-badge teal">✓ Stacjonarnie + Online</span></div>
        <div class="offer-card reveal rd2"><div class="oc-icon">⭐</div><h3>Klasy 7–8 + Egzamin</h3><p>Solidne przygotowanie do egzaminu ósmoklasisty — arkusze CKE, strategie, ćwiczenie każdej sprawności.</p><span class="oc-badge amber">🎯 Egzamin ósmoklasisty</span></div>
      </div>
    </div>
    <div class="tab-pane" id="tab-mlodziez">
      <div class="three-col">
        <div class="offer-card reveal"><div class="oc-icon">🏫</div><h3>Liceum i technikum</h3><p>Pomoc z materiałem szkolnym, nadrabianie zaległości, przygotowanie do sprawdzianów. Oceny poprawiają się już po kilku tygodniach.</p><span class="oc-badge teal">✓ Stacjonarnie + Online</span></div>
        <div class="offer-card reveal rd1"><div class="oc-icon">🎓</div><h3>Matura podstawowa</h3><p>Arkusze CKE, ćwiczenie czterech sprawności, słownictwo tematyczne. Przygotowanie zgodne z wytycznymi egzaminacyjnymi.</p><span class="oc-badge amber">🎯 Matura podstawowa</span></div>
        <div class="offer-card reveal rd2"><div class="oc-icon">🏆</div><h3>Matura rozszerzona</h3><p>Wypracowania, praca z tekstem autentycznym, rozumienie ze słuchu. Dla uczniów celujących w wyniki powyżej 80%.</p><span class="oc-badge coral">🎯 Matura rozszerzona</span></div>
      </div>
    </div>
    <div class="tab-pane" id="tab-dorosli">
      <div class="three-col">
        <div class="offer-card reveal"><div class="oc-icon">💼</div><h3>Kurs ogólny</h3><p>Nauka od podstaw lub kontynuacja na dowolnym poziomie. Materiały i tempo w pełni dopasowane do Twoich potrzeb i celów.</p><span class="oc-badge teal">✓ Online + Stacjonarnie</span></div>
        <div class="offer-card reveal rd1"><div class="oc-icon">🌍</div><h3>Konwersacje</h3><p>Przełamanie bariery językowej — swobodna rozmowa w różnych sytuacjach. Idealne jeśli znasz gramatykę, ale boisz się mówić.</p><span class="oc-badge teal">✓ Online</span></div>
        <div class="offer-card reveal rd2"><div class="oc-icon">💻</div><h3>Wyłącznie Online</h3><p>Wygodne lekcje z dowolnego miejsca w Polsce. Materiały udostępniane cyfrowo, brak konieczności dojazdu.</p><span class="oc-badge amber">✓ Cała Polska</span></div>
      </div>
    </div>
    <div class="tab-pane" id="tab-warsztaty">
      <div class="three-col">
        <div class="offer-card reveal"><div class="oc-icon">🎃</div><h3>Halloween Workshop</h3><p>Halloweenowe warsztaty językowe — stacje tematyczne, gry, piosenki. Organizowane wspólnie z Krainą Sensoryczną w Łagiewnikach. Intensywne, angażujące i… magiczne!</p><span class="oc-badge coral">✓ Wydarzenie cykliczne</span></div>
        <div class="offer-card reveal rd1"><div class="oc-icon">🐣</div><h3>Holiday Week</h3><p>Tygodniowe intensywne zajęcia w czasie ferii i świąt — angielski przez projekty i wspólne działania. Wielkanoc, Boże Narodzenie i więcej.</p><span class="oc-badge amber">✓ Ferie i święta</span></div>
        <div class="offer-card reveal rd2"><div class="oc-icon">🎨</div><h3>Zajęcia grupowe</h3><p>Warsztaty łączące angielski z kreatywnością — storytelling, gry planszowe, projekty. Dla dzieci, które chcą czegoś więcej niż klasowa lekcja.</p><span class="oc-badge teal">✓ Grupy</span></div>
      </div>
    </div>
  </div>
</section>

<!-- ── O MNIE ── -->
<section id="omnie" class="section">
  <div class="container">
    <div class="two-col">
      <div class="reveal" style="position:relative">
        <div class="about-photo"><span style="opacity:.15;font-size:80px">🧑‍🏫</span><span class="about-photo-label">Zdjęcie Agaty</span></div>
        <div class="about-badge"><span class="ab-num">454</span><span class="ab-txt">obserwujących<br>na FB</span></div>
      </div>
      <div class="about-text reveal rd1">
        <span class="s-tag">O mnie</span>
        <h2 class="s-title">Dlaczego właśnie Agata?</h2>
        <p class="about-p">Nazywam się Agata Lasyk. Uczę angielskiego w Łagiewnikach — lokalnie, z prawdziwą pasją i zaangażowaniem. Wierzę, że każde dziecko i każdy dorosły może polubić angielski, gdy nauczanie jest dopasowane do jego potrzeb.</p>
        <p class="about-p">Organizuję warsztaty, Holiday Week i regularne lekcje indywidualne. Moja społeczność na Facebooku to już ponad 450 rodzin, które wybrały angielski z Agatą.</p>
        <div class="cred-grid">
          <div class="cred"><div class="cred-check"><svg viewBox="0 0 12 12"><polyline points="1,6 4,10 11,2"/></svg></div><span>Angielski dla dzieci — kl. 1–8</span></div>
          <div class="cred"><div class="cred-check"><svg viewBox="0 0 12 12"><polyline points="1,6 4,10 11,2"/></svg></div><span>Przygotowanie do matury</span></div>
          <div class="cred"><div class="cred-check"><svg viewBox="0 0 12 12"><polyline points="1,6 4,10 11,2"/></svg></div><span>Zajęcia online i stacjonarne</span></div>
          <div class="cred"><div class="cred-check"><svg viewBox="0 0 12 12"><polyline points="1,6 4,10 11,2"/></svg></div><span>Warsztaty i zajęcia grupowe</span></div>
        </div>
        <div class="about-quote">
          <span class="aq-mark">"</span>
          <p class="aq-text">Angielski można polubić — nawet jeśli przez lata był największym strachem. Wystarczy właściwe podejście i odrobina przygody.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── JAK TO DZIAŁA ── -->
<section id="lekcje" class="section">
  <div class="container">
    <div class="reveal">
      <span class="s-tag">Jak to działa</span>
      <h2 class="s-title">Od pierwszego SMS-a<br>do pierwszych efektów</h2>
      <p class="s-lead">Prosty, sprawdzony proces — bez zbędnej biurokracji.</p>
    </div>
    <div class="two-col">
      <div class="steps">
        <div class="step reveal">
          <div class="step-left"><div class="step-circle">1</div><div class="step-line"></div></div>
          <div class="step-body"><h4>Piszesz lub dzwonisz</h4><p>SMS lub telefon na 782 560 940. Odpowiadam tego samego dnia. Ustalamy termin pierwszej, próbnej lekcji w niższej cenie.</p></div>
        </div>
        <div class="step reveal rd1">
          <div class="step-left"><div class="step-circle">2</div><div class="step-line"></div></div>
          <div class="step-body"><h4>Lekcja próbna — bez stresu</h4><p>Sprawdzam poziom i potrzeby ucznia. Bez testu ani oceny — po prostu rozmawiamy. Na tej podstawie układam plan działania.</p></div>
        </div>
        <div class="step reveal rd2">
          <div class="step-left"><div class="step-circle">3</div><div class="step-line"></div></div>
          <div class="step-body"><h4>Regularne lekcje co tydzień</h4><p>Stały termin, 60 minut skupienia na jednym uczniu. Bieżący materiał ze szkoły plus uzupełnianie braków — zawsze dopasowane do potrzeb.</p></div>
        </div>
        <div class="step reveal rd3">
          <div class="step-left"><div class="step-circle">4</div><div class="step-line"></div></div>
          <div class="step-body"><h4>Informacja dla rodzica po każdej lekcji</h4><p>Krótka wiadomość po lekcji — co przerabialiśmy, co zadałam. Rodzic zawsze wie, co się dzieje, bez konieczności wypytywania dziecka.</p></div>
        </div>
      </div>
      <div class="info-sticky reveal rd1">
        <div class="info-sticky-title">Szczegóły praktyczne</div>
        <div class="ir"><div class="ir-icon">📍</div><div><strong>Adres</strong>ul. Słowiańska 12a, 58-210 Łagiewniki</div></div>
        <div class="ir"><div class="ir-icon">💻</div><div><strong>Online</strong>Lekcje przez internet — cała Polska</div></div>
        <div class="ir"><div class="ir-icon">⏱</div><div><strong>Czas trwania</strong>60 min (kl. 1–3: 45 min)</div></div>
        <div class="ir"><div class="ir-icon">📅</div><div><strong>Terminy</strong>Ustalamy indywidualnie po kontakcie</div></div>
        <div class="ir"><div class="ir-icon">💳</div><div><strong>Płatność</strong>Gotówką lub przelewem — po każdej lekcji</div></div>
        <div class="avail"><span class="avail-dot"></span>Przyjmuję nowych uczniów</div>
      </div>
    </div>
  </div>
</section>

<!-- ── CENNIK ── -->
<section id="cennik" class="section">
  <div class="container">
    <div class="reveal">
      <span class="s-tag">Cennik</span>
      <h2 class="s-title">Jasne ceny,<br>zero niespodzianek</h2>
      <p class="s-lead">Płatność po każdej lekcji. Nie pobieramy opłat z góry za cały miesiąc.</p>
    </div>
    <div class="pricing-wrap">
      <div class="pc pc-base reveal">
        <div class="pc-icon">🎯</div>
        <div class="pc-name">Lekcja próbna</div>
        <div class="pc-price"><span class="pc-amount">50</span></div>
        <div class="pc-unit">zł / 60 minut</div>
        <div class="pc-divider"></div>
        <p class="pc-desc">Pierwsza lekcja w niższej cenie. Poznajemy się, sprawdzamy poziom, ustalamy plan. Bez zobowiązań.</p>
        <ul class="pc-list">
          <li>Ocena poziomu ucznia</li>
          <li>Plan działania na kolejne lekcje</li>
          <li>Bez presji i stresu</li>
        </ul>
        <a href="#kontakt" class="pc-btn">Umów lekcję próbną →</a>
      </div>
      <div class="pc pc-featured reveal rd1">
        <div class="pc-top-badge">⭐ Najpopularniejsze</div>
        <div class="pc-icon">📚</div>
        <div class="pc-name">Lekcja indywidualna</div>
        <div class="pc-price"><span class="pc-amount">70</span></div>
        <div class="pc-unit">zł / 60 minut</div>
        <div class="pc-divider"></div>
        <p class="pc-desc">Regularne tygodniowe spotkania. Pełne skupienie na jednym uczniu i jego potrzebach.</p>
        <ul class="pc-list">
          <li>Stały termin co tydzień</li>
          <li>Materiały ze szkoły ucznia</li>
          <li>Feedback dla rodzica po lekcji</li>
        </ul>
        <a href="#kontakt" class="pc-btn">Zapisz się →</a>
      </div>
      <div class="pc pc-base reveal rd2">
        <div class="pc-icon">🌱</div>
        <div class="pc-name">Dzieci kl. 1–3</div>
        <div class="pc-price"><span class="pc-amount">55</span></div>
        <div class="pc-unit">zł / 45 minut</div>
        <div class="pc-divider"></div>
        <p class="pc-desc">Krótsze lekcje dla najmłodszych, dostosowane do uwagi i tempa nauki małego dziecka.</p>
        <ul class="pc-list">
          <li>Nauka przez zabawę i gry</li>
          <li>45 minut — idealne dla dzieci</li>
          <li>Piosenki i aktywności</li>
        </ul>
        <a href="#kontakt" class="pc-btn">Zapytaj o termin →</a>
      </div>
    </div>
    <p class="pricing-note">Ceny orientacyjne — ostateczna stawka ustalana indywidualnie.<br>Skontaktuj się, żeby omówić szczegóły: <a href="tel:782560940" style="color:var(--amber);text-decoration:none;font-weight:600">782 560 940</a></p>
  </div>
</section>

<!-- ── FAQ ── -->
<section id="faq" class="section">
  <div class="container">
    <div class="faq-grid">
      <div class="faq-intro reveal">
        <span class="s-tag">FAQ</span>
        <h2 class="s-title">Masz pytania?<br>Mam odpowiedzi</h2>
        <p class="s-lead">Najczęstsze pytania rodziców i dorosłych uczniów przed zapisem.</p>
        <div class="faq-contact-nudge">
          <div class="fcn-title">Nie znalazłeś odpowiedzi?</div>
          <p class="fcn-text">Napisz lub zadzwoń — odpowiadam tego samego dnia i chętnie wyjaśnię wszystkie szczegóły.</p>
          <a href="tel:782560940" class="fcn-btn">📞 Zadzwoń teraz</a>
        </div>
      </div>
      <div class="faq-items reveal rd1">
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Czy jest możliwa lekcja online? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Tak — prowadzę lekcje online dla uczniów z całej Polski. Wystarczy komputer lub tablet z kamerą i mikrofonem. Materiały udostępniam cyfrowo, więc nie musisz nic drukować.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Od jakiego wieku przyjmuję dzieci? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Uczę dzieci już od klasy 1 szkoły podstawowej. Dla najmłodszych (kl. 1–3) lekcje trwają 45 minut i opierają się na zabawie, piosenkach i grach — bez klasycznego siedzenia z podręcznikiem.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Czy muszę kupić podręcznik? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Pracuję na materiałach ucznia ze szkoły. Jeśli przygotowuję własne ćwiczenia i karty pracy — nie ma żadnych dodatkowych kosztów. Nie musisz kupować niczego przed pierwszą lekcją.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Co jeśli dziecko jest chore i nie może przyjść? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Żaden problem — lekcję po prostu przekładamy na inny termin. Nie pobieramy opłat z góry za cały miesiąc, więc choroba dziecka nie wiąże się z żadną stratą finansową.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Jak szybko widać efekty? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Pierwsze efekty w postaci lepszych ocen i większej pewności siebie uczniowie zauważają zwykle po 4–6 tygodniach regularnych zajęć. Wiele zależy od regularności i pracy własnej ucznia między lekcjami.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Czy prowadzisz zajęcia grupowe? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Tak! Organizuję warsztaty i zajęcia grupowe — Holiday Week, warsztaty halloweenowe i inne wydarzenia cykliczne. Śledź profil na Facebooku, żeby być na bieżąco z terminami.</p></div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Jak opłacać za lekcje? <span class="faq-q-icon">+</span></button>
          <div class="faq-a"><p class="faq-a-inner">Płatność gotówką po każdej lekcji lub przelewem. Nie wymagam wpłaty z góry za cały miesiąc — płacisz za to, z czego skorzystałeś.</p></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── KONTAKT + MAPA ── -->
<section id="kontakt" class="section">
  <div class="container">
    <div class="contact-layout">
      <div>
        <span class="s-tag reveal">Kontakt</span>
        <h2 class="s-title reveal rd1">Zacznijmy —<br>napisz lub zadzwoń</h2>
        <p class="reveal rd1" style="font-size:16px;color:var(--text-muted);line-height:1.75;margin-bottom:32px;font-weight:300">Odpowiadam tego samego dnia. Pierwsza lekcja próbna to tylko 50 zł — bez zobowiązań.</p>
        <div class="cways reveal rd2">
          <a href="tel:782560940" class="cway"><div class="cway-ic">📞</div><div><strong>782 560 940</strong><span>Zadzwoń lub wyślij SMS — odpowiadam tego dnia</span></div></a>
          <a href="mailto:agatakasiuk@o2.pl" class="cway"><div class="cway-ic">✉️</div><div><strong>agatakasiuk@o2.pl</strong><span>E-mail — odpisuję do 24h</span></div></a>
          <a href="https://www.facebook.com/p/Angielski-Agata-Lasyk-100090887115100/" target="_blank" class="cway"><div class="cway-ic">👍</div><div><strong>Facebook: Angielski Agata Lasyk</strong><span>Napisz na Messengerze</span></div></a>
        </div>
        <!-- GOOGLE MAPS EMBED -->
        <div class="map-wrap reveal rd3">
          <iframe
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d500!2d16.8486799!3d50.789625!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x470e33415705b923%3A0xf763fb0ee90d12fa!2sAngielski%20Agata%20Lasyk!5e0!3m2!1spl!2spl!4v1699000000000!5m2!1spl!2spl"
            width="100%"
            height="300"
            style="border:0;display:block"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            title="Angielski Agata Lasyk – mapa dojazdu">
          </iframe>
          <div class="map-label">
            <span class="map-label-icon">📍</span>
            <div class="map-label-text">
              <strong>Angielski Agata Lasyk</strong>
              <span>ul. Słowiańska 12a, 58-210 Łagiewniki</span>
            </div>
          </div>
        </div>
      </div>
      <div class="contact-form-box reveal rd2">
        <div class="cfb-title">Wyślij zapytanie</div>
        <p class="cfb-sub">Odpiszę w ciągu kilku godzin.</p>
        <form onsubmit="submitForm(event)">
          <div class="field-row">
            <div class="field"><label>Imię i nazwisko</label><input type="text" placeholder="Anna Kowalska" required></div>
            <div class="field"><label>Telefon</label><input type="tel" placeholder="603 XXX XXX" required></div>
          </div>
          <div class="field"><label>Kogo dotyczy lekcja?</label>
            <select required>
              <option value="">Wybierz...</option>
              <option>Dziecko — klasy 1–3</option>
              <option>Dziecko — klasy 4–6</option>
              <option>Dziecko — klasy 7–8 / egzamin ósmoklasisty</option>
              <option>Liceum / matura podstawowa</option>
              <option>Liceum / matura rozszerzona</option>
              <option>Dorosły / konwersacje</option>
              <option>Warsztaty / zajęcia grupowe</option>
            </select>
          </div>
          <div class="field"><label>Tryb zajęć</label>
            <select>
              <option>Stacjonarnie — Łagiewniki</option>
              <option>Online</option>
              <option>Nie mam preferencji</option>
            </select>
          </div>
          <div class="field"><label>Wiadomość <span style="color:var(--text-muted);font-weight:300;font-size:12px">(opcjonalnie)</span></label>
            <textarea placeholder="Np. Szukam lekcji od września, córka ma zaległości z kl. 6..."></textarea>
          </div>
          <button type="submit" class="form-btn" id="formBtn">Wyślij zapytanie →</button>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- ── FOOTER ── -->
<footer>
  <div class="footer-top">
    <div>
      <div class="footer-brand-name">Angielski Agata Lasyk</div>
      <p class="footer-brand-desc">Korepetycje z języka angielskiego dla dzieci i dorosłych w Łagiewnikach. Stacjonarnie i online.</p>
    </div>
    <div class="footer-nav">
      <h5>Strona</h5>
      <a href="#oferta">Oferta</a>
      <a href="#omnie">O mnie</a>
      <a href="#lekcje">Jak to działa</a>
      <a href="#cennik">Cennik</a>
      <a href="#faq">FAQ</a>
    </div>
    <div class="footer-nav">
      <h5>Kontakt</h5>
      <a href="tel:782560940" class="footer-contact-item">📞 782 560 940</a>
      <a href="mailto:agatakasiuk@o2.pl" class="footer-contact-item">✉️ agatakasiuk@o2.pl</a>
      <a href="https://www.facebook.com/p/Angielski-Agata-Lasyk-100090887115100/" target="_blank" class="footer-contact-item">👍 Facebook</a>
      <div class="footer-contact-item">📍 ul. Słowiańska 12a, Łagiewniki</div>
    </div>
  </div>
  <div class="footer-bottom">
    <p class="footer-copy">© 2025 Angielski Agata Lasyk · Łagiewniki · Wszelkie prawa zastrzeżone</p>
    <a href="https://www.facebook.com/p/Angielski-Agata-Lasyk-100090887115100/" target="_blank" class="footer-fb">👍 Obserwuj na Facebooku</a>
  </div>
</footer>

<script>
// Nav scroll
window.addEventListener('scroll',()=>{
  document.getElementById('nav').classList.toggle('scrolled',scrollY>60);
});

// Tabs
document.querySelectorAll('.tab-btn').forEach(btn=>{
  btn.addEventListener('click',()=>{
    const t=btn.dataset.tab;
    btn.closest('.container').querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.tab-pane').forEach(p=>p.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('tab-'+t).classList.add('active');
  });
});

// FAQ accordion
function toggleFaq(btn){
  const item=btn.parentElement;
  const wasOpen=item.classList.contains('open');
  document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('open'));
  if(!wasOpen)item.classList.add('open');
}

// Scroll reveal
const obs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{if(e.isIntersecting)e.target.classList.add('visible')});
},{threshold:.1});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

// Form submit
function submitForm(e){
  e.preventDefault();
  const btn=document.getElementById('formBtn');
  btn.textContent='✓ Wysłano! Odezwę się wkrótce';
  btn.style.background='#0D7377';
  btn.disabled=true;
}
</script>
</body>
</html>
