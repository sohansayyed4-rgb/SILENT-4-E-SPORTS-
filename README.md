doctype html>
!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SILENT 4 E-SPORTS | Free Fire</title>
<style>
:root{--bg:#080b12;--panel:#111827;--panel2:#151f30;--text:#f4f7fb;--muted:#9aa8ba;--lime:#c7ff3d;--orange:#ff8a3d;--line:#263247}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 75% -10%,#26344b 0,transparent 42%),var(--bg);color:var(--text);font:15px/1.5 Inter,system-ui,Arial,sans-serif}
a{color:inherit;text-decoration:none}.wrap{width:min(1120px,92%);margin:auto}
header{border-bottom:1px solid #ffffff12;background:#080b12d9;position:sticky;top:0;z-index:5;backdrop-filter:blur(14px)}
.nav{height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{font-weight:950;letter-spacing:.5px;font-size:20px}.brand b{color:var(--lime)}.links{display:flex;gap:24px;color:var(--muted);font-size:14px}.links a:hover{color:var(--lime)}
.btn{border:0;border-radius:10px;padding:12px 17px;font-weight:850;cursor:pointer;background:var(--lime);color:#10150a}.btn.outline{background:transparent;color:var(--text);border:1px solid var(--line)}.btn:hover{filter:brightness(1.08)}
.hero{padding:76px 0 52px;display:grid;grid-template-columns:1.2fr .8fr;gap:38px;align-items:center}.eyebrow{color:var(--lime);font-size:12px;letter-spacing:2px;font-weight:900}.hero h1{font-size:clamp(42px,6vw,70px);line-height:.98;letter-spacing:-2px;margin:14px 0}.hero h1 span{color:var(--lime)}.hero p{color:var(--muted);max-width:560px;font-size:17px}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}.hero-card{background:linear-gradient(145deg,#1a2940,#101622);border:1px solid #33435b;border-radius:22px;padding:25px;box-shadow:0 22px 80px #0007}.hero-card .big{font-size:58px;font-weight:950;color:var(--lime);line-height:1}.hero-card h3{margin:10px 0 4px}.hero-card p{font-size:13px;margin:0}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:20px}.stat{background:#0b111d;border:1px solid var(--line);padding:13px;border-radius:12px}.stat strong{display:block;font-size:19px}.stat small{color:var(--muted)}
section{padding:32px 0 52px}.section-head{display:flex;justify-content:space-between;align-items:end;gap:15px;margin-bottom:20px}.section-head h2{font-size:28px;margin:0}.section-head p{color:var(--muted);margin:3px 0 0}.filters{display:flex;gap:8px;flex-wrap:wrap}.chip{padding:9px 14px;border:1px solid var(--line);border-radius:999px;background:#0e1521;color:var(--muted);cursor:pointer}.chip.active{background:var(--lime);color:#10150a;border-color:var(--lime);font-weight:900}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.scrim{background:linear-gradient(155deg,#172337,#101622);border:1px solid var(--line);border-radius:17px;padding:19px;position:relative;overflow:hidden}.scrim:after{content:"";position:absolute;width:100px;height:100px;border:1px solid #c7ff3d20;border-radius:50%;right:-35px;top:-35px}.tag{display:inline-block;padding:5px 9px;border-radius:6px;font-size:11px;font-weight:900;letter-spacing:.7px}.free{background:#c7ff3d1c;color:var(--lime)}.paid{background:#ff8a3d20;color:#ffad7a}.scrim h3{margin:13px 0 4px;font-size:20px}.scrim .sub{color:var(--muted);font-size:13px}.details{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:18px 0}.details div{background:#0b111d;padding:10px;border-radius:9px}.details small{display:block;color:var(--muted);font-size:11px}.details strong{font-size:14px}.scrim .btn{width:100%}
.how{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.step{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:19px}.num{color:var(--lime);font-weight:950;font-size:13px}.step h3{margin:8px 0}.step p{color:var(--muted);font-size:13px;margin:0}
.tablebox{border:1px solid var(--line);border-radius:15px;overflow:hidden;background:var(--panel)}table{width:100%;border-collapse:collapse;text-align:left}th,td{padding:14px 17px;border-bottom:1px solid var(--line)}th{font-size:11px;color:var(--muted);letter-spacing:1px}td:first-child{font-weight:800}tr:last-child td{border:0}.rank{color:var(--lime);font-weight:950}
footer{border-top:1px solid var(--line);padding:25px 0;color:var(--muted);font-size:13px}.foot{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
.modal{display:none;position:fixed;inset:0;background:#000b;z-index:10;align-items:center;justify-content:center;padding:18px}.modal.show{display:flex}.dialog{width:min(480px,100%);background:#111a29;border:1px solid #34445d;border-radius:18px;padding:23px;max-height:90vh;overflow:auto}.dialog h2{margin:0 0 4px}.dialog p{color:var(--muted);font-size:13px;margin:0 0 16px}.field{margin:12px 0}.field label{display:block;font-size:12px;color:var(--muted);margin-bottom:5px}.field input,.field select{width:100%;padding:12px;border:1px solid var(--line);border-radius:9px;background:#080f1b;color:white;font:inherit}.close{float:right;background:none;color:white;border:0;font-size:24px;cursor:pointer}.notice{margin-top:12px;padding:11px;border-radius:9px;background:#c7ff3d12;color:#d8ff8a;font-size:12px}
@media(max-width:760px){.links{display:none}.hero{grid-template-columns:1fr;padding-top:48px}.grid{grid-template-columns:1fr}.how{grid-template-columns:1fr}.section-head{align-items:start;flex-direction:column}.hero-card{max-width:500px}.stats{grid-template-columns:repeat(3,1fr)}}
</style>
</head>
<body>
<header><div class="wrap nav"><a class="brand" href="#">SILENT 4 E-SPORTS</a><nav class="links"><a href="#scrims">Scrims</a><a href="#how">How to join</a><a href="#leaderboard">Leaderboard</a></nav><a class="btn" href="#scrims">Join a scrim</a></div></header>
<main>
<div class="wrap hero"><div><div class="eyebrow">FREE FIRE • COMPETITIVE COMMUNITY</div><h1>PLAY HARD.<br><span>CLIMB UP.</span></h1><p>Find your squad, enter Free Fire scrims, and prove your team belongs at the top. Free and paid rooms in one place.</p><div class="actions"><a class="btn" href="#scrims">Explore scrims ↗</a><a class="btn outline" href="#how">How it works</a></div></div><div class="hero-card"><div class="eyebrow">YOUR NEXT MATCH STARTS HERE</div><div class="big">4v4</div><h3>Squad up. Lock in.</h3><p>Register your team for upcoming custom rooms.</p><div class="stats"><div class="stat"><strong>24/7</strong><small>Community</small></div><div class="stat"><strong>FREE</strong><small>Entry option</small></div><div class="stat"><strong>₹</strong><small>Paid rooms</small></div></div></div></div>
<section id="scrims"><div class="wrap"><div class="section-head"><div><h2>Upcoming scrims</h2><p>Choose a room and register your squad.</p></div><div class="filters"><button class="chip active" data-filter="all">All</button><button class="chip" data-filter="free">Free</button><button class="chip" data-filter="paid">Paid</button></div></div><div class="grid" id="scrimGrid">
<article class="scrim" data-type="free"><span class="tag free">FREE ENTRY</span><h3>Daily Practice Room</h3><div class="sub">Battle Royale • Bermuda</div><div class="details"><div><small>STARTS</small><strong>7:00 PM</strong></div><div><small>SLOTS</small><strong>12 / 48 teams</strong></div><div><small>ENTRY</small><strong>₹0</strong></div><div><small>FORMAT</small><strong>Squad</strong></div></div><button class="btn register" data-name="Daily Practice Room" data-fee="Free">Register team</button></article>
<article class="scrim" data-type="paid"><span class="tag paid">PAID ENTRY</span><h3>Weekend Showdown</h3><div class="sub">Battle Royale • Purgatory</div><div class="details"><div><small>STARTS</small><strong>8:30 PM</strong></div><div><small>SLOTS</small><strong>8 / 48 teams</strong></div><div><small>ENTRY</small><strong>₹50 / team</strong></div><div><small>PRIZE POOL</small><strong>₹1,500*</strong></div></div><button class="btn register" data-name="Weekend Showdown" data-fee="Paid">Register team</button></article>
<article class="scrim" data-type="free"><span class="tag free">FREE ENTRY</span><h3>Rookie Rush</h3><div class="sub">Battle Royale • Alpine</div><div class="details"><div><small>STARTS</small><strong>9:30 PM</strong></div><div><small>SLOTS</small><strong>21 / 48 teams</strong></div><div><small>ENTRY</small><strong>₹0</strong></div><div><small>FORMAT</small><strong>Squad</strong></div></div><button class="btn register" data-name="Rookie Rush" data-fee="Free">Register team</button></article>
</div><p style="color:var(--muted);font-size:11px;margin-top:14px">*Sample scrim details for the demo. Confirm actual schedules, fees and prizes before publishing.</p></div></section>
<section id="how"><div class="wrap"><div class="section-head"><div><h2>How to join</h2><p>Three quick steps to get into the room.</p></div></div><div class="how"><div class="step"><div class="num">01 / PICK</div><h3>Choose your scrim</h3><p>Select a free practice room or a paid competitive scrim.</p></div><div class="step"><div class="num">02 / REGISTER</div><h3>Add your squad</h3><p>Enter your team name, captain details and player in-game IDs.</p></div><div class="step"><div class="num">03 / COMPETE</div><h3>Join the room</h3><p>Check the organiser's official updates for room ID and password.</p></div></div></div></section>
<section id="leaderboard"><div class="wrap"><div class="section-head"><div><h2>Top teams</h2><p>Demo leaderboard — replace with verified match results.</p></div></div><div class="tablebox"><table><thead><tr><th>RANK</th><th>TEAM</th><th>WINS</th><th>POINTS</th></tr></thead><tbody><tr><td class="rank">#01</td><td>Team Alpha</td><td>8</td><td>124</td></tr><tr><td class="rank">#02</td><td>Night Raiders</td><td>6</td><td>109</td></tr><tr><td class="rank">#03</td><td>Clutch Crew</td><td>5</td><td>96</td></tr></tbody></table></div></div></section>
</main>
<footer><div class="wrap foot"><span>© 2026 SILENT 4 E-SPORTS • Community tournament platform</span><span>Not affiliated with Garena Free Fire.</span></div></footer>
<div class="modal" id="modal"><div class="dialog"><button class="close" id="close" aria-label="Close">×</button><h2>Register your squad</h2><p id="scrimName">Scrim registration</p><form id="regForm"><div class="field"><label>Team name</label><input required name="team" placeholder="Your team name"></div><div class="field"><label>Captain name</label><input required name="captain" placeholder="Captain's name"></div><div class="field"><label>Captain WhatsApp number</label><input required name="phone" type="tel" pattern="[0-9+() -]{8,16}" placeholder="Contact number"></div><div class="field"><label>Player game IDs (all 4)</label><input required name="ids" placeholder="Player 1, Player 2, Player 3, Player 4"></div><div class="notice" id="paymentNote">UPI QR payment: the organiser\u2019s verified QR code will appear here after you provide it. Do not pay to an unknown QR.</div><button class="btn" style="width:100%" type="submit">Submit registration</button><div class="notice">Demo only: this form does not send or store registrations online and does not collect payments. Live UPI verification and registration storage still need to be connected.</div></form></div></div>

const modal = document.getElementById('modal');
const nameEl = document.getElementById('scrimName');

const whatsappNumber = '918976362537';

document.querySelectorAll('.register').forEach(button => {
  button.addEventListener('click', () => {
    nameEl.textContent =
      button.dataset.name + ' • ' + button.dataset.fee + ' entry';

    document.getElementById('paymentNote').style.display = 'none';
    modal.classList.add('show');
  });
});

document.getElementById('close').onclick = () => {
  modal.classList.remove('show');
};

modal.addEventListener('click', event => {
  if (event.target === modal) {
    modal.classList.remove('show');
  }
});

document.getElementById('regForm').addEventListener('submit', event => {
  event.preventDefault();

  const form = new FormData(event.target);

  const message = `
SILENT 4 E-SPORTS REGISTRATION

Scrim: ${nameEl.textContent}
Team: ${form.get('team')}
Captain: ${form.get('captain')}
Contact: ${form.get('phone')}
Player IDs: ${form.get('ids')}

Please confirm my free tournament registration.
`;

  const url = 'https://wa.me/' + whatsappNumber +
    '?text=' + encodeURIComponent(message);

  window.open(url, '_blank');

  modal.classList.remove('show');
  event.target.reset();
});

document.querySelectorAll('.chip').forEach(chip => {
  chip.addEventListener('click', () => {
    document.querySelectorAll('.chip').forEach(item =>
      item.classList.remove('active')
    );

    chip.classList.add('active');

    document.querySelectorAll('.scrim').forEach(scrim => {
      scrim.style.display =
        chip.dataset.filter === 'all' ||
        scrim.dataset.type === chip.dataset.filter
          ? 'block'
          : 'none';
    });
  });
});
