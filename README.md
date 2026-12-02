<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>A Little Birthday Fairytale</title>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Playfair+Display:ital,wght@1,600&family=Quicksand:wght@500;700&display=swap" rel="stylesheet">
<style>
@property --c1{syntax:'<color>';inherits:true;initial-value:#2b2452}
@property --c2{syntax:'<color>';inherits:true;initial-value:#5b4a8f}
@property --c3{syntax:'<color>';inherits:true;initial-value:#e9a6c9}
:root{--cream:#fff6e8;--ink:#4a3a66;--c1:#2b2452;--c2:#5b4a8f;--c3:#e9a6c9;transition:--c1 1.8s,--c2 1.8s,--c3 1.8s;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--cream:#fff1f6}}
:root[data-theme=dark]{--cream:#fff1f6}
:root[data-s="2"]{--c1:#7fb6e8;--c2:#cfc4f7;--c3:#ffd9e8}
:root[data-s="3"]{--c1:#4a3c86;--c2:#a98ad6;--c3:#ffb8d9}
:root[data-s="4"]{--c1:#8ec9ee;--c2:#e6d3ff;--c3:#fff0e0}
:root[data-s="5"]{--c1:#1d1740;--c2:#53307f;--c3:#ff8fbd}
html,body{height:100%;margin:0;overflow:hidden;font-family:Quicksand,system-ui,sans-serif;color:var(--cream);background:#2b2452;-webkit-tap-highlight-color:transparent;touch-action:manipulation}
#sky{position:fixed;inset:0;background:linear-gradient(180deg,var(--c1),var(--c2) 60%,var(--c3))}
#fx{position:fixed;inset:0;width:100%;height:100%;pointer-events:none}
.cloud{position:fixed;left:0;background:#fff;border-radius:99px;opacity:.17;animation:drift linear infinite;pointer-events:none}
.cloud:before,.cloud:after{content:"";position:absolute;background:inherit;border-radius:50%}
.cloud:before{width:42%;height:160%;left:14%;top:-75%}.cloud:after{width:34%;height:125%;right:14%;top:-50%}
@keyframes drift{from{transform:translateX(-50vw)}to{transform:translateX(130vw)}}
@keyframes float{50%{transform:translateY(-10px)}}
@keyframes fin{to{opacity:1;transform:none}}
.hand{font-family:Caveat,cursive;font-weight:600}.serif{font-family:'Playfair Display',Georgia,serif;font-style:italic;font-weight:600}
.sc{position:fixed;inset:0;z-index:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:calc(max(12px,env(safe-area-inset-top)) + 6vh) 16px calc(max(12px,env(safe-area-inset-bottom)) + 6vh);opacity:0;visibility:hidden;transform:scale(1.1);transition:opacity 1s,transform 1.4s,visibility 0s 1s}
.sc.on{opacity:1;visibility:visible;transform:none;transition:opacity 1.1s .3s,transform 1.5s .3s}
.btn,.ghost{font:700 1rem Quicksand,sans-serif;border:0;border-radius:99px;cursor:pointer;transition:transform .2s,opacity .3s}
.btn{padding:.85em 1.5em;color:#fff;background:linear-gradient(135deg,#ff8fc0,#b9a0f0);box-shadow:0 6px 24px #ff9fc88c}
.ghost{padding:.5em 1.1em;font-size:.9rem;background:#ffffff30;border:2px solid #ffffff80;color:inherit}
.btn:active,.ghost:active{transform:scale(.92)}.btn:disabled{opacity:.35}
.nav{display:flex;gap:14px;margin-top:6px}
/* S1 */
#s1 .sub{font-size:clamp(1.8rem,8vw,3rem);margin:0;text-align:center;color:#ffd1e6;text-shadow:0 0 22px #ff9fc8aa;line-height:1.1}
#cd{display:flex;gap:10px;margin:12px 0 4px}
.t{width:min(19vw,86px);padding:12px 0 9px;text-align:center;border-radius:20px;background:#ffffff1f;border:1.5px solid #ffffff4d}
.t b{display:block;font:italic 600 clamp(1.7rem,8.5vw,2.7rem) 'Playfair Display',serif}
.t i{font:700 .62rem Quicksand;opacity:.85;letter-spacing:.1em;font-style:normal}
.pop{animation:pop .5s}@keyframes pop{40%{transform:scale(1.25);color:#ffc2dd}}
#cdn{margin:0 0 14px;opacity:.85;font-size:1rem;text-align:center}
.go{font-size:1.25rem;padding:.9em 2.3em;position:relative;overflow:hidden;animation:glow 2s infinite}
.go:after{content:"";position:absolute;top:0;left:-60%;width:40%;height:100%;background:linear-gradient(90deg,#fff0,#ffffff90,#fff0);transform:skewX(-20deg);animation:shine 2.6s infinite}
@keyframes glow{50%{box-shadow:0 0 38px 8px #ff9fc8aa}}@keyframes shine{to{left:130%}}
.moon{position:absolute;top:7vh;right:9vw;width:68px;height:68px;border-radius:50%;background:radial-gradient(circle at 35% 35%,#fffbe8,#ffe9b8);box-shadow:0 0 50px 14px #ffe9b866;animation:float 6s infinite}
.fz{position:absolute;left:7vw;bottom:3vh;width:74px;animation:float 3.5s infinite}
svg .wing{transform-origin:40px 62px;animation:wg .35s ease-in-out infinite alternate}@keyframes wg{to{transform:scaleX(.8)}}
/* S2 */
#s2{display:block;padding:0}
.lay{position:absolute;left:0;bottom:0;width:260vw;height:100%;will-change:transform}
.hill{position:absolute;border-radius:50% 50% 0 0}
.tr{position:absolute;bottom:20vh;width:12px;height:80px;background:#c9a7d9}
.tr i{position:absolute;left:50%;top:-44px;width:92px;height:92px;margin-left:-46px;border-radius:50%;background:radial-gradient(circle at 40% 35%,#ffe3ef,#ffb3d4)}
.gr{position:absolute;bottom:0;left:0;width:100%;height:22vh;border-radius:50% 50% 0 0/26px;background:linear-gradient(#ffe9f3,#fff0e0)}
.fw{position:absolute;animation:float 3s infinite}
#hero{position:absolute;bottom:19vh;width:76px;z-index:3;cursor:pointer}
.walk .hv{animation:bob .4s infinite}.hop .hv{animation:hop .6s}
@keyframes bob{50%{transform:translateY(-7px) rotate(3deg)}}@keyframes hop{40%{transform:translateY(-60px) rotate(-8deg)}}
#door{position:absolute;left:175vw;bottom:20vh;cursor:pointer;z-index:2}
.arch{position:relative;width:100px;height:156px;border:6px solid #cdb8ff;border-radius:56px 56px 4px 4px;background:radial-gradient(circle at 50% 70%,#fff,#ffe0f0 55%,#ffd1e6);perspective:600px}
#door:not(.open) .arch{animation:dg 2s infinite}@keyframes dg{50%{box-shadow:0 0 40px 10px #ffb3d4}}
.panel{position:absolute;inset:0;border-radius:50px 50px 0 0;background:linear-gradient(135deg,#ffb3d4,#b9a0f0);transform-origin:left;transition:transform 1.5s cubic-bezier(.5,0,.2,1)}
.open .panel{transform:rotateY(-112deg)}
.panel:after{content:"";position:absolute;right:12px;top:55%;width:10px;height:10px;border-radius:50%;background:#ffe27a}
#hint{position:absolute;left:50%;top:-48px;transform:translateX(-50%);white-space:nowrap;font-size:1.6rem;color:#7a4fb0;opacity:0;transition:opacity 1s}
#hint.show{opacity:1;animation:float 2s infinite}
#bloom{position:fixed;z-index:30;left:50%;top:50%;width:20px;height:20px;margin:-10px;border-radius:50%;background:radial-gradient(#fff 40%,#ffe0f0 70%);opacity:0;transform:scale(0);transition:transform 1.7s ease-in,opacity .9s;pointer-events:none}
#bloom.go{opacity:1;transform:scale(150)}
/* S3 */
#prog{font-size:1.7rem}#bar{display:flex;gap:6px}#bar i{width:8px;height:8px;border-radius:50%;background:#ffffff55;transition:.4s}#bar i.on{background:#fff;transform:scale(1.5)}
#stage{perspective:1100px;width:100%;display:flex;justify-content:center;margin:10px 0 4px}
.card{width:min(84vw,340px);height:min(52vh,400px);position:relative;cursor:pointer;animation:arr var(--d) var(--e) both}
.card.out{animation:none;transition:.35s;opacity:0;transform:translateX(var(--o)) rotate(var(--ro))}
@keyframes arr{from{opacity:0;transform:var(--from)}}
.in{position:absolute;inset:0;transform-style:preserve-3d;transition:transform .85s cubic-bezier(.3,1.3,.5,1)}
.card.flip .in{transform:rotateY(180deg)}
.f,.b{position:absolute;inset:0;box-sizing:border-box;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:var(--rd);border:5px var(--bs) var(--ac);background:linear-gradient(160deg,var(--b1),var(--b2));display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px;text-align:center;box-shadow:0 18px 50px #2b245266;color:var(--ink)}
.b{transform:rotateY(180deg)}
.em{font-size:4.2rem;animation:float 3s infinite}
.f h3{font:italic 600 1.8rem 'Playfair Display',serif;color:var(--ac);margin:.3em 0}
.f small{font:600 1.2rem Caveat;opacity:.65}
.b p{font:600 clamp(1.3rem,5.4vw,1.6rem)/1.3 Caveat;margin:0}
.b:before{content:"♡";position:absolute;top:10px;left:16px;font-size:1.5rem;color:var(--ac)}
/* S4 */
#s4{color:var(--ink)}#s4 h2{margin:0;font-size:2.3rem;color:#7a4fb0}
.pol{width:min(76vw,290px);background:#fff;padding:12px 12px 16px;box-shadow:0 14px 40px #4a3a6640;position:relative;text-align:center;animation:pin .9s cubic-bezier(.2,1,.3,1) both;transform:rotate(var(--r))}
.pol:before{content:"";position:absolute;top:-12px;left:50%;width:84px;height:24px;margin-left:-42px;background:#ffc2dd99;transform:rotate(-4deg)}
@keyframes pin{from{opacity:0;transform:translateX(var(--sx)) rotate(calc(var(--r)*5)) scale(.8)}to{transform:rotate(var(--r))}}
.ph{aspect-ratio:1;border-radius:4px;display:grid;place-items:center;font-size:3.4rem;background:linear-gradient(135deg,#ffd1e6,#cdb8ff,#bfe3ff) center/cover}
.pol b{display:block;font:600 1.7rem Caveat;margin-top:8px;color:#7a4fb0}.pol em{font:600 1.25rem Caveat;font-style:normal;opacity:.8}
#ms{min-height:min(52vh,370px);display:flex;align-items:center}
.fzd{position:absolute;bottom:-50px;pointer-events:none;animation:up linear infinite}@keyframes up{to{transform:translateY(-115vh) rotate(50deg)}}
#ap{position:fixed;inset:0;z-index:20;display:grid;place-items:center;background:#2b245288}#ap[hidden]{display:none}
.pn{width:min(86vw,340px);background:var(--cream);border-radius:22px;padding:18px;display:flex;flex-direction:column;gap:10px;color:var(--ink)}
.pn h3{margin:0;font-size:1.8rem}.pn input{font:600 1rem Quicksand;padding:10px;border:2px solid #cdb8ff;border-radius:12px;background:#fff;color:var(--ink)}
.pn .ghost{color:var(--ink);border-color:#cdb8ff}
/* S5 */
#hb{margin:0;text-align:center;font-size:clamp(2rem,10vw,3.2rem);line-height:1.05;text-shadow:0 0 24px #ff9fc8aa}
#hb span{display:inline-block;opacity:0;transform:translateY(20px);animation:fin .8s forwards}
#hb em{display:block;font-size:1.1em;color:#ffc2dd;font-style:normal;opacity:0;animation:fin 1s 2.2s forwards}
#cake{height:min(34vh,260px);width:auto;aspect-ratio:260/230;cursor:pointer;animation:rise 1.8s .4s cubic-bezier(.2,1,.3,1) both}
@keyframes rise{from{opacity:0;transform:translateY(60px) scale(.7)}}
.fl{transform-box:fill-box;transform-origin:50% 100%;animation:fk .25s alternate infinite}@keyframes fk{to{transform:scale(1.12,.9) rotate(5deg)}}
.gl{animation:glow2 1.4s alternate infinite}@keyframes glow2{to{opacity:.6}}
.b5 .fl,.b5 .gl{display:none}
#wish{font-size:1.5rem;margin:0;text-align:center}
#env{background:none;border:0;color:inherit;font-size:3rem;opacity:0;transform:scale(0);pointer-events:none;transition:.8s cubic-bezier(.3,1.8,.5,1);cursor:pointer;padding:0}
#env small{display:block;font:600 1.3rem Caveat}
#env.show{opacity:1;transform:none;pointer-events:auto}
#lt{position:fixed;inset:0;z-index:40;display:grid;place-items:center;background:#1d174099;opacity:0;visibility:hidden;transition:.6s}#lt.on{opacity:1;visibility:visible}
.pp{box-sizing:border-box;width:min(90vw,430px);max-height:80vh;overflow:auto;color:var(--ink);background:#fff6e8 repeating-linear-gradient(transparent 0 33px,#eadcf7 33px 34px);border-radius:10px;padding:24px;box-shadow:0 0 70px #ffb3d4;transform:scale(.2) translateY(60vh) rotate(-8deg);transition:transform 1.3s cubic-bezier(.2,1.1,.3,1)}
#lt.on .pp{transform:none}
.pp h2{margin:0 0 6px;font-size:2rem;color:#d6558f}
.pp p{font:600 1.4rem/34px Caveat;margin:0 0 6px;opacity:0;transform:translateY(10px)}
#lt.on .pp p{animation:fin 1s forwards}
#mu{position:fixed;z-index:50;top:max(10px,env(safe-area-inset-top));right:12px;width:42px;height:42px;border-radius:50%;border:1.5px solid #ffffff80;background:#ffffff30;color:#fff;font-size:1.2rem;cursor:pointer}
#pz{width:min(92vw,380px);display:flex;flex-direction:column;align-items:center;gap:14px;min-height:min(46vh,340px);justify-content:center}
.q{font-size:1.7rem;text-align:center;margin:0;color:#6a3fa0;line-height:1.1}
.slots{display:flex;gap:8px;justify-content:center}
.slots span,.tile{width:12vw;max-width:52px;aspect-ratio:1;border-radius:12px}
.slots span{border:2.5px dashed #b9a0f0;display:grid;place-items:center;font:700 1.5rem Quicksand;background:#ffffff80;color:#7a4fb0}
.slots.ok span{background:#ffd1e6;border-style:solid;animation:pop .5s}
.tile{border:0;font:700 1.4rem Quicksand;background:linear-gradient(135deg,#ff8fc0,#b9a0f0);color:#fff;box-shadow:0 4px 14px #ff9fc880}.tile:disabled{opacity:.2}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;width:100%}
.mc{aspect-ratio:1;border:0;border-radius:14px;background:linear-gradient(135deg,#ffb3d4,#cdb8ff);transition:transform .4s,background .3s;box-shadow:0 4px 12px #b9a0f080}
.mc i{opacity:0;font-style:normal;font-size:1.9rem;transition:.3s}
.mc.up{background:#fff6e8;transform:rotateY(360deg)}.mc.up i{opacity:1}.mc.ok{background:#ffd1e6}
.opts{display:flex;flex-direction:column;gap:10px;width:100%}.op{width:100%}
.shake{animation:sh .4s}@keyframes sh{25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
.lb{position:fixed;left:0;right:0;height:0;background:#0b0820;z-index:35;transition:height 1.2s;pointer-events:none}#lb1{top:0}#lb2{bottom:0}
:root:is([data-s="2"],[data-s="3"],[data-s="4"],[data-s="5"]) .lb{height:6vh}
#wipe{position:fixed;z-index:34;top:-10vh;bottom:-10vh;left:-60vw;width:50vw;background:linear-gradient(100deg,#fff0,#ffffffd0 50%,#fff0);transform:skewX(-18deg);pointer-events:none;opacity:0}
#wipe.act{animation:wipe .9s ease-in}@keyframes wipe{0%{opacity:1;left:-60vw}100%{opacity:0;left:130vw}}
.sc.push{animation:push .9s cubic-bezier(.2,.8,.2,1)}@keyframes push{from{transform:scale(1.08)}}
#ttl{position:fixed;inset:0;z-index:36;display:grid;place-items:center;text-align:center;background:radial-gradient(#1d174088,#1d1740e8);font:italic 600 clamp(2.2rem,11vw,3.6rem) 'Playfair Display',serif;color:#fff6e8;text-shadow:0 0 30px #ff9fc8;opacity:0;pointer-events:none}
#ttl small{display:block;font-size:.55em;color:#ffc2dd}
#ttl.act{animation:ttl 2.6s forwards}@keyframes ttl{0%{opacity:0;letter-spacing:.25em}25%,70%{opacity:1;letter-spacing:.03em}100%{opacity:0;letter-spacing:.06em}}
#cap{position:fixed;z-index:37;left:0;right:0;bottom:1.1vh;text-align:center;font:italic 600 1rem 'Playfair Display',serif;color:#fff6e8;opacity:0;pointer-events:none;text-shadow:0 1px 8px #000a}
#cap.act{animation:cap 4.5s forwards}@keyframes cap{0%{opacity:0;transform:translateY(8px)}12%,85%{opacity:1;transform:none}100%{opacity:0}}
#pk{display:flex;gap:10px;font-size:1.7rem}#pk span{opacity:.25;filter:grayscale(1);transition:.5s}#pk span.on{opacity:1;filter:none;animation:pop .6s;text-shadow:0 0 14px #ffe27a}
.arena{position:relative;width:100%;height:min(42vh,320px);border-radius:22px;overflow:hidden;background:#ffffff45;border:2px dashed #b9a0f0;touch-action:none}
.star{position:absolute;top:-50px;font-size:2.2rem;padding:6px;cursor:pointer;animation:fall linear forwards;user-select:none}@keyframes fall{to{transform:translateY(50vh) rotate(200deg)}}
.slots.ok span{background:#ffd1e6;border-style:solid;animation:wave .7s calc(var(--k)*.1s) both}@keyframes wave{40%{transform:translateY(-14px) scale(1.15)}}
.tile{animation:float 2.4s calc(var(--k)*.25s) infinite}
.mc.ok{animation:pop .5s}.op:disabled{opacity:.4}
#song{font-size:1.45rem;margin:0 0 12px;text-align:center;max-width:86vw;line-height:1.15;color:#ffd1e6}#song small{display:block;font:600 1rem Quicksand;opacity:.75;margin-top:4px;transition:opacity .6s}.fz{left:3vw;width:58px}
</style></head><body>
<div id="sky"></div><canvas id="fx"></canvas>
<button id="mu" aria-label="Toggle sound">🔊</button>

<section class="sc on" id="s1"><div class="moon"></div>
<p class="sub hand">Someone’s special day is getting closer…</p>
<div id="cd"><div class="t"><b id="d">00</b><i>DAYS</i></div><div class="t"><b id="h">00</b><i>HOURS</i></div><div class="t"><b id="m">00</b><i>MINUTES</i></div><div class="t"><b id="s">00</b><i>SECONDS</i></div></div>
<p id="cdn" class="serif"></p><p id="song" class="hand">Listen to Dandelions by Ruth B while you wait for your birthday 🎵<small id="hint1">tap anywhere to start the music</small></p><button class="btn go" id="start">START ✦</button><div class="fz" id="f1"></div></section>

<section class="sc" id="s2"><div class="lay" id="L1"></div><div class="lay" id="L2"></div>
<div class="lay" id="L3"><div class="gr"></div>
<div id="door"><div id="hint" class="hand">✨ tap the door ✨</div><div class="arch"><div class="panel"></div></div></div>
<div id="hero"><div class="hv" id="f2"></div></div></div></section>
<div id="bloom"></div><div class="lb" id="lb1"></div><div class="lb" id="lb2"></div><div id="wipe"></div><div id="ttl"></div><div id="cap"></div>

<section class="sc" id="s3"><div id="prog" class="hand"></div><div id="bar"></div><div id="stage"></div>
<div class="nav"><button class="btn" id="pv">‹ Back</button><button class="btn" id="nx">Next ›</button></div></section>

<section class="sc" id="s4"><h2 class="hand">A few little puzzles</h2><div id="pp2" class="hand" style="font-size:1.4rem"></div><div id="pk"></div><div id="pz"></div><button class="ghost" id="sk">Skip to finale ›</button></section>

<section class="sc" id="s5"><h1 id="hb" class="serif"></h1><svg id="cake" viewBox="0 0 260 230"></svg><p id="wish" class="hand"></p>
<button id="env">💌<small>open your letter</small></button></section>
<div id="lt"><div class="pp" id="pp"></div></div>

<script>
/* ============ EDIT ME ============ */
const CONFIG={
 name:"Dr. Shreya Sharma",             // her name
 month:11, day:3,                      // December 3 (month is 0-based)
 letter:[
  "Happy birthday! People say “sister” loosely, but I mean it exactly: you’re the one I’m proud of before you’ve even done the thing.",
  "I’ve seen how hard you work when nobody is clapping. Keep going. NEET 2027 is not a monster, it’s a door, and you already hold the key: your patience, your stubborn heart, and the way you never give up on people.",
  "Someday a scared patient will look at you and feel safe, and I’ll remember this page and smile. Study hard, sleep enough, laugh a lot, and ask me for anything, always.",
  "I wish you every dream you’ve whispered, and a few you haven’t dared to yet."
 ]};
const MSG=[ // h = card front title, m = message on the back ({n} = her name)
 {h:"Psst… this is for you",m:"Happy birthday, {n}! Yes, I’m already calling you Dr. I’m just early. Tap through, there’s a lot I want to tell you. 💗"},
 {h:"Official Notice",m:"By order of your biggest fan: you are now one year closer to the white coat. Please start practising your signature and your calm face for chaotic patients."},
 {h:"Little Sister Energy",m:"I got the sister who steals my jokes, wins every argument and still leaves me feeling lucky. I’m not even mad."},
 {h:"Fun Fact",m:"Fun fact: you have survived every single “I can’t do this” day so far. Perfect record. Doctors love a good track record."},
 {h:"Thank You",m:"Thanks for being the person I can tell anything. Your “okay, tell me everything” voice should honestly be taught in med school."},
 {h:"Your Superpower",m:"You notice when someone is hurting. That’s the part of being a doctor no textbook teaches, and you already have it."},
 {h:"Study Break Rules",m:"Rule 1: drink water. Rule 2: sleep. Rule 3: a meme break is medically necessary. I’ll write the prescription anytime."},
 {h:"NEET 2027",m:"On the heavy days: one chapter, one question, one day at a time. It all adds up, and I’ll be cheering the loudest on result day."},
 {h:"Bad Days Allowed",m:"You’re allowed to be tired, to cry over a mock test, to eat dessert first. Just don’t let the bad day have the last word. Come tell me, I’ll listen."},
 {h:"One Last Card",m:"I wish you every single thing you want: the seat, the white coat, and people who deserve you. Now go find the next door…"}];
/* ================================== */
const C=CONFIG,$=i=>document.getElementById(i),R=(a,b)=>a+Math.random()*(b-a),nm=s=>s.split('{n}').join(C.name),esc=s=>String(s).replace(/[&<>"]/g,c=>'&#'+c.charCodeAt(0)+';');
const COL=['#ffc2dd','#cdb8ff','#bfe3ff','#fff6e8','#ffe27a','#ff9fc8'];
const FAIRY=`<svg viewBox="0 0 80 110"><g class="wing"><ellipse cx="14" cy="62" rx="16" ry="24" fill="#bfe3ff" opacity=".75" transform="rotate(-20 14 62)"/><ellipse cx="66" cy="62" rx="16" ry="24" fill="#bfe3ff" opacity=".75" transform="rotate(20 66 62)"/></g><rect x="30" y="90" width="7" height="16" rx="3.5" fill="#ffe3d0"/><rect x="43" y="90" width="7" height="16" rx="3.5" fill="#ffe3d0"/><path d="M40 56L62 94Q40 102 18 94Z" fill="#ff9fc8"/><circle cx="20" cy="30" r="9" fill="#7a5aa6"/><circle cx="60" cy="30" r="9" fill="#7a5aa6"/><circle cx="40" cy="38" r="22" fill="#ffe3d0"/><path d="M18 36Q20 12 40 14Q60 12 62 36Q50 22 40 24Q30 22 18 36Z" fill="#7a5aa6"/><ellipse cx="32" cy="40" rx="3.2" ry="4.2" fill="#3a2a55"/><ellipse cx="48" cy="40" rx="3.2" ry="4.2" fill="#3a2a55"/><circle cx="33" cy="38.5" r="1.2" fill="#fff"/><circle cx="49" cy="38.5" r="1.2" fill="#fff"/><circle cx="25" cy="48" r="4" fill="#ff9fc8" opacity=".6"/><circle cx="55" cy="48" r="4" fill="#ff9fc8" opacity=".6"/><path d="M35 49Q40 54 45 49" stroke="#3a2a55" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M40 0L43 8H51L45 13L47 21L40 16L33 21L35 13L29 8H37Z" fill="#ffe27a"/></svg>`;
$('f1').innerHTML=FAIRY;$('f2').innerHTML=FAIRY;

/* ---------- sound ---------- */
let AC,mute=false;try{mute=localStorage.getItem('bm')=='1'}catch(e){}
$('mu').textContent=mute?'🔇':'🔊';
$('mu').onclick=()=>{mute=!mute;window.bgmMute&&bgmMute();if(!mute&&AC)AC.resume();$('mu').textContent=mute?'🔇':'🔊';try{localStorage.setItem('bm',mute?1:0)}catch(e){}SFX.tap()};
function snd(f,d=.25,ty='sine',v=.07,at=0){if(mute)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime+at;o.type=ty;o.frequency.value=f;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d)}catch(e){}}
const SFX={tap:()=>snd(660,.12),pop:()=>snd(880,.1,'triangle'),flip:()=>{snd(500,.1,'triangle');snd(760,.16,'triangle',.06,.06)},chime:()=>[523,659,784,1047].forEach((f,i)=>snd(f,.5,'sine',.06,i*.09)),open:()=>[392,523,659,784,1047,1319].forEach((f,i)=>snd(f,.8,'sine',.06,i*.12)),boom:()=>{snd(110,.4,'sawtooth',.04);snd(1600,.15,'triangle',.03,.05)}};

/* ---------- background music: soft music-box lullaby (original, synthesized) ---------- */
let MON=0;
function music(){if(MON)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();AC.resume()}catch(e){return}MON=1;
 const MG=AC.createGain(),dl=AC.createDelay(),fb=AC.createGain();MG.gain.value=.8;dl.delayTime.value=.45;fb.gain.value=.38;MG.connect(AC.destination);MG.connect(dl);dl.connect(fb);fb.connect(dl);dl.connect(AC.destination);
 const CH=[[261.6,329.6,392],[220,261.6,329.6],[174.6,220,261.6],[196,246.9,293.7]],ME=[[784,659,784,1047],[880,784,659,784],[698.5,880,784,698.5],[784,587.3,659,587.3]],AR=[0,1,2,1,0,1,2,1];let st=0;
 const nt=(f,t,d,v)=>{const o=AC.createOscillator(),g=AC.createGain();o.type='sine';o.frequency.value=f;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(MG);o.start(t);o.stop(t+d)};
 const bar=()=>{if(mute||document.hidden)return;const t=AC.currentTime+.05,c=CH[st%4],m=ME[st%4];st++;nt(c[0]/2,t,2.3,.05);for(let i=0;i<8;i++){nt(c[AR[i]]*2,t+i*.3,1.2,.03);if(i%2==0)nt(m[i/2],t+i*.3,1.7,.045)}};
 setInterval(bar,2400);bar()}
document.addEventListener('visibilitychange',()=>{try{document.hidden?AC&&AC.suspend():AC&&AC.resume()}catch(e){}});
/* ---------- background canvas: stars, hearts, fireworks, confetti ---------- */
const cv=$('fx'),X=cv.getContext('2d'),DPR=Math.min(devicePixelRatio||1,1.5),P=[];let W,H;
function rs(){W=innerWidth;H=innerHeight;cv.width=W*DPR;cv.height=H*DPR;X.setTransform(DPR,0,0,DPR,0,0)}addEventListener('resize',rs);rs();
const sm=innerWidth<700,ST=Array.from({length:sm?55:105},()=>({x:Math.random(),y:Math.random(),r:R(.4,1.8),t:R(0,6),s:R(.5,1.5)})),FL=Array.from({length:sm?10:18},()=>({x:R(0,W),y:R(0,H),s:R(7,16),v:R(.2,.6),p:R(0,6),c:COL[R(0,3)|0]}));
function heart(x,y,s){X.beginPath();X.moveTo(x,y+s*.3);X.bezierCurveTo(x-s,y-s*.5,x-s*.6,y-s*1.1,x,y-s*.4);X.bezierCurveTo(x+s*.6,y-s*1.1,x+s,y-s*.5,x,y+s*.3);X.fill()}
let last=0;function loop(t){const dt=Math.min((t-last)/16.7,3);last=t;X.clearRect(0,0,W,H);X.fillStyle='#fff';
 for(const s of ST){X.globalAlpha=.3+.7*Math.abs(Math.sin(t/800*s.s+s.t));X.beginPath();X.arc(s.x*W,s.y*H*.92,s.r,0,6.3);X.fill()}
 for(const f of FL){f.y-=f.v*dt;if(f.y<-30){f.y=H+30;f.x=R(0,W)}X.globalAlpha=.42;X.fillStyle=f.c;heart(f.x+Math.sin(t/900+f.p)*14,f.y,f.s)}
 for(let i=P.length-1;i>=0;i--){const p=P[i];p.l-=dt;if(p.l<=0){P.splice(i,1);continue}p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=p.g*dt;X.globalAlpha=Math.min(1,p.l/30);X.fillStyle=p.c;
  if(p.k=='c'){X.save();X.translate(p.x,p.y);X.rotate(p.l/9);X.fillRect(-4,-2,8,4);X.restore()}else if(p.k=='h')heart(p.x,p.y,p.s);else{X.beginPath();X.arc(p.x,p.y,2.3,0,6.3);X.fill()}}
 requestAnimationFrame(loop)}requestAnimationFrame(loop);
const burst=(x,y,n=44)=>{const c=COL[R(0,6)|0];for(let i=0;i<n;i++){const a=R(0,6.28),s=R(1.5,5);P.push({k:'s',x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,g:.05,l:R(50,90),c})}};
const confetti=n=>{for(let i=0;i<n;i++)P.push({k:'c',x:R(0,W),y:-10,vx:R(-1.5,1.5),vy:R(1,4),g:.03,l:R(120,220),c:COL[R(0,6)|0]})};
const hearts=(x,y,n=12)=>{for(let i=0;i<n;i++)P.push({k:'h',x,y,vx:R(-2,2),vy:R(-4,-1),g:-.01,l:R(60,110),s:R(6,14),c:COL[R(0,2)|0]})};
for(let i=0;i<5;i++){const c=document.createElement('div');c.className='cloud';c.style.cssText=`top:${R(4,78)}vh;width:${R(130,250)}px;height:${R(30,50)}px;animation-duration:${R(60,110)}s;animation-delay:-${R(0,90)}s`;document.body.append(c)}
['s3','s4'].forEach(id=>{for(let i=0;i<7;i++){const e=document.createElement('span');e.className='fzd';e.textContent=['🌸','✨','🦋','💗','⭐','☁️','🌷'][i];e.style.cssText=`left:${R(3,92)}vw;font-size:${R(16,30)}px;animation-duration:${R(12,24)}s;animation-delay:-${R(0,20)}s;opacity:.8`;$(id).append(e)}});

/* ---------- scene 1: countdown (visitor's local time zone) ---------- */
function tick(){const n=new Date(),y=n.getFullYear(),a=new Date(y,C.month,C.day),b=new Date(y,C.month,C.day+1),today=n>=a&&n<b,t=n>=b?new Date(y+1,C.month,C.day):a;
 const s=today?0:Math.max(0,Math.floor((t-n)/1000)),v=[s/86400|0,s%86400/3600|0,s%3600/60|0,s%60];
 ['d','h','m','s'].forEach((k,i)=>{const e=$(k),tx=String(v[i]).padStart(2,'0');if(e.textContent!=tx){e.textContent=tx;e.classList.remove('pop');void e.offsetWidth;e.classList.add('pop')}});
 $('cdn').textContent=today?'🎉 It’s today! 🎉':'until '+t.toLocaleDateString(undefined,{month:'long',day:'numeric'})+', in your own time zone'}
tick();setInterval(tick,1000);

/* ---------- scene control ---------- */
const TT={2:['Chapter One','The Journey','Somewhere beyond the hills, a little door is waiting…'],3:['Chapter Two','Little Messages','A few words, just for you…'],4:['Chapter Three','The Puzzles','Solve them all to find the key…'],5:['The Finale','Make a Wish','And now, the best part…']};
function re(e){e.classList.remove('act');void e.offsetWidth;e.classList.add('act')}
function cap(t){const c=$('cap');c.textContent=t;re(c)}
function cut(){re($('wipe'));const a=document.querySelector('.sc.on');if(a){a.classList.remove('push');void a.offsetWidth;a.classList.add('push')}snd(300,.35,'sawtooth',.02);snd(900,.25,'sine',.04,.1);burst(W/2,H/2,20)}
function go(n){clearInterval(window.iv4);if(n==1&&window.bgmReset)bgmReset();document.documentElement.dataset.s=n;document.querySelectorAll('.sc').forEach(e=>e.classList.toggle('on',e.id=='s'+n));const T=TT[n],h={2:walk,3:()=>card(0,1),4:puz,5:finale}[n];
 if(T){$('ttl').innerHTML=`<div><small class="hand">${T[0]}</small>${T[1]}</div>`;re($('ttl'));snd(262,1.2,'sine',.04);snd(392,1.2,'sine',.04,.15);snd(523,1.6,'sine',.04,.3);cut();setTimeout(()=>cap(T[2]),1700)}
 h&&setTimeout(h,T?2000:800)}
$('start').onclick=e=>{window.bgmFade&&bgmFade();music();SFX.chime();hearts(e.clientX||W/2,e.clientY||H/2,16);go(2)};

/* ---------- scene 2: the journey ---------- */
const L1=$('L1'),L2=$('L2'),L3=$('L3'),hero=$('hero');let arrived=0,opened=0;
for(let i=0;i<6;i++){L1.insertAdjacentHTML('beforeend',`<div class="hill" style="left:${i*46}vw;width:${R(60,80)}vw;height:${R(26,40)}vh;bottom:16vh;background:#c3b3ee"></div>`);L2.insertAdjacentHTML('beforeend',`<div class="hill" style="left:${i*44}vw;width:${R(70,90)}vw;height:${R(20,30)}vh;bottom:8vh;background:#f7b8d4"></div>`)}
for(let i=0;i<9;i++)L2.insertAdjacentHTML('beforeend',`<div class="tr" style="left:${i*26+R(0,10)}vw;transform:scale(${R(.8,1.3)})"><i></i></div>`);
for(let i=0;i<34;i++)L3.insertAdjacentHTML('beforeend',`<span class="fw" style="left:${R(0,250)}vw;bottom:${R(1,18)}vh;font-size:${R(18,32)}px;animation-delay:-${R(0,3)}s">${['🌷','🌸','🍄','🌼','🦋','✨','💗'][i%7]}</span>`);
function walk(){arrived=opened=0;$('door').classList.remove('open');$('hint').classList.remove('show');hero.classList.add('walk');let t0;
 const f=t=>{t0=t0||t;const k=Math.min((t-t0)/7000,1),e=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2,c=-130*e;
  L3.style.transform=`translate3d(${c}vw,0,0)`;L2.style.transform=`translate3d(${c*.55}vw,0,0)`;L1.style.transform=`translate3d(${c*.25}vw,0,0)`;hero.style.left=(10+140*e)+'vw';
  if(k<1)requestAnimationFrame(f);else{hero.classList.remove('walk');arrived=1;$('hint').classList.add('show')}};requestAnimationFrame(f)}
hero.onclick=e=>{e.stopPropagation();SFX.pop();const r=hero.getBoundingClientRect();hearts(r.left+r.width/2,r.top,10);hero.classList.add('hop');setTimeout(()=>hero.classList.remove('hop'),600)};
$('door').onclick=()=>{if(!arrived||opened)return;opened=1;$('door').classList.add('open');SFX.open();setTimeout(()=>$('bloom').classList.add('go'),900);setTimeout(()=>{go(3);setTimeout(()=>$('bloom').classList.remove('go'),900)},2600)};

/* ---------- scene 3: message cards ---------- */
const TH=[["#ffe0ee","#fff6e8","#e75a9b","28px","solid","💌"],["#e6dcff","#f6f0ff","#8a63d2","50px 12px","dashed","📜"],["#d7ecff","#f4faff","#4a90d9","18px","double","🌙"],["#fff3c9","#ffe6f0","#e0884a","40px 10px","dotted","🍪"],["#ffd9e6","#e6dcff","#d6558f","32px","solid","🥹"],["#dff5ff","#e8e0ff","#7a63d2","60px 20px","solid","✨"],["#ffe9d6","#fff6e8","#e86f8f","14px","dashed","🎧"],["#e8e0ff","#d7ecff","#8a63d2","36px","double","🌸"],["#ffe0ee","#d7ecff","#4a90d9","24px 48px","dotted","🏡"],["#fff6e8","#ffd1e6","#e75a9b","48px","solid","🚪"]];
const FR=[["translateX(-120vw) rotate(-25deg)","cubic-bezier(.2,.9,.3,1.1)","1s"],["translateY(-110vh) rotate(8deg)","cubic-bezier(.3,1.7,.5,1)","1.1s"],["scale(0) rotate(-360deg)","cubic-bezier(.2,1.2,.4,1)","1.1s"],["translateX(120vw) rotate(25deg)","cubic-bezier(.2,.9,.3,1.1)","1s"],["translateY(100vh) rotateX(70deg)","cubic-bezier(.2,1,.3,1)","1.2s"],["rotateY(90deg) scale(.6)","ease-out","1s"],["scale(2.8)","cubic-bezier(.2,1,.3,1)","1s"],["translate(-80vw,-80vh) rotate(-60deg)","cubic-bezier(.3,1.4,.5,1)","1.2s"],["translate(80vw,80vh) rotate(60deg)","cubic-bezier(.3,1.4,.5,1)","1.2s"],["translateY(40px) scale(.2)","cubic-bezier(.3,1.8,.5,1)","1s"]];
const NARR=["A message arrives…","Breaking news…","Two hearts, one story…","A scientific discovery…","A quiet thank you…","Something special, revealed…","Doctor’s orders…","A promise for the road ahead…","For the heavy days…","The final card…"];let ci=0;$('bar').innerHTML=MSG.map(()=>'<i></i>').join('');
function card(i,d){const st=$('stage'),old=st.firstElementChild;
 const mk=()=>{const T=TH[i%10],F=FR[i%10],c=document.createElement('div');c.className='card';c.style.cssText=`--from:${F[0]};--e:${F[1]};--d:${F[2]};--b1:${T[0]};--b2:${T[1]};--ac:${T[2]};--rd:${T[3]};--bs:${T[4]}`;
  c.innerHTML=`<div class="in"><div class="f"><div class="em">${T[5]}</div><h3>${esc(MSG[i].h)}</h3><small>tap to flip</small></div><div class="b"><p>${esc(nm(MSG[i].m))}</p></div></div>`;
  c.onclick=()=>{if(c.classList.contains('flip')){c.classList.remove('flip');SFX.flip()}else{c.classList.add('flip');SFX.flip();hearts(c.getBoundingClientRect().left+100,c.getBoundingClientRect().top+150,8)}};
  st.append(c);ci=i;
  document.querySelectorAll('#bar i').forEach((el,idx)=>el.classList.toggle('on',idx==i));
  $('prog').textContent=`Card ${i+1} of ${MSG.length}`;
  cap(NARR[i])
 };
 if(old){old.style.setProperty('--o',d>0?'-120vw':'120vw');old.style.setProperty('--ro',d>0?'-25deg':'25deg');old.className='card out';setTimeout(()=>old.remove(),350);setTimeout(mk,200)}else mk();
}
$('nx').onclick=()=>{if(ci<MSG.length-1){SFX.tap();card(ci+1,1)}else{SFX.chime();go(4)}};
$('pv').onclick=()=>{if(ci>0){SFX.tap();card(ci-1,-1)}else{SFX.tap();go(2)}};

/* ---------- scene 4: puzzles ---------- */
const PZS=[
 {q:"Unscramble the letters to form a medical word:",w:"DOCTOR",sc:["D","O","C","T","O","R"]},
 {q:"Fill in the blank: Prevention is better than ____.",w:"CURE",sc:["C","U","R","E"]},
 {q:"Find the matching pairs:",type:"memo",items:["🩺","💊","🧬","🩻"]}
];
let pi=0;
function puz(){pi=0;ldPuz()}
function ldPuz(){
 const p=$('pz'),pk=$('pk'),pp2=$('pp2');
 pk.innerHTML=PZS.map((_,i)=>`<span class="${i<=pi?'on':''}">⭐</span>`).join('');
 pp2.textContent=`Puzzle ${pi+1} of ${PZS.length}`;
 const Z=PZS[pi];
 if(Z.type=='memo'){
  p.innerHTML=`<p class="q">${Z.q}</p><div class="grid" id="mg"></div>`;
  const mg=$('mg'),arr=[...Z.items,...Z.items].sort(()=>Math.random()-.5);
  let first=null,matched=0;
  arr.forEach((em,i)=>{
   const b=document.createElement('button');b.className='mc';b.innerHTML=`<i>${em}</i>`;
   b.onclick=()=>{if(b.classList.contains('up')||b.classList.contains('ok'))return;SFX.flip();b.classList.add('up');
    if(!first){first={b,em};}else{
     if(first.em==em){first.b.classList.add('ok');b.classList.add('ok');SFX.pop();matched++;first=null;if(matched==Z.items.length)setTimeout(nextPuz,800)}
     else{const prev=first.b;setTimeout(()=>{prev.classList.remove('up');b.classList.remove('up')},500);first=null;}
    }
   };
   mg.append(b);
  });
 }else{
  const sh=[...Z.w].sort(()=>Math.random()-.5);
  p.innerHTML=`<p class="q">${Z.q}</p><div class="slots" id="sl">${Z.w.split('').map(()=>'<span></span>').join('')}</div><div class="slots" style="margin-top:10px" id="tl">${sh.map((l,i)=>`<button class="tile" style="--k:${i}">${l}</button>`).join('')}</div>`;
  const slots=p.querySelectorAll('#sl span'),tiles=p.querySelectorAll('.tile');
  let cur=[];
  tiles.forEach((t,ti)=>{
   t.onclick=()=>{
    SFX.tap();t.disabled=true;cur.push({l:t.textContent,i:ti});
    slots[cur.length-1].textContent=t.textContent;
    if(cur.length==Z.w.length){
     const word=cur.map(x=>x.l).join('');
     if(word==Z.w){
      SFX.chime();p.querySelector('.slots').classList.add('ok');setTimeout(nextPuz,900);
     }else{
      SFX.boom();p.querySelector('.slots').classList.add('shake');setTimeout(()=>{p.querySelector('.slots').classList.remove('shake');cur=[];slots.forEach(s=>s.textContent='');tiles.forEach(t=>t.disabled=false)},500);
     }
    }
   };
  });
 }
}
function nextPuz(){pi++;if(pi<PZS.length)ldPuz();else{SFX.chime();confetti(60);setTimeout(()=>go(5),1200)}}
$('sk').onclick=()=>{SFX.tap();confetti(50);go(5)};

/* ---------- scene 5: finale ---------- */
function finale(){
 $('hb').innerHTML=`Happy Birthday,<br><span>${esc(C.name)}</span><em>✨ Make a wish & blow the candles ✨</em>`;
 const ck=$('cake');
 ck.innerHTML=`<path d="M40 180Q40 160 60 160H200Q220 160 220 180V210H40Z" fill="#ffb3d4"/><path d="M50 140Q50 120 70 120H190Q210 120 210 140V160H50Z" fill="#ffd1e6"/><path d="M65 100Q65 85 80 85H180Q195 85 195 100V120H65Z" fill="#fff6e8"/>
 <path d="M60 160C80 150 90 170 110 160C130 150 140 170 160 160C180 150 190 170 200 160" stroke="#ff8fc0" stroke-width="4" fill="none"/>
 <path d="M75 120C90 112 100 128 115 120C130 112 140 128 155 120C170 112 180 128 185 120" stroke="#ffb3d4" stroke-width="4" fill="none"/>
 <g class="can" transform="translate(100,50)"><rect x="-4" y="0" width="8" height="35" rx="2" fill="#cdb8ff"/><ellipse cx="0" cy="0" rx="4" ry="2" fill="#b9a0f0"/><g class="fl"><path d="M0 0C-10 -15 0 -28 0 -35C0 -28 10 -15 0 0Z" fill="#ffe27a"/></g><circle class="gl" cx="0" cy="-20" r="10" fill="#ff9fc8" opacity=".4"/></g>
 <g class="can" transform="translate(130,50)"><rect x="-4" y="0" width="8" height="35" rx="2" fill="#cdb8ff"/><ellipse cx="0" cy="0" rx="4" ry="2" fill="#b9a0f0"/><g class="fl"><path d="M0 0C-10 -15 0 -28 0 -35C0 -28 10 -15 0 0Z" fill="#ffe27a"/></g><circle class="gl" cx="0" cy="-20" r="10" fill="#ff9fc8" opacity=".4"/></g>`;
 $('wish').textContent="Tap the cake to blow out the candles!";
 let blown=0;
 ck.onclick=()=>{if(blown)return;blown=1;SFX.boom();ck.classList.add('b5');confetti(80);hearts(W/2,H/2,20);
  $('wish').textContent="✨ Wish granted! ✨";
  setTimeout(()=>$('env').classList.add('show'),1000);
 };
}
$('env').onclick=()=>{
 SFX.open();$('lt').classList.add('on');
 $('pp').innerHTML=`<h2>Dear ${esc(C.name)},</h2>${C.letter.map(p=>`<p>${esc(p)}</p>`).join('')}<p style="margin-top:20px;text-align:right">Forever cheering for you, <br><strong>Your biggest fan 💗</strong></p>`;
};
$('lt').onclick=e=>{if(e.target==$('lt')){$('lt').classList.remove('on');SFX.tap()}};

/* ---------- background music helper functions ---------- */
window.bgmFade=()=>{};window.bgmReset=()=>{};window.bgmMute=()=>{};
</script></body></html>
