# Nightly.Reads
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Nightly Reads — Kindle Style</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600&family=IM+Fell+English&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root{ --bg:#0d0a07; --card:#1a140d; --gold:#c9a86a; --gold2:#e8d5a8; --cream:#efe6d0; --muted:#9a8a70; --line:#3a2f1e; }
  *{box-sizing:border-box} body{margin:0;background:var(--bg);color:var(--cream);font-family:'Inter',sans-serif;padding-bottom:85px}
  header{position:sticky;top:0;background:#0d0a07f2;border-bottom:1px solid var(--line);padding:12px 16px;display:flex;justify-content:space-between;align-items:center;z-index:20;gap:8px;flex-wrap:wrap}
  .logo{font-family:'IM Fell English',serif;font-size:22px;color:var(--gold2);line-height:1} .logo span{font-size:10px;display:block;color:var(--muted);letter-spacing:3px}
  .wrap{max-width:1000px;margin:auto;padding:16px} .wrap-sm{max-width:640px;margin:auto;padding:16px}
  input,select,textarea{background:#221a10;color:var(--cream);border:1px solid var(--line);padding:12px;border-radius:10px;width:100%;font-family:inherit;font-size:15px}
  select.currency{width:auto;padding:8px 10px;border-radius:999px;font-weight:700;background:#221a10;color:var(--gold2)}
  .btn{background:var(--gold);color:#1a1206;border:0;padding:13px;border-radius:999px;font-weight:700;cursor:pointer;width:100%;font-size:16px}
  .btn-outline{background:transparent;color:var(--gold);border:1px solid var(--gold);padding:11px;border-radius:999px;cursor:pointer;width:100%}
  .danger{background:#5a1a1a;color:white;padding:8px 14px;border-radius:999px;border:0;cursor:pointer}
  .success{background:#1e3a1e;color:#a8e6a8;padding:8px 14px;border-radius:999px;border:0;cursor:pointer}
  .view{display:none} .view.active{display:block}
  .hero{padding:28px 16px;text-align:center;background:linear-gradient(180deg,rgba(0,0,0,.65),transparent),url('https://images.unsplash.com/photo-1507842217343-583bb7270b66?w=1200') center/cover;border-radius:16px;margin-top:12px}
  .hero h1{font-family:'Cormorant Garamond',serif;font-size:38px;margin:0;color:var(--gold2)} .hero p{color:#d8ccb0}
  .tabs{display:flex;gap:8px;overflow:auto;padding-bottom:4px;margin-top:14px} .tab{padding:8px 16px;border-radius:999px;border:1px solid var(--line);white-space:nowrap;cursor:pointer;background:#221a10} .tab.active{background:var(--gold);color:#1a1206;font-weight:700}
  .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-top:16px}
  @media(min-width:700px){ .grid{grid-template-columns:repeat(3,1fr)} }
  .book{background:var(--card);border:1px solid var(--line);border-radius:14px;overflow:hidden;cursor:pointer}
  .cover{height:220px;display:flex;align-items:center;justify-content:center;text-align:center;padding:16px;font-family:'IM Fell English',serif;font-size:22px;line-height:1.15;overflow:hidden;position:relative}
  .cover img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover} .cover span{position:relative;z-index:1;text-shadow:0 2px 10px rgba(0,0,0,.8)}
  .book-body{padding:12px} .book-body h3{margin:0;font-family:'Cormorant Garamond',serif;font-size:20px} .book-body p{margin:4px 0;color:var(--muted);font-size:13px}
  .progress{height:6px;background:#2a2012;border-radius:999px;overflow:hidden;margin:8px 0} .progress i{display:block;height:100%;background:var(--gold)}
  .kindle{display:none;position:fixed;inset:0;background:#f5edd8;color:#1a140d;z-index:100;flex-direction:column} .kindle.show{display:flex}
  .k-top{background:#1a140d;color:var(--gold2);padding:12px 16px;display:flex;justify-content:space-between;align-items:center} .k-top button{background:none;border:0;color:var(--gold2);font-size:20px;cursor:pointer}
  .k-page{flex:1;overflow:auto;padding:28px 22px;max-width:680px;margin:auto;width:100%;line-height:1.9;white-space:pre-wrap}
  .k-bottom{background:#1a140d;color:var(--gold2);padding:12px 16px} .k-controls{display:flex;gap:8px;flex-wrap:wrap} .k-controls button{background:#221a10;color:var(--gold2);border:1px solid var(--line);padding:8px 12px;border-radius:999px;cursor:pointer;flex:1}
  .chapters{background:#fff8e6;color:#1a140d;border-radius:12px;padding:12px;margin:10px 0} .chapters div{padding:10px;border-bottom:1px solid #eee;cursor:pointer}
  .plan{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:20px;margin-top:16px;position:relative}
  .plan.popular{border:2px solid var(--gold)} .plan.popular::before{content:"✨ MOST POPULAR";position:absolute;top:-12px;left:50%;transform:translateX(-50%);background:var(--gold);color:#1a1206;font-size:11px;font-weight:700;padding:4px 12px;border-radius:999px}
  .plan h3{margin:0;font-family:'Cormorant Garamond',serif;font-size:26px;color:var(--gold2)} .price{font-size:34px;font-weight:700;margin:8px 0} .price span{font-size:14px;color:var(--muted);font-weight:400}
  .plan ul{list-style:none;padding:0;margin:14px 0} .plan li{padding:7px 0;border-bottom:1px solid #2a2012;font-size:14px} .plan li::before{content:"✓ ";color:var(--gold)}
  .faq{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;margin-top:10px} .faq b{color:var(--gold2)} .faq p{color:var(--muted);font-size:13px;margin:6px 0 0}
  .card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:16px;margin-top:16px} .card h3{margin:0 0 12px;font-family:'Cormorant Garamond',serif;font-size:24px;color:var(--gold2)}
  .stat{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-top:16px} .stat div{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;text-align:center} .stat b{font-size:24px;color:var(--gold2);display:block}
  .book-row{display:flex;gap:10px;align-items:center;background:#221a10;padding:12px;border-radius:12px;margin-bottom:10px}
  .cover-mini{width:52px;height:70px;border-radius:8px;display:flex;align-items:center;justify-content:center;text-align:center;font-family:'IM Fell English',serif;font-size:11px;line-height:1.1;padding:4px;flex-shrink:0;overflow:hidden;position:relative}
  .cover-mini img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
  label{font-size:12px;color:var(--muted);display:block;margin:12px 0 4px}
  .bottom-nav{position:fixed;bottom:0;left:0;right:0;background:#1a140d;border-top:1px solid var(--line);padding:10px 12px;display:flex;gap:8px;z-index:30} .bottom-nav button{flex:1;padding:12px 8px;border-radius:999px;border:0;font-weight:700;cursor:pointer;font-size:13px;white-space:nowrap}
  .modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.88);z-index:200;padding:16px;overflow:auto} .modal-box{background:#1a140d;border:1px solid var(--line);border-radius:16px;padding:20px;max-width:520px;margin:20px auto}
  .pay-box{background:#221a10;border:1px solid var(--gold);border-radius:14px;padding:16px;text-align:center;margin-top:12px}
  .cover-preview{width:100%;height:220px;border-radius:12px;border:1px dashed var(--gold);display:flex;align-items:center;justify-content:center;overflow:hidden;background:#221a10;margin-top:8px;color:var(--muted);font-size:13px;text-align:center}
  .cover-preview img{width:100%;height:100%;object-fit:cover}
  .ig-btn{display:inline-flex;align-items:center;gap:8px;background:linear-gradient(45deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888);color:white;text-decoration:none;padding:12px 18px;border-radius:999px;font-weight:700;font-size:15px}
  .footer{text-align:center;padding:28px 16px 10px;color:var(--muted);font-size:13px}
  .currency-bar{display:flex;gap:8px;align-items:center;justify-content:center;background:#1a140d;border:1px solid var(--line);padding:10px;border-radius:999px;margin-top:12px;font-size:13px;flex-wrap:wrap}
  .bank-box{background:#221a10;border:1px dashed var(--gold);border-radius:12px;padding:14px;text-align:left;margin:12px 0}
  .bank-row{display:flex;justify-content:space-between;gap:10px;padding:6px 0;border-bottom:1px solid #2a2012;font-size:14px}
  .copy-btn{background:#3a2f1e;color:var(--gold2);border:1px solid var(--line);padding:4px 10px;border-radius:999px;cursor:pointer;font-size:12px}
  .pending-card{background:#221a10;border:1px solid var(--line);border-radius:12px;padding:12px;margin-bottom:10px}
  .pending-card img{width:100%;max-height:220px;object-fit:cover;border-radius:8px;margin-top:8px}
  .badge-pending{background:#5a3a00;color:#ffd98a;padding:4px 10px;border-radius:999px;font-size:11px}
  .badge-paid{background:#1e3a1e;color:#a8e6a8;padding:4px 10px;border-radius:999px;font-size:11px}
  .paypal-btn{display:inline-block;background:#0070ba;color:white;text-decoration:none;padding:12px 18px;border-radius:999px;font-weight:700;font-size:15px;margin-top:8px}
</style>
</head>
<body>

<header>
  <div class="logo">🌙 Nightly Reads <span>DARK ACADEMIA • KINDLE STYLE</span></div>
  <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap">
    <select id="currencySelect" class="currency" onchange="changeCurrency(this.value)"></select>
    <a href="https://www.instagram.com/the_anon_author" target="_blank" rel="noopener" style="background:#221a10;border:1px solid var(--line);color:var(--gold2);padding:8px 10px;border-radius:999px;text-decoration:none">📸</a>
    <div id="authArea" style="display:flex;gap:6px;align-items:center">
      <button id="loginBtn" onclick="openAuthModal()" style="background:#221a10;border:1px solid var(--line);color:var(--gold2);padding:8px 12px;border-radius:999px;cursor:pointer">👤 Log in</button>
      <span id="userEmail" style="display:none;color:var(--gold2);font-size:13px"></span>
      <button id="logoutBtn" onclick="logoutUser()" style="display:none;background:none;border:0;color:var(--muted);cursor:pointer">Log out</button>
    </div>
  </div>
</header>

<!-- LIBRARY -->
<div id="view-library" class="view active">
  <div class="wrap">
    <div class="hero"><h1>Read After Dark.</h1><p>Horror • Thriller • Mystery • Christian Fantasy • Sci-Fi • Romance • Psychological Thriller</p><button class="btn" style="max-width:300px" onclick="showView('join')">💳 Join — <span data-price-usd="8"> $8</span>/mo via EFT / PayPal</button><div style="margin-top:12px"><a class="ig-btn" href="https://www.instagram.com/the_anon_author" target="_blank" rel="noopener">📸 Follow @The_anon_author</a></div></div>
    <div class="currency-bar">🌍 Prices shown in <b id="currencyLabel" style="color:var(--gold2)">USD</b> • <span id="currencyNote">Pay by EFT / PayPal in this currency</span> • <button onclick="resetCurrency()" style="background:none;border:0;color:var(--gold);cursor:pointer;text-decoration:underline">Auto-detect</button></div>
    <h2 style="font-family:'Cormorant Garamond',serif;font-size:32px;margin:18px 0 4px">Good evening, Reader.</h2>
    <p style="color:var(--muted);margin:0" id="memberBanner">Continue where you left off • EFT / PayPal Secured</p>
    <input id="search" placeholder="🔍 Search your library..." oninput="renderLibrary()" style="margin-top:14px">
    <div class="tabs"><div class="tab active" onclick="setFilter('all',this)">All (<span id="countAll">0</span>)</div><div class="tab" onclick="setFilter('continue',this)">Continue Reading</div><div class="tab" onclick="setFilter('unlocked',this)">My Books</div><div class="tab" onclick="setFilter('store',this)">Store</div><div class="tab" onclick="showView('account')">🧾 My Payments</div></div>
    <div class="grid" id="grid"></div>
    <div class="footer"><p style="font-family:'Cormorant Garamond',serif;font-size:22px;color:var(--gold2);margin:0">Follow the Author</p><p>New chapters, teasers & behind-the-scenes</p><a class="ig-btn" href="https://www.instagram.com/the_anon_author" target="_blank" rel="noopener">📸 @The_anon_author</a><p style="margin-top:14px">© Nightly Reads • Made with 🌙</p></div>
  </div>
</div>

<!-- JOIN -->
<div id="view-join" class="view">
  <div class="wrap-sm">
    <div class="hero"><h1>Join Nightly Reads</h1><p>One membership. Every book. No ads. Read after dark, forever.</p><div id="memberStatus" style="background:#1a140d;border:1px solid var(--line);padding:10px;border-radius:999px;font-size:13px;margin-top:12px">Checking membership...</div><div class="currency-bar">🌍 Showing prices in <b id="currencyLabel2">USD</b> — change at top</div></div>
    <div class="card" style="border-color:var(--gold)"><h3>🏦 How Payment Works</h3><p style="color:var(--muted);font-size:14px">1. Choose a plan / book<br>2. Pay by EFT / Bank Transfer, Cash Deposit, OR PayPal<br>3. Upload proof of payment<br>4. Admin approves → book unlocks</p><p style="font-size:13px;color:var(--gold2)">EFT / Bank Transfer / Cash Deposit / PayPal. No card needed for EFT.</p></div>
    <div class="plan"><h3>📖 Single Book</h3><div class="price">Pay per book <span>• from <span data-price-usd="4.99">$4.99</span></span></div><ul><li>Pay once via EFT / PayPal for one book</li><li>Keep it forever</li><li>Kindle-style reader, bookmarks, chapters</li><li>Free preview before you pay</li><li>Pay in your local currency</li></ul><button class="btn-outline" onclick="showView('library')">Browse Books →</button></div>
    <div class="plan popular"><h3>🌙 Monthly Member</h3><div class="price"><span data-price-usd="8">$8</span> <span>/ month</span></div><ul><li><b>ALL books unlocked after approval</b></li><li>New books added monthly — included</li><li>Read on phone, tablet, laptop</li><li>Cancel anytime</li></ul><button class="btn" onclick="openPayModal('Monthly Membership',8,'MEMBERSHIP_MONTHLY')">Join Monthly — EFT / PayPal</button></div>
    <div class="plan"><h3>📚 Yearly Member — Save $16</h3><div class="price"><span data-price-usd="80">$80</span> <span>/ year • <span data-price-usd="6.66">$6.66</span>/mo</span></div><ul><li>Everything in Monthly</li><li><b>2 months FREE</b> vs monthly</li><li>Early access to new releases</li><li>Priority requests</li></ul><button class="btn" onclick="openPayModal('Yearly Membership',80,'MEMBERSHIP_YEARLY')">Join Yearly — EFT / PayPal</button></div>
    <div class="plan"><h3>👑 Lifetime Reader</h3><div class="price"><span data-price-usd="149">$149</span> <span>one-time • forever</span></div><ul><li>Everything forever — never pay again</li><li>All future books included</li><li>Your name in Acknowledgements</li><li>Exclusive bonus chapters</li></ul><button class="btn" onclick="openPayModal('Lifetime Membership',149,'MEMBERSHIP_LIFETIME')">Get Lifetime — EFT / PayPal</button></div>
    <div class="card" style="text-align:center"><h3>📸 Follow on Instagram</h3><p style="color:var(--muted)">Teasers, new releases & polls — follow before you miss a chapter.</p><a class="ig-btn" href="https://www.instagram.com/the_anon_author" target="_blank" rel="noopener">📸 Follow @The_anon_author</a></div>
    <h3 style="font-family:'Cormorant Garamond',serif;font-size:24px;margin-top:24px">Questions?</h3>
    <div class="faq"><b>Do I need a PayPal account?</b><p>No. You can pay by EFT / Bank Transfer / Cash Deposit. PayPal is just an extra option.</p></div>
    <div class="faq"><b>How do I pay with PayPal?</b><p>Tap 💙 PayPal in the payment popup, pay at paypal.me/cassy0602, then upload your receipt as proof.</p></div>
    <div class="faq"><b>What happens after I pay?</b><p>Upload proof → Admin approves → ALL books unlock.</p></div>
    <div class="faq"><b>Is it safe?</b><p>Yes. You pay directly to the author via EFT / PayPal. No card details are shared on this site.</p></div>
    <div class="faq"><b>What currency will I pay in?</b><p>Your local currency — choose it at the top.</p></div>
  </div>
</div>

<!-- READER ACCOUNT PAGE -->
<div id="view-account" class="view">
  <div class="wrap-sm">
    <div class="hero"><h1>📚 My Account</h1><p>Your books, on any device. Log in to unlock what you paid for.</p></div>
    <div id="accountLoggedOut" class="card" style="text-align:center">
      <div style="font-size:48px">👤</div>
      <h3>Log in to see your books</h3>
      <p style="color:var(--muted)">Bought a book on your phone? Log in here on your laptop and it will be here too.</p>
      <button class="btn" onclick="openAuthModal()">👤 Log In / Create Account</button>
      <button class="btn-outline" style="margin-top:8px" onclick="showView('library')">Browse Library →</button>
    </div>
    <div id="accountLoggedIn" style="display:none">
      <div class="card" style="text-align:center">
        <div style="font-size:36px">🌙</div>
        <h3 id="accountEmail">you@email.com</h3>
        <p id="accountMemberBadge" style="color:var(--muted)">Not a member yet</p>
        <div style="display:flex;gap:8px">
          <button class="btn-outline" onclick="showView('join')">💳 Join / Upgrade</button>
          <button class="btn-outline" onclick="logoutUser()">Log Out</button>
        </div>
      </div>
      <h3 style="font-family:'Cormorant Garamond',serif;font-size:24px;margin-top:20px">📖 My Books</h3>
      <p style="color:var(--muted);font-size:13px">Only books you have unlocked. Tap to continue reading.</p>
      <div id="myBooksList" style="margin-top:12px"></div>
      <h3 style="font-family:'Cormorant Garamond',serif;font-size:24px;margin-top:20px">🧾 My Payments</h3>
      <div id="accountPaymentsList" style="margin-top:12px"></div>
      <button class="btn-outline" onclick="showView('library')">Browse More Books →</button>
    </div>
  </div>
</div>

<!-- ADMIN -->
<div id="view-admin" class="view">
  <div class="wrap-sm" id="adminLogin"><div class="card" style="text-align:center;padding:28px"><div style="font-size:48px">🔐</div><h3 style="font-size:28px">Admin Login</h3><p style="color:var(--muted)">Log in with your admin email (top-right) first. Only the page owner can access this.</p><button class="btn" style="margin-top:14px" onclick="loginAdmin()">Unlock Admin</button></div></div>
  <div class="wrap-sm" id="adminPanel" style="display:none">
    <div class="stat"><div><b id="statBooks">0</b><span style="color:var(--muted);font-size:13px">Total Books</span></div><div><b id="statFree">0</b><span style="color:var(--muted);font-size:13px">Free</span></div><div><b id="statPaid">0</b><span style="color:var(--muted);font-size:13px">Paid</span></div></div>
    <div class="stat" style="grid-template-columns:1fr 1fr"><div><b id="statPending" style="color:#ffd98a">0</b><span style="color:var(--muted);font-size:13px">⏳ Pending Payments</span></div><div><b id="statApproved">0</b><span style="color:var(--muted);font-size:13px">✅ Approved</span></div></div>
    <div class="tabs"><div class="tab active" id="aTabAdd" onclick="showAdminTab('add')">➕ Add Book</div><div class="tab" id="aTabManage" onclick="showAdminTab('manage')">📚 Manage</div><div class="tab" id="aTabPayments" onclick="showAdminTab('payments')">🧾 Payments</div><div class="tab" id="aTabSettings" onclick="showAdminTab('settings')">⚙️ Settings</div></div>
    <div class="card" id="aPanelAdd">
      <h3 id="formTitle">➕ Add New Book</h3><input type="hidden" id="editIndex" value="-1">
      <label>Book Title *</label><input id="bTitle" placeholder="e.g. My Little Butterfly">
      <label>Author</label><input id="bAuthor" placeholder="e.g. Wren">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px"><div><label>Price (USD) — 0 = Free</label><input id="bPrice" type="number" step="0.01" placeholder="4.99"></div><div><label>Cover Color (if no image)</label><input id="bColor" placeholder="#3b2a1a"></div></div>
      <label>🖼️ Cover Image — Paste Image URL</label><input id="bCover" placeholder="https://...jpg OR leave blank" oninput="updateCoverPreview()">
      <label>🖼️ OR Upload Cover</label><input type="file" id="bCoverFile" accept="image/*" onchange="uploadCover(event)">
      <div class="cover-preview" id="coverPreview">Cover preview will show here</div>
      <button class="btn-outline" style="margin-top:8px" onclick="removeCover()">❌ Remove Cover Image</button>
      <label>Description</label><textarea id="bDesc" placeholder="Short description..."></textarea>
      <label>Book Content * — Use ---CHAPTER--- to split chapters</label><textarea id="bContent" placeholder="Chapter 1... ---CHAPTER--- Chapter 2..." style="height:200px"></textarea>
      <p style="font-size:12px;color:var(--muted)">First 600 chars = FREE PREVIEW. Rest locked until payment approved.</p>
      <button class="btn" onclick="saveBook()">💾 <span id="saveBtnText">Publish Book</span></button>
      <button class="btn-outline" style="margin-top:8px" onclick="clearForm()">Clear Form</button>
      <div id="previewBox" style="margin-top:14px;background:#f5edd8;color:#1a140d;padding:16px;border-radius:12px;display:none"></div>
      <button class="btn-outline" style="margin-top:8px" onclick="previewBook()">👁️ Preview How It Looks</button>
    </div>
    <div class="card" id="aPanelManage" style="display:none"><h3>📚 Manage Books</h3><input id="searchManage" placeholder="🔍 Search books..." oninput="renderManage()"><div id="manageList" style="margin-top:12px"></div></div>
    <div class="card" id="aPanelPayments" style="display:none"><h3>🧾 Pending Payments</h3><p style="color:var(--muted);font-size:13px">Approve after you see the money in your bank / PayPal.</p><div id="paymentsList" style="margin-top:12px"></div></div>
    <div class="card" id="aPanelSettings" style="display:none"><h3>⚙️ Site Settings</h3>
      <label>Site Name</label><input id="siteNameInput" value="🌙 Nightly Reads"><label>Tagline</label><input id="siteTagInput" value="DARK ACADEMIA • KINDLE STYLE"><label>Instagram Link</label><input id="igInput" value="https://www.instagram.com/the_anon_author">
      <h3 style="margin-top:20px">🏦 YOUR Bank / EFT Details</h3>
      <label>Bank Name</label><input id="bankNameInput" value="Capitec Bank"><label>Account Holder Name</label><input id="bankHolderInput" value="YOUR FULL NAME"><label>Account Number</label><input id="bankAccInput" value="1234567890"><label>Branch Code</label><input id="bankBranchInput" value="470010"><label>Account Type</label><input id="bankTypeInput" value="Savings / Cheque"><label>Payment Reference</label><input id="bankRefInput" value="NightlyReads + Your Name">
      <label>Cash / EFT Instructions</label><textarea id="bankCashInput">EFT / Bank Transfer: Use the account above. Cash: Deposit cash at any ATM / branch using the account above.</textarea>
      <label>WhatsApp / Contact</label><input id="bankContactInput" placeholder="e.g. WhatsApp or Instagram">
      <h3 style="margin-top:20px">💙 YOUR PayPal</h3><label>PayPal.me Link / Email</label><input id="paypalInput" value="https://paypal.me/cassy0602">
      <p style="font-size:12px;color:var(--muted)">⚠️ Change these to YOUR real bank details before sharing the link.</p>
      <button class="btn" style="margin-top:14px" onclick="saveSettings()">Save Settings</button><hr style="border:1px solid var(--line);margin:20px 0"><h3>💾 Backup</h3><button class="btn-outline" onclick="exportData()">📤 Export Backup</button><button class="btn-outline" style="margin-top:8px" onclick="document.getElementById('importFile').click()">📥 Import Backup</button><input type="file" id="importFile" style="display:none" onchange="importData(event)"><button class="btn-outline" style="margin-top:12px" onclick="logoutAdmin()">Log Out</button>
    </div>
  </div>
</div>

<!-- READER -->
<div class="kindle" id="kindle">
  <div class="k-top"><button onclick="closeReader()">← Library</button><span id="kTitle" style="font-family:'IM Fell English',serif">Book</span><button onclick="toggleBookmark()">🔖 <span id="bmLabel">Save</span></button></div>
  <div class="k-page" id="kPage"></div>
  <div class="k-bottom"><div style="display:flex;justify-content:space-between;font-size:12px;opacity:.8"><span id="kProgressText">0% • Page 1</span><span id="kTime">~ 4 min left</span></div><div class="progress" style="background:#2a2012"><i id="kProgressBar" style="width:0%"></i></div><div class="k-controls"><button onclick="changeFont(-2)">A- Smaller</button><button onclick="changeFont(2)">A+ Bigger</button><button onclick="toggleTheme()">🌙 / ☀️ Theme</button><button onclick="showChapters()">☰ Chapters</button></div><div style="display:flex;gap:8px;margin-top:10px"><button onclick="prevPage()" style="flex:1;background:var(--gold);color:#1a1206;border:0;padding:12px;border-radius:999px;font-weight:700">← Prev</button><button onclick="nextPage()" style="flex:1;background:var(--gold);color:#1a1206;border:0;padding:12px;border-radius:999px;font-weight:700">Next →</button></div><div id="chapterList" class="chapters" style="display:none"></div></div>
</div>

<!-- PAY MODAL -->
<div class="modal" id="payModal"><div class="modal-box">
  <h2 style="margin:0" id="payTitle">Unlock Book</h2><p id="payDesc" style="color:var(--muted)"></p>
  <div class="pay-box"><p id="payPrice" style="font-size:26px;font-weight:700;color:var(--gold2);margin:0">$4.99</p><p id="payCurrencyNote" style="font-size:12px;color:var(--muted)"></p><p style="font-size:13px;color:var(--muted)">🏦 Pay by EFT / Bank Transfer or 💙 PayPal — then upload proof below.</p></div>
  <div class="bank-box" id="bankDetailsBox"></div>
  <div class="bank-box" id="paypalBox" style="display:none"></div>
  <div style="display:flex;gap:8px"><button class="btn-outline" onclick="setPayMethod('transfer')">🏦 EFT / Bank Transfer</button><button class="btn-outline" onclick="setPayMethod('cash')">💵 Cash Deposit</button></div>
  <div style="display:flex;gap:8px;margin-top:8px"><button class="btn-outline" onclick="setPayMethod('paypal')">💙 PayPal</button></div>
  <p id="payMethodNote" style="font-size:13px;color:var(--gold2);margin:10px 0">Method: EFT / Bank Transfer</p>
  <label>Your Full Name *</label><input id="payerName" placeholder="e.g. Thandi M">
  <label>Your Email / Instagram</label><input id="buyerEmail" placeholder="Email or @instagram">
  <label>Payment Reference You Used *</label><input id="payerRef" placeholder="e.g. NightlyReads Thandi">
  <label>📸 Upload Proof of Payment *</label><input type="file" id="proofFile" accept="image/*" onchange="uploadProof(event)">
  <div id="proofPreview" style="margin-top:8px;display:none"><img id="proofImg" style="width:100%;border-radius:10px"></div>
  <p style="font-size:12px;color:var(--muted)">After you submit, Admin will check the bank / PayPal and approve. You'll see “Pending” until then.</p>
  <button class="btn" onclick="submitPayment()">✅ I Have Paid — Submit Proof</button>
  <button class="btn-outline" style="margin-top:12px" onclick="closePayModal()">Cancel</button>
</div></div>

<div class="modal" id="successModal"><div class="modal-box" style="text-align:center"><div style="font-size:52px">🧾</div><h2>Proof Submitted!</h2><p id="successText" style="color:var(--muted)">Unlocked!</p><p style="font-size:13px;color:var(--muted)">Admin will approve after checking the bank / PayPal. Check My Account for status.</p><button class="btn" onclick="closeSuccess()">📚 Back to Library →</button></div></div>

<!-- AUTH MODAL - FIXED EMAIL CONFIRMATION -->
<div class="modal" id="authModal"><div class="modal-box" style="text-align:center">
  <h2 style="margin:0">🌙 Nightly Reads</h2>
  <p style="color:var(--muted)" id="authSubtitle">Log in to keep your books on any device.</p>
  <div id="authLoginForm">
    <label style="text-align:left">Email</label><input id="authEmail" type="email" placeholder="you@email.com">
    <label style="text-align:left">Password</label><input id="authPass" type="password" placeholder="Password (min 6 chars)">
    <button class="btn" style="margin-top:14px" onclick="loginUser()">Log In</button>
    <button class="btn-outline" style="margin-top:8px" onclick="signupUser()">Create Account</button>
    <button style="background:none;border:0;color:var(--gold);cursor:pointer;margin-top:10px;text-decoration:underline" onclick="showForgotForm()">Forgot password?</button>
  </div>
  <div id="authForgotForm" style="display:none">
    <label style="text-align:left">Email for reset link</label><input id="forgotEmail" type="email" placeholder="you@email.com">
    <button class="btn" style="margin-top:14px" onclick="sendResetEmail()">Send Reset Link</button>
    <button class="btn-outline" style="margin-top:8px" onclick="showLoginForm()">Back to Log In</button>
    <p style="font-size:12px;color:var(--muted)">Check inbox + spam. Link expires in 1 hour.</p>
  </div>
  <div id="authConfirmBox" style="display:none;background:#221a10;border:1px solid var(--gold);border-radius:12px;padding:12px;margin-top:12px">
    <b style="color:var(--gold2)">📧 Check your email</b>
    <p style="font-size:13px;color:var(--muted)">We sent a confirmation link to <b id="confirmEmailText" style="color:var(--gold2)"></b>. Click it, then come back here.</p>
    <button class="btn" style="margin-top:8px" onclick="checkIfConfirmed()">✅ I Clicked The Link — Let Me In</button>
    <button class="btn-outline" style="margin-top:8px" onclick="resendConfirmation()">Resend Confirmation Email</button>
    <p style="font-size:12px;color:var(--muted)">Didn't get it? Check spam / promotions. Still stuck? Tap Resend.</p>
    <button style="background:none;border:0;color:var(--gold);cursor:pointer;text-decoration:underline;margin-top:6px" onclick="showLoginForm()">Back to Log In</button>
  </div>
  <div id="authResetForm" style="display:none">
    <label style="text-align:left">New Password</label><input id="newPass" type="password" placeholder="New password (min 6 chars)">
    <label style="text-align:left">Confirm New Password</label><input id="newPass2" type="password" placeholder="Repeat new password">
    <button class="btn" style="margin-top:14px" onclick="updatePassword()">Save New Password</button>
  </div>
  <button class="btn-outline" style="margin-top:12px" onclick="closeAuthModal()">Close</button>
</div></div>

<!-- BOTTOM NAV -->
<div class="bottom-nav">
  <button id="navLibrary" style="background:var(--gold)" onclick="showView('library')">📚 Library</button>
  <button id="navJoin" style="background:#221a10;color:var(--gold2);border:1px solid var(--line)" onclick="showView('join')">💳 Join</button>
  <button id="navAccount" style="background:#221a10;color:var(--gold2);border:1px solid var(--line)" onclick="showView('account')">👤 My Account</button>
  <button id="navAdmin" style="background:#221a10;color:var(--gold2);border:1px solid var(--line)" onclick="showView('admin')">🔑 Admin</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
// ===== CONFIG - CHANGE THESE 3 =====
const SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
const SUPABASE_ANON_KEY = "YOUR-ANON-PUBLIC-KEY";
const ADMIN_EMAIL = "YOUR-ADMIN-EMAIL@gmail.com";
const supabaseClient = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
const INSTAGRAM_URL = "https://www.instagram.com/the_anon_author";

// ===== CURRENCY =====
const CURRENCIES={USD:{symbol:"$",rate:1,name:"USD — US Dollar"},ZAR:{symbol:"R",rate:18.4,name:"ZAR — South African Rand"},GBP:{symbol:"£",rate:0.79,name:"GBP — British Pound"},EUR:{symbol:"€",rate:0.92,name:"EUR — Euro"},AUD:{symbol:"A$",rate:1.52,name:"AUD — Australian Dollar"},CAD:{symbol:"C$",rate:1.36,name:"CAD — Canadian Dollar"},NGN:{symbol:"₦",rate:1580,name:"NGN — Nigerian Naira"},KES:{symbol:"KSh",rate:129,name:"KES — Kenyan Shilling"},GHS:{symbol:"GH₵",rate:15.2,name:"GHS — Ghana Cedi"},INR:{symbol:"₹",rate:83.5,name:"INR — Indian Rupee"},BRL:{symbol:"R$",rate:5.05,name:"BRL — Brazilian Real"},JPY:{symbol:"¥",rate:151,name:"JPY — Japanese Yen"},AED:{symbol:"AED ",rate:3.67,name:"AED — UAE Dirham"},PHP:{symbol:"₱",rate:56.5,name:"PHP — Philippine Peso"}};
function detectCurrency(){ try{ const lang=(navigator.language||"en-US").toLowerCase(); const tz=Intl.DateTimeFormat().resolvedOptions().timeZone||""; if(lang.includes("za")||tz.includes("Johannesburg")||tz.includes("Africa")) return "ZAR"; if(lang.includes("gb")||tz.includes("London")) return "GBP"; if(lang.includes("ng")) return "NGN"; if(lang.includes("ke")) return "KES"; if(lang.includes("gh")) return "GHS"; if(lang.includes("in")) return "INR"; if(lang.includes("au")) return "AUD"; if(lang.includes("ca")) return "CAD"; if(lang.includes("br")) return "BRL"; if(lang.includes("jp")) return "JPY"; if(lang.includes("ae")) return "AED"; if(lang.includes("ph")) return "PHP"; if(lang.startsWith("de")||lang.startsWith("fr")||lang.startsWith("es")||lang.startsWith("it")||tz.includes("Europe")) return "EUR"; }catch(e){} return "USD"; }
let currentCurrency = localStorage.getItem('nightly_currency') || detectCurrency(); if(!CURRENCIES[currentCurrency]) currentCurrency="USD";
function convertUSD(u){ return u*CURRENCIES[currentCurrency].rate; }
function formatPrice(u){ if(u==0) return "FREE"; const v=convertUSD(u); const c=CURRENCIES[currentCurrency]; if(["JPY","NGN","KES","INR"].includes(currentCurrency)) return c.symbol+Math.round(v).toLocaleString(); return c.symbol+v.toFixed(2); }
function refreshPrices(){ document.querySelectorAll('[data-price-usd]').forEach(el=>{ el.innerText=formatPrice(parseFloat(el.dataset.priceUsd)); }); const l1=document.getElementById('currencyLabel'); if(l1) l1.innerText=currentCurrency+" — "+CURRENCIES[currentCurrency].name; const l2=document.getElementById('currencyLabel2'); if(l2) l2.innerText=currentCurrency; const sel=document.getElementById('currencySelect'); if(sel) sel.value=currentCurrency; }
function initCurrencySelect(){ const sel=document.getElementById('currencySelect'); sel.innerHTML=Object.keys(CURRENCIES).map(k=>`<option value="${k}">${k} ${CURRENCIES[k].symbol}</option>`).join(''); sel.value=currentCurrency; }
function changeCurrency(code){ currentCurrency=code; localStorage.setItem('nightly_currency',code); refreshPrices(); renderLibrary(); if(document.getElementById('view-join').classList.contains('active')) updateMemberStatus(); }
function resetCurrency(){ changeCurrency(detectCurrency()); }

// ===== STATE =====
let settings={}, books=[], payments=[], myUnlocks=[], currentUser=null, isAdmin=false, filter='all', currentBook=null, currentPage=0, fontSize=19, darkTheme=false, pages=[], pendingPay=null, payMethod='transfer', proofData='';
let bookmarks=JSON.parse(localStorage.getItem('nightly_bm_final')||'{}');
function save(){ localStorage.setItem('nightly_bm_final', JSON.stringify(bookmarks)); }
function getBank(){ return { name: settings.bankName||"Capitec Bank", holder: settings.bankHolder||"YOUR FULL NAME", acc: settings.bankAcc||"1234567890", branch: settings.branch||"470010", type: settings.bankType||"Savings / Cheque", ref: settings.bankRef||"NightlyReads + Your Name", cash: settings.bankCash||"EFT / Bank Transfer: Use the account above. Cash: Deposit cash at any ATM / branch using the account above.", contact: settings.bankContact||"Instagram @The_anon_author" }; }
function getPayPalLink(){ let l=(settings.paypal||"https://paypal.me/cassy0602").trim(); if(!l) return "https://paypal.me/cassy0602"; if(l.includes("@") && !l.includes("http")) return "https://paypal.me/"+l.split("@")[0]; if(!l.startsWith("http")) return "https://"+l; return l; }
function copyText(t){ navigator.clipboard?.writeText(t).then(()=>alert('Copied: '+t)); }

// ===== SUPABASE LOAD =====
async function loadFromSupabase(){
  try{
    const { data: b } = await supabaseClient.from('books').select('*').order('created_at',{ascending:false});
    const { data: p } = await supabaseClient.from('payments').select('*').order('created_at',{ascending:false});
    const { data: s } = await supabaseClient.from('settings').select('data').eq('id',1).single();
    books = (b||[]).map(x=>({id:x.id,title:x.title,author:x.author,price:Number(x.price),desc:x.description,content:x.content,color:x.color,cover:x.cover,unlocked:false,progress:0}));
    payments = (p||[]).map(x=>({id:x.id,label:x.label,code:x.code,priceUSD:Number(x.price_usd),amount:x.amount,currency:x.currency,method:x.method,name:x.name,ref:x.ref,contact:x.contact,proof:x.proof_url,status:x.status,date:new Date(x.created_at).toLocaleString()}));
    settings = s?.data || {};
  }catch(e){ console.log("Supabase not set up yet, using sample books", e);
    if(!books.length) books=[{title:"My Little Butterfly",author:"Wren",price:4.99,desc:"A dark psychological romance about watching, being watched, and learning to fly.",content:"Chapter 1 — The Garden Window\n\nThe garden had always kept its secrets behind glass...\n\n---CHAPTER---\nChapter 2 — The Hollow Library\n\nThe lamps burned low...",color:"#3b2a1a",cover:"",unlocked:false,progress:0}];
  }
  renderLibrary(); if(isAdmin) renderAdmin(); refreshPrices();
}
async function loadMyUnlocks(){
  if(!currentUser){ myUnlocks=[]; return; }
  const { data } = await supabaseClient.from('payments').select('code,label,status').eq('user_id',currentUser.id).eq('status','approved');
  myUnlocks=[]; (data||[]).forEach(p=>{ if(p.code.startsWith('MEMBERSHIP')) myUnlocks.push('MEMBERSHIP'); myUnlocks.push(p.code); myUnlocks.push(p.label); });
  renderLibrary(); updateMemberStatus();
  if(document.getElementById('view-account').classList.contains('active')) renderAccountPage();
}
function isMember(){ return myUnlocks.includes('MEMBERSHIP'); }
function isBookUnlocked(b){ return b.unlocked || myUnlocks.includes(b.title) || isMember(); }

// ===== AUTH - FIXED EMAIL CONFIRMATION =====
async function initAuth(){
  const hash = window.location.hash;
  if(hash.includes('access_token') || hash.includes('type=signup') || hash.includes('type=recovery') || hash.includes('type=email_change')){
    setTimeout(()=> window.history.replaceState({}, '', window.location.pathname), 1000);
  }
  const { data } = await supabaseClient.auth.getSession();
  currentUser = data.session?.user || null; updateAuthUI(); if(currentUser) await loadMyUnlocks();
  supabaseClient.auth.onAuthStateChange(async(event, session)=>{
    if(event === 'SIGNED_IN' || event === 'USER_UPDATED' || event === 'TOKEN_REFRESHED'){
      currentUser = session?.user || null; updateAuthUI();
      if(currentUser){
        closeAuthModal(); showLoginForm(); await loadMyUnlocks();
        if(event === 'SIGNED_IN' && window.location.hash.includes('type=signup')){
          alert('✅ Email confirmed! Welcome to Nightly Reads 🌙'); showView('account');
        }
      }
    }
    if(event === 'SIGNED_OUT'){ currentUser=null; myUnlocks=[]; updateAuthUI(); renderLibrary(); renderAccountPage(); }
    if(event === 'PASSWORD_RECOVERY'){
      openAuthModal();
      document.getElementById('authLoginForm').style.display='none';
      document.getElementById('authForgotForm').style.display='none';
      document.getElementById('authResetForm').style.display='block';
      document.getElementById('authSubtitle').innerText='Set your new password';
    }
  });
}
function updateAuthUI(){
  const lb=document.getElementById('loginBtn'), ob=document.getElementById('logoutBtn'), em=document.getElementById('userEmail');
  if(!lb) return;
  if(currentUser){ lb.style.display='none'; ob.style.display='block'; em.style.display='block'; em.innerText=currentUser.email; isAdmin=(currentUser.email===ADMIN_EMAIL); }
  else { lb.style.display='block'; ob.style.display='none'; em.style.display='none'; isAdmin=false; }
  const adminBtn=document.getElementById('navAdmin');
  if(adminBtn){ adminBtn.style.display='block'; const isOwner=currentUser && currentUser.email===ADMIN_EMAIL; adminBtn.style.opacity=isOwner?'1':'0.75'; if(!isOwner && document.getElementById('view-admin').classList.contains('active')) showView('library'); }
  if(document.getElementById('view-account').classList.contains('active')) renderAccountPage();
}
function openAuthModal(){ document.getElementById('authModal').style.display='block'; }
function closeAuthModal(){ document.getElementById('authModal').style.display='none'; }
function showForgotForm(){ document.getElementById('authLoginForm').style.display='none'; document.getElementById('authForgotForm').style.display='block'; document.getElementById('authConfirmBox').style.display='none'; document.getElementById('forgotEmail').value=document.getElementById('authEmail').value; }
function showLoginForm(){ document.getElementById('authLoginForm').style.display='block'; document.getElementById('authForgotForm').style.display='none'; document.getElementById('authResetForm').style.display='none'; document.getElementById('authConfirmBox').style.display='none'; document.getElementById('authSubtitle').innerText='Log in to keep your books on any device.'; }
function showConfirmBox(email){
  document.getElementById('authLoginForm').style.display='none';
  document.getElementById('authForgotForm').style.display='none';
  document.getElementById('authResetForm').style.display='none';
  document.getElementById('confirmEmailText').innerText=email;
  document.getElementById('authConfirmBox').style.display='block';
  document.getElementById('authSubtitle').innerText='Check your email to confirm';
  localStorage.setItem('nightly_pending_email', email);
}
async function signupUser(){
  const email=document.getElementById('authEmail').value.trim(); const password=document.getElementById('authPass').value;
  if(!email||password.length<6) return alert('Enter email + password (min 6 chars)');
  const { data, error } = await supabaseClient.auth.signUp({email, password, options:{ emailRedirectTo: window.location.origin + '/' }});
  if(error) return alert(error.message);
  if(!data.session){ showConfirmBox(email); } else { alert('✅ Account created! You are logged in.'); closeAuthModal(); showView('account'); }
}
async function loginUser(){
  const email=document.getElementById('authEmail').value.trim(); const password=document.getElementById('authPass').value;
  if(!email||!password) return alert('Enter email + password');
  const { data, error } = await supabaseClient.auth.signInWithPassword({email, password});
  if(error){
    const msg=error.message.toLowerCase();
    if(msg.includes('confirm') || msg.includes('not confirmed') || msg.includes('email not confirmed')){
      showConfirmBox(email); alert('📧 Your email is not confirmed yet.\n\nWe showed the Resend button below - tap it, then check inbox + spam.'); return;
    }
    if(msg.includes('invalid login') || msg.includes('invalid credentials')){ return alert('❌ Wrong email or password.\n\nTry again, or tap "Forgot password?" below.'); }
    return alert(error.message);
  }
  closeAuthModal(); showLoginForm(); alert('✅ Logged in as '+email); showView('account');
}
async function logoutUser(){ await supabaseClient.auth.signOut(); currentUser=null; myUnlocks=[]; updateAuthUI(); renderLibrary(); renderAccountPage(); }
async function checkIfConfirmed(){
  const { data } = await supabaseClient.auth.getSession();
  if(data.session){ alert('✅ Email confirmed! You are logged in.'); closeAuthModal(); showView('account'); }
  else { alert('⏳ Not confirmed yet.\n\n1. Open your email inbox + spam\n2. Click the Nightly Reads confirmation link\n3. Then tap this button again'); }
}
async function resendConfirmation(){
  const email=document.getElementById('authEmail').value.trim() || localStorage.getItem('nightly_pending_email') || document.getElementById('confirmEmailText').innerText;
  if(!email) return alert('Enter your email first');
  const { error } = await supabaseClient.auth.resend({type:'signup', email, options:{ emailRedirectTo: window.location.origin + '/' }});
  if(error) return alert(error.message); alert('✅ Confirmation email resent to '+email+'\nCheck inbox + spam / promotions.');
}
async function sendResetEmail(){ const email=document.getElementById('forgotEmail').value.trim(); if(!email) return alert('Enter your email'); const { error } = await supabaseClient.auth.resetPasswordForEmail(email,{redirectTo: window.location.origin + '/?reset=true'}); if(error) return alert(error.message); alert('✅ Reset link sent to '+email+'. Check inbox + spam.'); showLoginForm(); }
async function updatePassword(){ const p1=document.getElementById('newPass').value; const p2=document.getElementById('newPass2').value; if(p1.length<6) return alert('Password must be at least 6 characters'); if(p1!==p2) return alert('Passwords do not match'); const { error } = await supabaseClient.auth.updateUser({password:p1}); if(error) return alert(error.message); alert('✅ Password updated!'); closeAuthModal(); showLoginForm(); }
function initPasswordRecovery(){ if(window.location.hash.includes('type=recovery')){ openAuthModal(); document.getElementById('authLoginForm').style.display='none'; document.getElementById('authResetForm').style.display='block'; } }

// ===== ACCOUNT PAGE =====
function renderAccountPage(){
  const loggedOut=document.getElementById('accountLoggedOut'); const loggedIn=document.getElementById('accountLoggedIn');
  if(!currentUser){ loggedOut.style.display='block'; loggedIn.style.display='none'; return; }
  loggedOut.style.display='none'; loggedIn.style.display='block';
  document.getElementById('accountEmail').innerText=currentUser.email;
  document.getElementById('accountMemberBadge').innerHTML=isMember() ? '✅ <b style="color:var(--gold2)">MEMBER — All books unlocked</b>' : 'Not a member yet — <a href="#" onclick="showView(\'join\');return false;" style="color:var(--gold2)">Join to unlock everything</a>';
  const mine=books.filter(b=>isBookUnlocked(b));
  document.getElementById('myBooksList').innerHTML=mine.map(b=>{ const idx=books.indexOf(b); const pct=b.progress||0; return `<div class="book-row" onclick="openBook(${idx})" style="cursor:pointer">${coverHTML(b,'cover-mini')}<div style="flex:1;min-width:0"><b>${b.title}</b><br><span style="color:var(--muted);font-size:12px">${b.author} • ${pct?pct+'% finished':'Tap to Read'}</span><div class="progress"><i style="width:${pct}%"></i></div></div><span style="color:var(--gold2)">→</span></div>`; }).join('') || '<p style="color:var(--muted)">No books yet. Buy a book or join to unlock.</p>';
  loadMyPaymentsForAccount();
}
async function loadMyPaymentsForAccount(){
  if(!currentUser) return;
  const { data } = await supabaseClient.from('payments').select('*').eq('user_id',currentUser.id).order('created_at',{ascending:false});
  document.getElementById('accountPaymentsList').innerHTML=(data||[]).map(p=>`<div class="pending-card"><b>${p.label}</b> — ${p.amount} ${p.currency}<br><span style="color:var(--muted);font-size:12px">${p.method} • ${new Date(p.created_at).toLocaleString()}</span><br><span class="${p.status==='pending'?'badge-pending':'badge-paid'}">${p.status==='pending'?'⏳ PENDING':'✅ APPROVED'}</span>${p.proof_url?`<img src="${p.proof_url}">`:''}</div>`).join('') || '<p style="color:var(--muted)">No payments yet.</p>';
}

// ===== VIEWS / LIBRARY =====
function showView(v){
  if(v==='admin' && !(currentUser && currentUser.email===ADMIN_EMAIL)){ alert('Admin is only for the page owner. Log in with the admin account.'); openAuthModal(); return; }
  ['library','join','admin','account'].forEach(x=>document.getElementById('view-'+x).classList.toggle('active',x===v));
  document.getElementById('navLibrary').style.background=v==='library'?'var(--gold)':'#221a10';
  document.getElementById('navJoin').style.background=v==='join'?'var(--gold)':'#221a10';
  document.getElementById('navAccount').style.background=v==='account'?'var(--gold)':'#221a10';
  document.getElementById('navAdmin').style.background=v==='admin'?'var(--gold)':'#221a10';
  if(v==='library') renderLibrary(); if(v==='join') updateMemberStatus(); if(v==='admin'&&isAdmin) renderAdmin(); if(v==='account') renderAccountPage();
  refreshPrices(); window.scrollTo({top:0});
}
function updateMemberStatus(){ const el=document.getElementById('memberStatus'); const b=document.getElementById('memberBanner'); if(isMember()){ el.innerHTML='✅ <b>You are a Member!</b> All books unlocked.'; b.innerHTML='✅ Member — All books unlocked • Welcome back'; } else { el.innerHTML='👋 Not a member yet — choose a plan below to unlock everything.'; b.innerHTML='Continue where you left off • EFT / PayPal Secured'; } }
function setFilter(f,el){ filter=f; document.querySelectorAll('#view-library .tab').forEach(t=>t.classList.remove('active')); el.classList.add('active'); renderLibrary(); }
function coverHTML(b,cls){ if(b.cover) return `<div class="${cls}" style="background:${b.color||'#2a2012'}"><img src="${b.cover}" alt=""><span>${b.title}</span></div>`; return `<div class="${cls}" style="background:${b.color||'#2a2012'}"><span>${b.title}</span></div>`; }
function renderLibrary(){ document.getElementById('countAll').innerText=books.length; updateMemberStatus(); const q=(document.getElementById('search').value||'').toLowerCase(); const grid=document.getElementById('grid'); grid.innerHTML=''; books.filter(b=>{ if(q&&!(b.title+b.author).toLowerCase().includes(q)) return false; if(filter==='continue'&&!b.progress) return false; if(filter==='unlocked'&&!isBookUnlocked(b)) return false; if(filter==='store'&&isBookUnlocked(b)) return false; return true; }).forEach(b=>{ const idx=books.indexOf(b); const unlocked=isBookUnlocked(b); const pct=b.progress||0; const pending=payments.find(p=>p.label===b.title&&p.status==='pending'); grid.innerHTML+=`<div class="book" onclick="openBook(${idx})">${coverHTML(b,'cover')}<div class="book-body"><h3>${b.title}</h3><p>${b.author} • ${formatPrice(b.price)}</p><p>${b.desc}</p><div class="progress"><i style="width:${pct}%"></i></div><p>${unlocked?(pct?pct+'% finished — Tap to Continue':'✅ Unlocked — Tap to Read'):pending?'⏳ Payment Pending — Waiting for approval':'🔒 Locked — EFT / PayPal — Tap to Pay'}</p><a href="${INSTAGRAM_URL}" target="_blank" rel="noopener" onclick="event.stopPropagation()" style="color:var(--gold2);font-size:12px;text-decoration:none">📸 @The_anon_author</a></div></div>`; }); refreshPrices(); }

// ===== PAYMENTS =====
function setPayMethod(m){ payMethod=m; const box=document.getElementById('paypalBox'); if(m==='paypal'){ document.getElementById('payMethodNote').innerText='Method: 💙 PayPal'; if(box){ box.style.display='block'; box.innerHTML=`<b>💙 Pay with PayPal:</b><br><span style="font-size:13px;color:var(--muted)">Tap below, pay the exact amount, then come back and upload your PayPal receipt here.</span><br><a class="paypal-btn" href="${getPayPalLink()}" target="_blank" rel="noopener">💙 Pay with PayPal →</a><br><span style="font-size:12px;color:var(--muted)">${getPayPalLink()}</span>`; } } else { document.getElementById('payMethodNote').innerText='Method: '+(m==='cash'?'💵 Cash Deposit':'🏦 EFT / Bank Transfer'); if(box) box.style.display='none'; } }
function uploadProof(e){ const f=e.target.files[0]; if(!f) return; const r=new FileReader(); r.onload=()=>{ proofData=r.result; document.getElementById('proofPreview').style.display='block'; document.getElementById('proofImg').src=r.result; }; r.readAsDataURL(f); }
function openPayModal(label,priceUSD,code){ pendingPay={label,price:priceUSD,code}; proofData=''; payMethod='transfer'; const display=formatPrice(priceUSD); const isBook=code&&!code.startsWith('MEMBERSHIP'); document.getElementById('payTitle').innerText=isBook?'Unlock: '+label:label; document.getElementById('payDesc').innerText=isBook?'You are paying for "'+label+'" — unlocks after Admin approves your proof.':' '+label+' — Unlocks ALL books after Admin approves your proof.'; document.getElementById('payPrice').innerText=display+' '+currentCurrency; document.getElementById('payCurrencyNote').innerText=`Pay exactly ${display} in ${currentCurrency} • Original: $${priceUSD.toFixed(2)} USD • Use your name as reference`; const bank=getBank(); document.getElementById('bankDetailsBox').innerHTML=`<b>🏦 Pay To:</b><div class="bank-row"><span>Bank</span><b>${bank.name}</b></div><div class="bank-row"><span>Account Holder</span><b>${bank.holder}</b></div><div class="bank-row"><span>Account Number</span><b>${bank.acc} <button class="copy-btn" onclick="copyText('${bank.acc}')">Copy</button></b></div><div class="bank-row"><span>Branch Code</span><b>${bank.branch}</b></div><div class="bank-row"><span>Account Type</span><b>${bank.type}</b></div><div class="bank-row"><span>Reference</span><b>${bank.ref}</b></div><div style="font-size:13px;margin-top:8px;color:var(--gold2)">${bank.cash}</div><div style="font-size:12px;color:var(--muted);margin-top:6px">Contact: ${bank.contact}</div>`; document.getElementById('payerName').value=''; document.getElementById('buyerEmail').value=''; document.getElementById('payerRef').value=''; document.getElementById('proofFile').value=''; document.getElementById('proofPreview').style.display='none'; document.getElementById('payModal').style.display='block'; setPayMethod('transfer'); }
async function submitPayment(){ if(!currentUser){ alert('Please log in / create an account first so your book stays unlocked on any device.'); openAuthModal(); return; } const name=document.getElementById('payerName').value.trim(); const ref=document.getElementById('payerRef').value.trim(); const contact=document.getElementById('buyerEmail').value.trim(); if(!name||!ref) return alert('Please enter your Name + Payment Reference'); if(!proofData) return alert('Please upload proof of payment'); let proof_url=proofData; const file=document.getElementById('proofFile').files[0]; if(file){ const path=`proof-${Date.now()}-${file.name}`; const { error } = await supabaseClient.storage.from('proofs').upload(path, file); if(!error) proof_url=supabaseClient.storage.from('proofs').getPublicUrl(path).data.publicUrl; } await supabaseClient.from('payments').insert({label:pendingPay.label,code:pendingPay.code,price_usd:pendingPay.price,amount:formatPrice(pendingPay.price),currency:currentCurrency,method:payMethod,name,ref,contact,proof_url,status:'pending',user_id:currentUser.id}); await loadFromSupabase(); closePayModal(); document.getElementById('successText').innerText=`Thanks ${name}! Your proof for "${pendingPay.label}" was submitted. Admin will approve after checking the bank / PayPal.`; document.getElementById('successModal').style.display='block'; }
function closePayModal(){ document.getElementById('payModal').style.display='none'; }
function closeSuccess(){ document.getElementById('successModal').style.display='none'; showView('library'); renderLibrary(); }

// ===== READER =====
function splitPages(t){ const c=[]; for(let i=0;i<t.length;i+=900) c.push(t.slice(i,i+900)); return c.length?c:[""]; }
function openBook(i){ const b=books[i]; const unlocked=isBookUnlocked(b); if(!unlocked){ if(confirm(`🔒 "${b.title}" — ${formatPrice(b.price)} (${currentCurrency})\n\nFREE PREVIEW:\n${b.content.slice(0,600)}\n\nPay via EFT / PayPal to read the full book.\nTap OK to see payment details.`)){ openPayModal(b.title,b.price,b.title); } else { openPreview(i); } return; } startReading(i); }
function openPreview(i){ currentBook=i; currentPage=0; pages=splitPages(books[i].content.slice(0,600)+"\n\n--- END OF FREE PREVIEW ---\n🔒 Pay via EFT / PayPal to continue."); document.getElementById('kindle').classList.add('show'); showPage(); }
function startReading(i){ currentBook=i; currentPage=bookmarks[books[i].title]||0; pages=splitPages(books[i].content); document.getElementById('kindle').classList.add('show'); showPage(); }
function showPage(){ const b=books[currentBook]; document.getElementById('kTitle').innerText=b.title; const el=document.getElementById('kPage'); el.innerText=pages[currentPage]||""; el.style.fontSize=fontSize+'px'; const pct=Math.round(((currentPage+1)/pages.length)*100); document.getElementById('kProgressText').innerText=`${pct}% • Page ${currentPage+1} of ${pages.length}`; document.getElementById('kProgressBar').style.width=pct+'%'; document.getElementById('kTime').innerText=`~ ${Math.max(1,pages.length-currentPage)} min left`; document.getElementById('bmLabel').innerText=bookmarks[b.title]==currentPage?'Saved ✓':'Save'; b.progress=pct; save(); }
function nextPage(){ if(currentPage<pages.length-1){currentPage++;showPage();} else {alert('🎉 Finished!'); closeReader();} }
function prevPage(){ if(currentPage>0){currentPage--;showPage();} }
function changeFont(d){ fontSize=Math.max(14,Math.min(30,fontSize+d)); showPage(); }
function toggleTheme(){ darkTheme=!darkTheme; const el=document.getElementById('kPage'); el.style.background=darkTheme?'#1a140d':'#f5edd8'; el.style.color=darkTheme?'#efe6d0':'#1a140d'; }
function toggleBookmark(){ bookmarks[books[currentBook].title]=currentPage; save(); showPage(); alert('🔖 Bookmark saved!'); }
function showChapters(){ const b=books[currentBook]; const chaps=b.content.split('---CHAPTER---'); const list=document.getElementById('chapterList'); list.style.display=list.style.display==='none'?'block':'none'; list.innerHTML='<b>Chapters</b>'+chaps.map((c,i)=>`<div onclick="goToChapter(${i})">Chapter ${i+1} — ${c.trim().split('\n')[0].slice(0,40)}</div>`).join(''); }
function goToChapter(i){ const chaps=books[currentBook].content.split('---CHAPTER---'); let before=chaps.slice(0,i).join('---CHAPTER---').length; currentPage=Math.floor(before/900); document.getElementById('chapterList').style.display='none'; showPage(); }
function closeReader(){ document.getElementById('kindle').classList.remove('show'); renderLibrary(); }

// ===== ADMIN =====
function loginAdmin(){ if(currentUser && currentUser.email===ADMIN_EMAIL){ isAdmin=true; document.getElementById('adminLogin').style.display='none'; document.getElementById('adminPanel').style.display='block'; const b=getBank(); document.getElementById('siteNameInput').value=settings.name||"🌙 Nightly Reads"; document.getElementById('siteTagInput').value=settings.tag||"DARK ACADEMIA • KINDLE STYLE"; document.getElementById('igInput').value=settings.ig||INSTAGRAM_URL; document.getElementById('bankNameInput').value=b.name; document.getElementById('bankHolderInput').value=b.holder; document.getElementById('bankAccInput').value=b.acc; document.getElementById('bankBranchInput').value=b.branch; document.getElementById('bankTypeInput').value=b.type; document.getElementById('bankRefInput').value=b.ref; document.getElementById('bankCashInput').value=b.cash; document.getElementById('bankContactInput').value=b.contact; document.getElementById('paypalInput').value=settings.paypal||"https://paypal.me/cassy0602"; renderAdmin(); } else { alert('Log in with your admin email first (top-right 👤 Log in).'); openAuthModal(); } }
function logoutAdmin(){ isAdmin=false; document.getElementById('adminLogin').style.display='block'; document.getElementById('adminPanel').style.display='none'; }
function showAdminTab(t){ ['add','manage','payments','settings'].forEach(x=>{ document.getElementById('aPanel'+x.charAt(0).toUpperCase()+x.slice(1)).style.display=x===t?'block':'none'; document.getElementById('aTab'+x.charAt(0).toUpperCase()+x.slice(1)).classList.toggle('active',x===t); }); if(t==='manage') renderManage(); if(t==='payments') renderPayments(); }
function renderAdmin(){ document.getElementById('statBooks').innerText=books.length; document.getElementById('statFree').innerText=books.filter(b=>!b.price).length; document.getElementById('statPaid').innerText=books.filter(b=>b.price>0).length; document.getElementById('statPending').innerText=payments.filter(p=>p.status==='pending').length; document.getElementById('statApproved').innerText=payments.filter(p=>p.status==='approved').length; renderManage(); renderPayments(); }
function renderPayments(){ const list=document.getElementById('paymentsList'); if(!list) return; list.innerHTML=payments.map((p,i)=>`<div class="pending-card"><b>${p.label}</b> — ${p.amount} ${p.currency}<br><span style="color:var(--muted);font-size:12px">${p.name} • ${p.contact||'no contact'} • Ref: ${p.ref} • ${p.method} • ${p.date}</span><br><span class="${p.status==='pending'?'badge-pending':'badge-paid'}">${p.status}</span>${p.proof?`<img src="${p.proof}">`:''}<div style="display:flex;gap:8px;margin-top:10px">${p.status==='pending'?`<button class="success" style="flex:1" onclick="approvePayment(${i})">✅ Approve & Unlock</button>`:''}<button class="danger" style="flex:1" onclick="rejectPayment(${i})">${p.status==='pending'?'❌ Reject':'🗑 Delete'}</button></div></div>`).join('')||'<p style="color:var(--muted)">No payments yet.</p>'; }
async function approvePayment(i){ const p=payments[i]; if(!p) return; await supabaseClient.from('payments').update({status:'approved'}).eq('id',p.id); await loadFromSupabase(); alert('✅ Approved! "'+p.label+'" for '+p.name); }
async function rejectPayment(i){ if(confirm('Reject / delete this payment?')){ await supabaseClient.from('payments').delete().eq('id',payments[i].id); await loadFromSupabase(); } }
function renderManage(){ const q=(document.getElementById('searchManage')?.value||'').toLowerCase(); const list=document.getElementById('manageList'); list.innerHTML=books.map((b,i)=>({b,i})).filter(({b})=>!q||(b.title+b.author).toLowerCase().includes(q)).map(({b,i})=>`<div class="book-row">${coverHTML(b,'cover-mini')}<div style="flex:1;min-width:0"><b>${b.title}</b><br><span style="color:var(--muted);font-size:12px">${b.author} • $${b.price} USD • ${formatPrice(b.price)} • ${b.content.length} chars ${b.cover?'• 🖼️ Has Cover':''}</span><br><span style="background:#3a2f1e;color:var(--gold2);padding:3px 8px;border-radius:999px;font-size:11px">${b.price==0?'FREE':'🔒 EFT / PayPal Required'}</span></div><div style="display:flex;flex-direction:column;gap:6px"><button class="success" onclick="editBook(${i})">✏️ Edit</button><button class="danger" onclick="deleteBook(${i})">🗑 Delete</button></div></div>`).join('')||'<p style="color:var(--muted)">No books yet.</p>'; }
function updateCoverPreview(){ const url=document.getElementById('bCover').value.trim(); const box=document.getElementById('coverPreview'); if(url) box.innerHTML=`<img src="${url}">`; else box.innerHTML='Cover preview will show here'; }
async function uploadCover(e){ const f=e.target.files[0]; if(!f) return; const path=`cover-${Date.now()}-${f.name}`; const { error } = await supabaseClient.storage.from('covers').upload(path, f); if(error) return alert(error.message); const url=supabaseClient.storage.from('covers').getPublicUrl(path).data.publicUrl; document.getElementById('bCover').value=url; document.getElementById('coverPreview').innerHTML=`<img src="${url}">`; }
function removeCover(){ document.getElementById('bCover').value=''; document.getElementById('bCoverFile').value=''; document.getElementById('coverPreview').innerHTML='Cover preview will show here'; }
async function saveBook(){ const title=document.getElementById('bTitle').value.trim(); const content=document.getElementById('bContent').value.trim(); if(!title||!content) return alert('Need Title + Content'); const data={title,author:document.getElementById('bAuthor').value||'Anonymous',price:parseFloat(document.getElementById('bPrice').value||0),description:document.getElementById('bDesc').value||'New arrival.',color:document.getElementById('bColor').value||'#2a2012',cover:document.getElementById('bCover').value.trim(),content}; const idx=parseInt(document.getElementById('editIndex').value); if(idx>=0){ await supabaseClient.from('books').update(data).eq('id',books[idx].id); alert('✅ Updated!'); } else { await supabaseClient.from('books').insert(data); alert('✅ Published!'); } await loadFromSupabase(); clearForm(); showAdminTab('manage'); }
function editBook(i){ const b=books[i]; showAdminTab('add'); document.getElementById('editIndex').value=i; document.getElementById('formTitle').innerText='✏️ Editing: '+b.title; document.getElementById('saveBtnText').innerText='Update Book'; document.getElementById('bTitle').value=b.title; document.getElementById('bAuthor').value=b.author; document.getElementById('bPrice').value=b.price; document.getElementById('bColor').value=b.color; document.getElementById('bDesc').value=b.desc; document.getElementById('bContent').value=b.content; document.getElementById('bCover').value=b.cover||''; updateCoverPreview(); window.scrollTo({top:0}); }
async function deleteBook(i){ if(confirm('Delete "'+books[i].title+'" forever?')){ await supabaseClient.from('books').delete().eq('id',books[i].id); await loadFromSupabase(); } }
function clearForm(){ document.getElementById('editIndex').value=-1; document.getElementById('formTitle').innerText='➕ Add New Book'; document.getElementById('saveBtnText').innerText='Publish Book'; ['bTitle','bAuthor','bPrice','bColor','bDesc','bContent','bCover'].forEach(id=>document.getElementById(id).value=''); document.getElementById('bCoverFile').value=''; document.getElementById('previewBox').style.display='none'; document.getElementById('coverPreview').innerHTML='Cover preview will show here'; }
function previewBook(){ const box=document.getElementById('previewBox'); box.style.display='block'; const cover=document.getElementById('bCover').value; box.innerHTML=`${cover?`<img src="${cover}" style="width:100%;height:180px;object-fit:cover;border-radius:8px">`:''}<b>${document.getElementById('bTitle').value||'Untitled'}</b><br><i>by ${document.getElementById('bAuthor').value||'Anonymous'}</i><hr>${(document.getElementById('bContent').value||'').slice(0,600)}<br><br><b>--- 🔒 LOCKED AFTER PAYMENT ---</b>`; }
async function saveSettings(){ settings.name=document.getElementById('siteNameInput').value; settings.tag=document.getElementById('siteTagInput').value; settings.ig=document.getElementById('igInput').value; settings.bankName=document.getElementById('bankNameInput').value; settings.bankHolder=document.getElementById('bankHolderInput').value; settings.bankAcc=document.getElementById('bankAccInput').value; settings.bankBranch=document.getElementById('bankBranchInput').value; settings.bankType=document.getElementById('bankTypeInput').value; settings.bankRef=document.getElementById('bankRefInput').value; settings.bankCash=document.getElementById('bankCashInput').value; settings.bankContact=document.getElementById('bankContactInput').value; settings.paypal=document.getElementById('paypalInput').value; await supabaseClient.from('settings').upsert({id:1, data: settings}); alert('✅ Settings + Bank Details saved to Supabase!'); }
function exportData(){ const blob=new Blob([JSON.stringify({books,settings,payments},null,2)],{type:'application/json'}); const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='nightly-reads-backup.json'; a.click(); }
function importData(e){ const f=e.target.files[0]; const r=new FileReader(); r.onload=()=>{ try{ const d=JSON.parse(r.result); books=d.books||books; settings=d.settings||settings; payments=d.payments||payments; save(); renderAdmin(); alert('✅ Restored!'); }catch{ alert('Invalid file'); } }; r.readAsText(f); }

initCurrencySelect(); refreshPrices(); initAuth(); initPasswordRecovery(); loadFromSupabase();
</script>
</body>
</html>