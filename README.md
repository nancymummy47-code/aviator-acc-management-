# aviator-acc-management-


<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#101820">
  <title>Aviator Account Management Uganda — Demo</title>
  <style>
    :root{--bg:#0b1118;--panel:#151f2b;--panel2:#1b2938;--text:#f4f6f8;--muted:#a8b4c2;--yellow:#f5c542;--red:#ef5350;--green:#36c98f;--line:#2b3a4a}
    *{box-sizing:border-box} body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
    button,input{font:inherit} button{cursor:pointer;border:0;border-radius:9px;padding:11px 15px;font-weight:700;background:var(--yellow);color:#151515}
    button:disabled{opacity:.5;cursor:not-allowed}.hidden{display:none!important}
    .topbar{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 5%;background:#101923;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}
    .brand{font-weight:800;letter-spacing:.3px}.brand span{color:var(--yellow)}.userbar{display:flex;align-items:center;gap:12px;color:var(--muted);font-size:13px}
    .wrap{width:min(1120px,92%);margin:26px auto}.notice{background:#342b12;border:1px solid #8c7123;color:#ffe7a0;padding:12px 15px;border-radius:10px;margin-bottom:18px;font-size:13px}
    .auth{max-width:480px;margin:55px auto;background:var(--panel);border:1px solid var(--line);padding:25px;border-radius:16px}
    h1,h2,h3,p{margin-top:0}h1{font-size:25px}h2{font-size:21px}h3{font-size:17px}.muted,small{color:var(--muted)}
    label{display:block;margin:12px 0 5px;color:var(--muted);font-size:13px}input{width:100%;padding:12px;border-radius:8px;border:1px solid var(--line);background:#0d151e;color:var(--text)}
    .fieldrow{display:grid;grid-template-columns:1fr 1fr;gap:12px}.auth-actions{display:flex;gap:10px;margin-top:17px}.auth-actions button{flex:1}
    .secondary{background:#2a3949;color:var(--text)}.danger{background:#49252a;color:#ffd7d7}
    .nav{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0}.nav button{background:#1b2938;color:var(--muted);border:1px solid var(--line)}.nav button.active{background:var(--yellow);color:#151515;border-color:var(--yellow)}
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.card{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:18px}.stat{font-size:25px;font-weight:800;color:var(--yellow);margin:5px 0}
    .plans-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(215px,1fr));gap:15px;margin:18px 0}.plan-card{background:var(--panel);border:1px solid #8a6b20;border-radius:13px;padding:19px;text-align:center}.plan-price{font-size:24px;font-weight:800;color:var(--yellow)}.plan-outcome{color:var(--muted);margin:8px 0 16px}
    .table-wrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:580px}th,td{text-align:left;padding:11px;border-bottom:1px solid var(--line)}th{color:var(--muted);font-size:12px;text-transform:uppercase}.pill{font-size:11px;padding:4px 8px;border-radius:20px;background:#493d1a;color:#ffe59a}
    .gamebox{text-align:center;background:linear-gradient(145deg,#172535,#101820);padding:28px;border-radius:15px;border:1px solid var(--line)}.multiplier{font-size:48px;font-weight:900;color:var(--yellow);margin:12px}.inline{display:flex;gap:10px;align-items:end;flex-wrap:wrap}.inline>div{flex:1;min-width:140px}
    .footer{margin:35px 0 15px;text-align:center;color:var(--muted);font-size:12px}
    @media(max-width:700px){.grid{grid-template-columns:1fr}.fieldrow{grid-template-columns:1fr}.topbar{padding:12px 4%}.wrap{margin:18px auto}.auth{margin:25px auto}.userbar{gap:6px}}
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">AVIATOR <span>ACCOUNT DEMO</span></div>
    <div class="userbar"><span id="userLabel">Guest session</span><button id="logoutBtn" class="secondary hidden" onclick="logout()">Log out</button></div>
  </header>

  <main class="wrap">
    <div class="notice"><strong>Demonstration only.</strong> This website does not connect to Aviator, MTN MoMo, or any payment provider. Balances, transactions, plans and game rounds are simulated. No money is accepted or transferred, and outcomes are not guaranteed.</div>

    <section id="authView" class="auth">
      <h1 id="authTitle">Create demo account</h1>
      <p class="muted">Create a local demonstration profile on this browser. Do not use a real or reused password.</p>
      <div id="registerFields">
        <label for="fullName">Full name</label><input id="fullName" autocomplete="name" placeholder="Your name">
        <label for="newUser">Username</label><input id="newUser" autocomplete="username" placeholder="Choose a username">
        <label for="newPhone">Uganda phone number (demo format)</label><input id="newPhone" inputmode="tel" placeholder="07XXXXXXXX or 2567XXXXXXXX">
      </div>
      <div id="loginFields" class="hidden">
        <label for="loginUser">Username</label><input id="loginUser" autocomplete="username" placeholder="Your demo username">
      </div>
      <label for="password">Demo password</label><input id="password" type="password" autocomplete="new-password" minlength="8" placeholder="At least 8 characters">
      <div class="auth-actions"><button id="authSubmit" onclick="submitAuth()">Register</button><button class="secondary" onclick="toggleAuth()">Switch to login</button></div>
      <p id="authHint" class="muted" style="margin:14px 0 0;font-size:12px">Demo account data is stored only in this browser's local storage.</p>
    </section>

    <section id="appView" class="hidden">
      <h1>Welcome, <span id="welcomeName">Guest</span></h1>
      <p class="muted">Aviator account management demonstration dashboard</p>
      <nav class="nav">
        <button data-tab="overview" class="active" onclick="showTab('overview',this)">Overview</button>
        <button data-tab="plans" onclick="showTab('plans',this)">Account plans</button>
        <button data-tab="game" onclick="showTab('game',this)">Game demo</button>
        <button data-tab="deposit" onclick="showTab('deposit',this)">Deposit demo</button>
        <button data-tab="withdraw" onclick="showTab('withdraw',this)">Withdrawal demo</button>
        <button data-tab="transactions" onclick="showTab('transactions',this)">Transactions</button>
        <button data-tab="profile" onclick="showTab('profile',this)">Profile</button>
      </nav>

      <section id="tab-overview">
        <div class="grid">
          <div class="card"><div class="muted">Demo balance</div><div class="stat" id="balanceTop">UGX 50,000</div><small>Virtual only</small></div>
          <div class="card"><div class="muted">Demo rounds played</div><div class="stat" id="betsCount">0</div><small>No real wagers</small></div>
          <div class="card"><div class="muted">Account</div><div class="stat" style="font-size:19px" id="overviewUser">Demo</div><small>Local browser profile</small></div>
        </div>
        <div class="card" style="margin-top:15px"><h3>Recent demo transactions</h3><div id="recentTable"></div></div>
      </section>

      <section id="tab-plans" class="hidden">
        <h2>Account management plans</h2><p class="muted">Choose a plan to view its demonstration details. The outcomes below are copied from the supplied handwritten plan and are not promised returns.</p>
        <div class="plans-grid">
          <article class="plan-card"><h3>Starter plan</h3><div class="plan-price">UGX 5,000</div><p class="muted">Listed per-day amount</p><div class="plan-outcome">Listed outcome: <strong>UGX 50,000</strong></div><button onclick="selectPlan(5000,50000,'Starter')">Select plan &amp; Proceed</button></article>
          <article class="plan-card"><h3>Basic plan</h3><div class="plan-price">UGX 10,000</div><p class="muted">Listed per-day amount</p><div class="plan-outcome">Listed outcome: <strong>UGX 70,000</strong></div><button onclick="selectPlan(10000,70000,'Basic')">Select plan &amp; Proceed</button></article>
          <article class="plan-card"><h3>Advanced plan</h3><div class="plan-price">UGX 20,000</div><p class="muted">Listed per-day amount</p><div class="plan-outcome">Listed outcome: <strong>UGX 140,000</strong></div><button onclick="selectPlan(20000,140000,'Advanced')">Select plan &amp; Proceed</button></article>
          <article class="plan-card"><h3>Premium plan</h3><div class="plan-price">UGX 50,000</div><p class="muted">Listed per-day amount</p><div class="plan-outcome">Listed outcome: <strong>UGX 150,000</strong></div><button onclick="selectPlan(50000,150000,'Premium')">Select plan &amp; Proceed</button></article>
        </div>
        <div id="selectedPlan" class="card" aria-live="polite">Select a plan to see its details. No payment will be requested.</div>
      </section>

      <section id="tab-game" class="hidden">
        <h2>Simulated Aviator round</h2><div class="gamebox"><div class="muted">Demo multiplier</div><div class="multiplier" id="multiplier">1.00x</div><p id="gameMessage">This is a random simulation, not connected to the Aviator game.</p>
          <div class="inline" style="max-width:520px;margin:18px auto"><div><label for="betAmount">Virtual demo amount (UGX)</label><input id="betAmount" type="number" min="100" step="100" value="500"></div><div><label for="autoCash">Demo cash-out multiplier</label><input id="autoCash" type="number" min="1.01" step=".01" value="2"></div><button onclick="placeDemoBet()">Place demo bet</button><button class="secondary" onclick="runDemoRound()">Run demo round</button></div><small>Virtual points only. No deposits, withdrawals or real-money betting.</small>
        </div>
      </section>

      <section id="tab-deposit" class="hidden"><h2>Deposit request demonstration</h2><p class="muted">Records a mock request only. It does not contact MTN MoMo or move money.</p>
        <div class="card"><div class="fieldrow"><div><label for="depName">Account name</label><input id="depName"></div><div><label for="depPhone">Uganda phone</label><input id="depPhone" placeholder="07XXXXXXXX"></div></div><label for="depAmount">Amount (UGX)</label><input id="depAmount" type="number" min="500" value="5000"><label for="depMessage">Note (optional)</label><input id="depMessage" placeholder="Demo note"><button style="margin-top:15px" onclick="demoPayment('deposit')">Record demo deposit</button></div>
      </section>

      <section id="tab-withdraw" class="hidden"><h2>Withdrawal request demonstration</h2><p class="muted">Records a mock request only. No withdrawal is sent.</p>
        <div class="card"><div class="fieldrow"><div><label for="wdName">Account name</label><input id="wdName"></div><div><label for="wdPhone">Uganda phone</label><input id="wdPhone" placeholder="07XXXXXXXX"></div></div><label for="wdAmount">Amount (UGX)</label><input id="wdAmount" type="number" min="1000" value="1000"><button style="margin-top:15px" onclick="demoPayment('withdraw')">Record demo withdrawal</button></div>
      </section>

      <section id="tab-transactions" class="hidden"><h2>Demo transaction history</h2><div class="card" id="allTable"></div></section>
      <section id="tab-profile" class="hidden"><h2>Demo profile</h2><div class="card"><label for="profileName">Full name</label><input id="profileName"><label for="profilePhone">Phone number</label><input id="profilePhone"><label for="profileUser">Username</label><input id="profileUser" disabled><button style="margin-top:15px" onclick="saveProfile()">Save profile</button><p id="profileMessage" class="muted" style="margin-top:10px"></p></div></section>
    </section>
    <div class="footer">Independent demonstration template. Not affiliated with Aviator, Spribe, MTN or any financial institution.</div>
  </main>

<script>
'use strict';
const $ = id => document.getElementById(id);
const money = n => 'UGX ' + Number(n || 0).toLocaleString('en-UG');
const phoneOK = value => /^(07\d{8}|2567\d{8})$/.test(String(value).replace(/[\s+]/g,''));
let loginMode = false, current = null, balance = 50000, tx = [], bets = 0, demoBet = 0, round = 1;

function toggleAuth(){
  loginMode = !loginMode;
  $('registerFields').classList.toggle('hidden', loginMode);
  $('loginFields').classList.toggle('hidden', !loginMode);
  $('authTitle').textContent = loginMode ? 'Demo account login' : 'Create demo account';
  $('authSubmit').textContent = loginMode ? 'Log in' : 'Register';
  $('password').value = '';
}
function submitAuth(){
  const username = (loginMode ? $('loginUser')?.value : $('newUser').value || '').trim();
  const password = $('password').value;
  if(loginMode){
    const saved = JSON.parse(localStorage.getItem('aviatorDemoUser') || 'null');
    if(!saved || saved.username !== username || saved.password !== password){
      alert('Demo login details not found. Register first in this browser.');
      return;
    }
    current = saved;
  }else{
    const name = $('fullName').value.trim();
    const phone = $('newPhone').value.trim();
    if(!name || !username || password.length < 8 || !phoneOK(phone)){
      alert('Enter your name, username, a valid Uganda-format demo phone number and a demo password of at least 8 characters.');
      return;
    }
    current = {name, username, phone, password};
    localStorage.setItem('aviatorDemoUser', JSON.stringify(current));
  }
  balance = Number(localStorage.getItem('aviatorDemoBalance') || '50000');
  tx = JSON.parse(localStorage.getItem('aviatorDemoTx') || '[]');
  bets = Number(localStorage.getItem('aviatorDemoBets') || '0');
  $('authView').classList.add('hidden'); $('appView').classList.remove('hidden'); $('logoutBtn').classList.remove('hidden');
  $('userLabel').textContent = current.username; $('welcomeName').textContent = current.name.split(' ')[0]; $('overviewUser').textContent = current.username;
  ['depName','wdName','profileName'].forEach(id => $(id).value = current.name);
  ['depPhone','wdPhone','profilePhone'].forEach(id => $(id).value = current.phone);
  $('profileUser').value = current.username;
  refresh();
}
function logout(){current=null;$('appView').classList.add('hidden');$('authView').classList.remove('hidden');$('logoutBtn').classList.add('hidden');$('userLabel').textContent='Guest session';}
function showTab(tab,btn){
  ['overview','plans','game','deposit','withdraw','transactions','profile'].forEach(t=>$('tab-'+t).classList.toggle('hidden',t!==tab));
  document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
  if(btn) btn.classList.add('active'); else document.querySelector('[data-tab="'+tab+'"]')?.classList.add('active');
}
function save(){localStorage.setItem('aviatorDemoBalance',String(balance));localStorage.setItem('aviatorDemoTx',JSON.stringify(tx));localStorage.setItem('aviatorDemoBets',String(bets));}
function table(rows){
  if(!rows.length) return '<p class="muted">No demo transactions yet.</p>';
  return '<div class="table-wrap"><table><thead><tr><th>Reference</th><th>Type</th><th>Amount</th><th>Method</th><th>Status</th></tr></thead><tbody>'+
    rows.map(x=>'<tr><td>'+escapeHTML(x.ref)+'</td><td>'+escapeHTML(x.type)+'</td><td>'+money(x.amount)+'</td><td>Demo only</td><td><span class="pill">'+escapeHTML(x.status)+'</span></td></tr>').join('')+
    '</tbody></table></div>';
}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function refresh(){$('balanceTop').textContent=money(balance);$('betsCount').textContent=bets;$('recentTable').innerHTML=table(tx.slice(0,5));$('allTable').innerHTML=table(tx);}
function selectPlan(amount,outcome,name){
  $('selectedPlan').innerHTML='<h3>'+escapeHTML(name)+' plan selected</h3><p>Listed plan amount: <strong>'+money(amount)+'</strong></p><p>Listed outcome: <strong>'+money(outcome)+'</strong></p><p class="muted">These are figures from the supplied note, not verified earnings or guaranteed returns. No payment has been requested or made.</p><button class="secondary" id="returnOverviewBtn">Return to overview</button>';
  $('returnOverviewBtn').addEventListener('click',()=>showTab('overview'));
}
function demoPayment(type){
  const phone=$(type==='deposit'?'depPhone':'wdPhone').value.trim();
  const amount=Number($(type==='deposit'?'depAmount':'wdAmount').value);
  const name=$(type==='deposit'?'depName':'wdName').value.trim();
  if(!name || !phoneOK(phone) || !Number.isFinite(amount) || amount < (type==='deposit'?500:1000)){
    alert('Enter a name, valid Uganda-format demo phone number and valid amount.');return;
  }
  const item={ref:'DEMO-'+Date.now().toString().slice(-8),type:type==='deposit'?'Deposit':'Withdrawal',amount,status:'DEMO — NOT PAID',name};
  tx.unshift(item);save();refresh();alert('Demo '+type+' request recorded. No MTN payment was initiated and no money moved.');showTab('transactions');
}
function placeDemoBet(){
  const n=Number($('betAmount').value);
  if(!Number.isFinite(n)||n<100||n>balance){alert('Enter a virtual demo amount of at least UGX 100, not exceeding your demo balance.');return;}
  if(demoBet){alert('A demo bet is already waiting for the simulated round.');return;}
  balance-=n;demoBet=n;bets++;$('gameMessage').textContent='Virtual demo amount placed: '+money(n);save();refresh();
}
function runDemoRound(){
  const crash=Math.random()*4+1.05;
  $('roundNo') && ($('roundNo').textContent=String(round).padStart(3,'0'));
  $('multiplier').textContent=crash.toFixed(2)+'x';round++;
  if(demoBet){
    const auto=Number($('autoCash').value);
    if(auto>1&&auto<=crash){const win=Math.floor(demoBet*auto);balance+=win;$('gameMessage').textContent='Simulated cash-out at '+auto.toFixed(2)+'x. Virtual balance returned: '+money(win);}
    else $('gameMessage').textContent='Simulated round ended at '+crash.toFixed(2)+'x. Virtual demo amount lost.';
    demoBet=0;
  }else $('gameMessage').textContent='Simulated round complete. No active demo bet.';
  save();refresh();
}
function saveProfile(){
  const name=$('profileName').value.trim(),phone=$('profilePhone').value.trim();
  if(!name||!phoneOK(phone)){alert('Enter a name and valid Uganda-format demo phone number.');return;}
  current.name=name;current.phone=phone;localStorage.setItem('aviatorDemoUser',JSON.stringify(current));
  $('welcomeName').textContent=name.split(' ')[0];$('depName').value=$('wdName').value=name;$('depPhone').value=$('wdPhone').value=phone;$('profileMessage').textContent='Demo profile updated.';
}
</script>
</body>
</html>