---
title: 'Sleigh your success: Navigate 12-day challenge'
deprecated: false
hidden: true
metadata:
  robots: index
---
<HTMLBlock>{`
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700;800;900&display=swap">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
body { background: #ffffff !important; }
.rc-guide, .rc-guide * { font-family: "Figtree", "Helvetica Neue", Helvetica, arial, sans-serif !important; box-sizing: border-box; }
.rc-guide [class^="fa-"], .rc-guide [class*=" fa-"] { font-family: "Font Awesome 6 Free" !important; }
.rc-guide h1, .rc-guide h2, .rc-guide h3, .rc-guide h4 { border-bottom: none !important; padding-bottom: 0 !important; margin-top: 0; }
.rc-guide {
  --yellow:#FFD706; --poppy:#FF5126; --green:#5DC32E; --blue:#008CFF;
  --offblack:#0D0D0B; --darkgray:#32312D; --gray:#807D75; --lightgray:#D1CFC4;
  --brightgray:#F2F1EA; --offwhite:#FCFBF7;
  color: var(--darkgray) !important; background:#fff;
}
.rc-guide a, .rc-guide a:link, .rc-guide a:visited { color:#008CFF !important; text-decoration:none !important; border-bottom:0 !important; }
.rc-guide a:hover { color:#0067BE !important; text-decoration:underline !important; }

.rc-wrap { max-width:1120px; margin:0 auto; padding:0 32px; }
.rc-topnav { max-width:1120px; margin:0 auto; padding:20px 32px 12px; }
.rc-guide a.rc-back { color:var(--gray) !important; font-weight:700; font-size:.9rem; }
.rc-guide a.rc-back:hover { color:var(--poppy) !important; text-decoration:none !important; }

/* ── ANIMATIONS ── */
@keyframes rc-fade-up { from { opacity:0; transform:translateY(16px); } to { opacity:1; transform:translateY(0); } }
@keyframes rc-twinkle { 0%,100% { opacity:.25; transform:scale(.9); } 50% { opacity:1; transform:scale(1.15); } }
.rc-rise { animation:rc-fade-up .7s ease both; }
.rc-rise-2 { animation:rc-fade-up .7s .12s ease both; }
.rc-rise-3 { animation:rc-fade-up .7s .24s ease both; }
.rc-rise-4 { animation:rc-fade-up .7s .36s ease both; }
@media (prefers-reduced-motion: reduce) {
  .rc-rise, .rc-rise-2, .rc-rise-3, .rc-rise-4, .rc-spark { animation:none !important; }
}

/* ── HERO ── */
.rc-hero {
  position:relative; background:#0D0D0B; color:#fff; text-align:center;
  padding:54px 40px 56px; border-radius:16px; border:1px solid rgba(255,215,6,.3);
  box-shadow:0 8px 30px rgba(0,0,0,.45); overflow:hidden;
}
.rc-lights-top, .rc-lights-bottom {
  position:absolute; left:0; right:0; height:38px; pointer-events:none; z-index:2;
  background-repeat:repeat-x; background-position:top center;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='240' height='38' viewBox='0 0 240 38'%3E%3Cpath d='M0,4 Q60,24 120,4 Q180,24 240,4' fill='none' stroke='%231b2e20' stroke-width='2' stroke-linecap='round'/%3E%3Cg%3E%3Ccircle cx='35' cy='22' r='9' fill='%23FFD706' fill-opacity='0.40'/%3E%3Crect x='33' y='12' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='35' cy='21' rx='4.5' ry='6.5' fill='%23FFD706'/%3E%3Ccircle cx='33.5' cy='19' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3Cg%3E%3Ccircle cx='60' cy='27' r='9' fill='%23FF5126' fill-opacity='0.40'/%3E%3Crect x='58' y='17' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='60' cy='26' rx='4.5' ry='6.5' fill='%23FF5126'/%3E%3Ccircle cx='58.5' cy='24' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3Cg%3E%3Ccircle cx='85' cy='22' r='9' fill='%235DC32E' fill-opacity='0.40'/%3E%3Crect x='83' y='12' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='85' cy='21' rx='4.5' ry='6.5' fill='%235DC32E'/%3E%3Ccircle cx='83.5' cy='19' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3Cg%3E%3Ccircle cx='155' cy='22' r='9' fill='%23008CFF' fill-opacity='0.40'/%3E%3Crect x='153' y='12' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='155' cy='21' rx='4.5' ry='6.5' fill='%23008CFF'/%3E%3Ccircle cx='153.5' cy='19' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3Cg%3E%3Ccircle cx='180' cy='27' r='9' fill='%23FFD706' fill-opacity='0.40'/%3E%3Crect x='178' y='17' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='180' cy='26' rx='4.5' ry='6.5' fill='%23FFD706'/%3E%3Ccircle cx='178.5' cy='24' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3Cg%3E%3Ccircle cx='205' cy='22' r='9' fill='%23FF5126' fill-opacity='0.40'/%3E%3Crect x='203' y='12' width='4' height='3.5' rx='1' fill='%23121d15'/%3E%3Cellipse cx='205' cy='21' rx='4.5' ry='6.5' fill='%23FF5126'/%3E%3Ccircle cx='203.5' cy='19' r='1.2' fill='%23ffffff' fill-opacity='0.9'/%3E%3C/g%3E%3C/svg%3E");
}
.rc-lights-top { top:0; }
.rc-lights-bottom { bottom:0; transform:rotate(180deg); }
.rc-logo { height:28px; display:block; margin:0 auto; position:relative; z-index:3; }
.rc-hero-pill {
  display:inline-flex; align-items:center; gap:8px; position:relative; z-index:3;
  background:rgba(93,197,46,.16); border:1.5px solid #5DC32E; color:#5DC32E;
  font-size:.8rem; font-weight:800; letter-spacing:1px; text-transform:uppercase;
  padding:6px 18px; border-radius:20px; margin:26px auto 16px;
}
.rc-hero h1 { font-size:2.6rem; font-weight:800; line-height:1.12; color:#FCFBF7 !important; margin:0 0 14px; position:relative; z-index:3; }
.rc-hero p { font-size:1.02rem; color:#D1CFC4 !important; max-width:720px; margin:0 auto; line-height:1.6; position:relative; z-index:3; }
.rc-hero-meta { margin-top:20px; font-size:.9rem; font-weight:700; color:#FFD706 !important; position:relative; z-index:3; }
.rc-spark { position:absolute; color:#FFD706; font-size:14px; z-index:1; animation:rc-twinkle 2.8s ease-in-out infinite; }
.rc-spark.s1 { top:22%; left:9%; }
.rc-spark.s2 { top:30%; right:11%; color:#5DC32E; animation-delay:.9s; }
.rc-spark.s3 { bottom:26%; left:16%; color:#FF5126; font-size:11px; animation-delay:1.6s; }
.rc-spark.s4 { bottom:20%; right:14%; animation-delay:.4s; }

/* ── STATS ── */
.rc-stats { display:grid; grid-template-columns:1fr 1fr; gap:16px; margin:32px 0 0; }
.rc-stat {
  background:var(--offwhite); border:1px solid var(--lightgray); border-radius:14px;
  padding:22px 26px; display:flex; align-items:center; gap:18px;
}
.rc-stat-num { font-size:2.6rem; font-weight:900; line-height:1; color:var(--offblack); min-width:90px; }
.rc-stat-num.rc-poppy { color:#FF5126; }
.rc-stat-label { font-size:.8rem; font-weight:800; text-transform:uppercase; letter-spacing:.8px; color:var(--gray) !important; }
.rc-stat-sub { font-size:.85rem; color:var(--gray) !important; margin-top:3px; }

/* ── HOW IT WORKS ── */
.rc-how { display:flex; margin:40px 0 8px; border-top:1px solid var(--lightgray); border-bottom:1px solid var(--lightgray); }
.rc-how div { flex:1; padding:22px 24px; }
.rc-how div + div { border-left:1px solid var(--lightgray); }
.rc-how strong { display:block; font-size:.95rem; color:var(--offblack) !important; margin-bottom:4px; }
.rc-how span { font-size:.87rem; color:var(--gray) !important; line-height:1.5; }
.rc-how b { color:var(--poppy); font-size:1.3rem; font-weight:900; display:block; margin-bottom:6px; }

/* ── GOOD TO KNOW ── */
.rc-notice {
  margin:20px 0 0; background:var(--offwhite); border:1px solid var(--lightgray);
  border-left:5px solid var(--yellow); border-radius:12px; padding:20px 24px;
}
.rc-notice-title { font-size:.95rem; font-weight:800; color:var(--offblack) !important; margin:0 0 10px; display:flex; align-items:center; gap:10px; }
.rc-notice-title i { color:var(--poppy); }
.rc-notice ul { margin:0; padding-left:20px; }
.rc-notice li { font-size:.9rem; color:var(--darkgray) !important; line-height:1.6; margin-bottom:6px; }
.rc-notice li:last-child { margin-bottom:0; }
.rc-notice li strong { color:var(--offblack) !important; }

/* ── SECTION HEADINGS ── */
.rc-section-head { display:flex; align-items:center; gap:14px; margin:48px 0 18px; }
.rc-section-head h2 { font-size:1.4rem; font-weight:800; color:var(--offblack) !important; margin:0; white-space:nowrap; }
.rc-section-head::after { content:""; flex:1; height:1px; background:var(--lightgray); }
.rc-section-head i { color:var(--poppy); font-size:1.1rem; }

/* ── PRIZES ── */
.rc-gift {
  border-radius:14px; background:#0D0D0B; color:#fff; padding:22px 26px;
  border:1px solid rgba(255,215,6,.35); display:grid; grid-template-columns:1.4fr 1fr; gap:16px; align-items:stretch;
}
.rc-gift-main {
  background:linear-gradient(160deg,#FFD706 0%,#FFB300 100%); color:#0D0D0B; border-radius:12px; padding:18px 20px;
  display:flex; flex-direction:column; justify-content:center; gap:4px;
}
.rc-gift-rank { font-size:.72rem; font-weight:900; letter-spacing:1.1px; text-transform:uppercase; }
.rc-gift-main h3 { font-size:1.25rem; font-weight:900; color:#0D0D0B !important; margin:0; line-height:1.2; }
.rc-gift-main p { font-size:.85rem; line-height:1.45; margin:0; color:#32312D !important; }
.rc-gift-side { display:flex; flex-direction:column; justify-content:center; gap:10px; }
.rc-gift-small { background:rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.14); border-radius:10px; padding:12px 16px; }
.rc-gift-small .rc-gift-rank { color:#5DC32E !important; }
.rc-gift-small h4 { font-size:.98rem; font-weight:800; color:#FCFBF7 !important; margin:2px 0 0; }
.rc-gift-note { grid-column:1 / -1; font-size:.8rem; color:#D1CFC4 !important; margin-top:2px; }
.rc-gift-note strong { color:#FFD706 !important; }

/* ── TASK CARDS ── */
.rc-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:18px; margin:24px 0 32px; }

a.rc-task, .rc-task {
  display:flex; flex-direction:column; gap:8px; background:var(--offwhite);
  border:1px solid var(--lightgray); border-radius:14px; padding:22px; color:var(--darkgray) !important;
  transition:all .2s ease;
}
.rc-task-top { display:flex; align-items:center; justify-content:space-between; gap:8px; }
.rc-pill {
  display:inline-flex; align-items:center; gap:6px; color:#fff; padding:4px 11px; border-radius:16px;
  font-size:.72rem; font-weight:800; letter-spacing:.5px; text-transform:uppercase;
}
.rc-c-red { background:#FF5126; }
.rc-c-green { background:#5DC32E; }
.rc-c-blue { background:#008CFF; }
.rc-c-gold { background:#FFD706; color:#0D0D0B !important; }
.rc-pts { font-size:.76rem; font-weight:800; color:#FF5126 !important; white-space:nowrap; }
.rc-date { font-size:.72rem; font-weight:700; color:var(--gray) !important; text-transform:uppercase; letter-spacing:.6px; }
.rc-task h4 { font-size:1.1rem; font-weight:800; color:var(--offblack) !important; margin:4px 0 0; line-height:1.3; }
.rc-bonus {
  display:inline-flex; align-items:center; gap:6px; width:fit-content; margin-top:4px;
  background:#FFF3B0; color:#0D0D0B !important; font-size:.76rem; font-weight:800;
  padding:4px 10px; border-radius:8px;
}
.rc-bonus i { color:#FF5126; }
.rc-foot { font-size:.84rem; font-weight:700; margin-top:auto; padding-top:10px; }
.rc-when-active { display:none; color:#008CFF !important; }
.rc-when-locked { display:inline-flex; align-items:center; gap:6px; color:#807D75 !important; }

/* Active: full color, clickable */
a.rc-task.rc-active:hover { border-color:var(--poppy); box-shadow:0 6px 22px rgba(255,81,38,.18); transform:translateY(-2px); text-decoration:none !important; }
.rc-active .rc-when-locked { display:none; }
.rc-active .rc-when-active { display:inline; }

/* Locked: grayed, dashed, not clickable */
.rc-locked { background:#F7F8F9 !important; border:1px dashed #C8CCD0 !important; pointer-events:none; cursor:default; }
.rc-locked h4 { color:#807D75 !important; }
.rc-locked .rc-pill { background:#E5E4DE !important; color:#807D75 !important; }
.rc-locked .rc-pts { color:#A09E96 !important; }
.rc-locked .rc-bonus { background:#E5E4DE !important; color:#807D75 !important; }
.rc-locked .rc-bonus i { color:#A09E96 !important; }

/* Restore card bottom borders (overrides the global link reset) */
.rc-guide a.rc-task { border-bottom:1px solid var(--lightgray) !important; }
a.rc-task.rc-locked { border-bottom:1px dashed #C8CCD0 !important; }
a.rc-task.rc-active:hover { border-bottom-color:var(--poppy) !important; }

/* ── RESPONSIVE ── */
@media (max-width: 900px) {
  .rc-how { flex-direction:column; }
  .rc-how div + div { border-left:0; border-top:1px solid var(--lightgray); }
  .rc-gift { grid-template-columns:1fr; }
  .rc-grid { grid-template-columns:1fr 1fr; }
  .rc-stats { grid-template-columns:1fr; }
}
@media (max-width: 768px) {
  .rc-wrap, .rc-topnav { padding-left:20px; padding-right:20px; }
  .rc-hero { padding:44px 20px 46px; }
  .rc-hero h1 { font-size:1.9rem; }
  .rc-grid { grid-template-columns:1fr; }
}
</style>

<div class="rc-guide">

  <div class="rc-topnav">
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-home" class="rc-back">← Back to Navigate home</a>
  </div>

  <div class="rc-wrap">

    <!-- HERO -->
    <div class="rc-hero rc-rise">
      <div class="rc-lights-top"></div>
      <span class="rc-spark s1"><i class="fa-solid fa-snowflake"></i></span>
      <span class="rc-spark s2"><i class="fa-solid fa-star"></i></span>
      <span class="rc-spark s3"><i class="fa-solid fa-snowflake"></i></span>
      <span class="rc-spark s4"><i class="fa-solid fa-star"></i></span>
      <img class="rc-logo" src="https://files.readme.io/3a81c518f47c7b9564898238f77cc4fcab026e99e7a7f09817e9815d89e0b297-Logo_for_Black_BG_V1.svg" alt="Recurly">
      <div><span class="rc-hero-pill"><i class="fa-solid fa-tree"></i> Sleigh your success</span></div>
      <h1>Navigate 12-day challenge</h1>
      <p>Twelve weekdays, twelve short tasks. Each task opens at 8:00 AM CT on its date. Earn points and compete for the top prize.</p>
      <div class="rc-hero-meta">Thursday, December 3 to Friday, December 18, 2026 · Closes 11:59 PM CT</div>
      <div class="rc-lights-bottom"></div>
    </div>

    <!-- STATS -->
    <div class="rc-stats rc-rise-2">
      <div class="rc-stat">
        <div class="rc-stat-num">365</div>
        <div>
          <div class="rc-stat-label">Total possible points</div>
          <div class="rc-stat-sub">Base tasks plus bonus points</div>
        </div>
      </div>
      <div class="rc-stat">
        <!-- UPDATE DAILY: change the 0 below before each new email goes out -->
        <div class="rc-stat-num rc-poppy"><span id="rc-high-score">295</span></div>
        <div>
          <div class="rc-stat-label">Highest points total</div>
          <div class="rc-stat-sub">Updated daily</div>
        </div>
      </div>
    </div>

    <!-- HOW IT WORKS -->
    <div class="rc-how rc-rise-3">
      <div><b>01</b><strong>Open today's task</strong><span>A new task opens at 8:00 AM CT on each weekday.</span></div>
      <div><b>02</b><strong>Complete the activity</strong><span>Read each task and complete the steps to earn points.</span></div>
      <div><b>03</b><strong>Earn your points</strong><span>Points go toward your total. Some tasks include bonus points.</span></div>
    </div>

    <!-- GOOD TO KNOW -->
    <div class="rc-notice rc-rise-3">
      <div class="rc-notice-title"><i class="fa-solid fa-circle-info"></i> Good to know</div>
      <ul>
        <li><strong>Work at your own pace.</strong> Complete tasks any time while the challenge is open, through 11:59 PM CT on December 18. But stay sharp! Some tasks are time-sensitive.</li>
        <li><strong>Check your inbox.</strong> Your daily email includes a link to the new task and your personal point total.</li>
        <li><strong>See where you stand.</strong> The highest points earned by a single participant will be updated here every day.</li>
        <li><strong>Winners will be announced on December 23.</strong></li>
      </ul>
    </div>

    <!-- PRIZES -->
    <div class="rc-section-head rc-rise-3"><i class="fa-solid fa-trophy"></i><h2>The prizes</h2></div>
    <div class="rc-gift rc-rise-3">
      <div class="rc-gift-main">
        <div class="rc-gift-rank">1st place · Grand prize</div>
        <h3>Recurly Engage package</h3>
        <p>A 6-month Recurly Engage trial with 10 hours of professional services. An alternative prize will be offered if Engage isn't on your holiday wish list. Not sure about Engage? <a href="https://recurly.com/product/engage/" target="_blank" rel="noopener noreferrer">Learn more about it</a>.</p>
      </div>
      <div class="rc-gift-side">
        <div class="rc-gift-small">
          <div class="rc-gift-rank">2nd place</div>
          <h4>$100 Navigate gift basket</h4>
        </div>
        <div class="rc-gift-small">
          <div class="rc-gift-rank">3rd place</div>
          <h4>$100 Navigate gift basket</h4>
        </div>
      </div>
      <div class="rc-gift-note"><strong>How you earn it:</strong> Every task lists its points on its page. Complete the tasks, submit the form, rack up the points.</div>
    </div>

    <!-- CALENDAR -->
    <div class="rc-section-head rc-rise-4"><i class="fa-solid fa-calendar-days"></i><h2>The 12 days</h2></div>
    <div class="rc-grid rc-rise-4">

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-1" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-red"><i class="fa-solid fa-tree"></i> Day 1</span><span class="rc-pts">15 pts</span></div>
        <div class="rc-date">Thursday, Dec 3</div>
        <h4>Defending your workshop</h4>
        <span class="rc-bonus"><i class="fa-solid fa-star"></i> +50 bonus points available</span>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 3 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-2" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-green"><i class="fa-solid fa-gift"></i> Day 2</span><span class="rc-pts">25 pts</span></div>
        <div class="rc-date">Friday, Dec 4</div>
        <h4>The gift of feedback</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 4 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-3" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-gold"><i class="fa-solid fa-snowflake"></i> Day 3</span><span class="rc-pts">10 pts each</span></div>
        <div class="rc-date">Monday, Dec 7</div>
        <h4>Defrost failed payments</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 7 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-4" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-blue"><i class="fa-solid fa-wand-magic-sparkles"></i> Day 4</span><span class="rc-pts">20 pts</span></div>
        <div class="rc-date">Tuesday, Dec 8</div>
        <h4>Check your industry twice</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 8 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-5" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-red"><i class="fa-solid fa-mug-hot"></i> Day 5</span><span class="rc-pts">30 pts</span></div>
        <div class="rc-date">Wednesday, Dec 9</div>
        <h4>Warm up your emails</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 9 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-6" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-green"><i class="fa-solid fa-snowflake"></i> Day 6</span><span class="rc-pts">15 pts</span></div>
        <div class="rc-date">Thursday, Dec 10</div>
        <h4>The "snowed in" subscriber</h4>

        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 10 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-7" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-blue"><i class="fa-solid fa-heart"></i> Day 7</span><span class="rc-pts">20 pts</span></div>
        <div class="rc-date">Friday, Dec 11</div>
        <h4>Spread the joy</h4>
      <span class="rc-bonus"><i class="fa-solid fa-star"></i> +50 bonus points available</span>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 11 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-8" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-red"><i class="fa-solid fa-bolt"></i> Day 8</span><span class="rc-pts">15 pts</span></div>
        <div class="rc-date">Monday, Dec 14</div>
        <h4>Behind-the-scenes magic</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 14 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-9" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-green"><i class="fa-solid fa-tags"></i> Day 9</span><span class="rc-pts">25 pts</span></div>
        <div class="rc-date">Tuesday, Dec 15</div>
        <h4>A season of savings</h4>
        <span class="rc-bonus"><i class="fa-solid fa-star"></i> +5 bonus points available</span>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 15 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-10" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-blue"><i class="fa-solid fa-snowflake"></i> Day 10</span><span class="rc-pts">25 pts</span></div>
        <div class="rc-date">Wednesday, Dec 16</div>
        <h4>The data snow globe</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 16 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-11" class="rc-task rc-active">
        <div class="rc-task-top"><span class="rc-pill rc-c-red"><i class="fa-solid fa-globe"></i> Day 11</span><span class="rc-pts">25 pts</span></div>
        <div class="rc-date">Thursday, Dec 17</div>
        <h4>Global winter festivities</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 17 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-12-days-challenge-day-12" class="rc-task rc-locked">
        <div class="rc-task-top"><span class="rc-pill rc-c-green"><i class="fa-solid fa-star"></i> Day 12</span><span class="rc-pts">25 pts</span></div>
        <div class="rc-date">Friday, Dec 18</div>
        <h4>The star on top</h4>
        <div class="rc-foot"><span class="rc-when-locked"><i class="fa-solid fa-lock"></i> Unlocks Dec 18 at 8:00 AM CT</span><span class="rc-when-active">Start task →</span></div>
      </a>

    </div>

  </div>
</div>
`}</HTMLBlock>
