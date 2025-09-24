<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>OrganicDesh — খেত থেকে আপনার থালি পর্যন্ত</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* small custom styles */
    .star { color: #f59e0b; }
    .card-shadow { box-shadow: 0 6px 18px rgba(15,23,42,0.06); }
  </style>
</head>
<body class="bg-gradient-to-b from-white to-green-50 min-h-screen text-gray-800">

  <!-- Header -->
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-green-600 rounded-full flex items-center justify-center text-white font-bold">OD</div>
        <div>
          <div class="font-bold">OrganicDesh</div>
          <div class="text-xs text-gray-500">Fresh from Farm to Table</div>
        </div>
      </div>
      <nav class="hidden md:flex gap-4 items-center text-sm text-gray-600">
        <a href="#packages" class="hover:text-green-700">Packages</a>
        <a href="#how" class="hover:text-green-700">How it works</a>
        <a href="#reviews" class="hover:text-green-700">Reviews</a>
        <a href="#contact" class="hover:text-green-700">Contact</a>
        <button id="loginBtn" class="bg-green-600 text-white px-3 py-1 rounded">Login</button>
      </nav>
      <button class="md:hidden" id="mobile-toggle">☰</button>
    </div>
    <!-- mobile nav -->
    <div id="mobileNav" class="hidden bg-white border-t">
      <div class="px-4 py-3 flex flex-col gap-2">
        <a href="#packages" class="text-gray-600">Packages</a>
        <a href="#how" class="text-gray-600">How it works</a>
        <a href="#reviews" class="text-gray-600">Reviews</a>
        <a href="#contact" class="text-gray-600">Contact</a>
      </div>
    </div>
  </header>

  <!-- Main -->
  <main class="max-w-6xl mx-auto p-4">

    <!-- Hero -->
    <section class="bg-white rounded-xl p-6 shadow flex flex-col md:flex-row items-center gap-6 mt-6">
      <div class="flex-1">
        <h1 class="text-3xl md:text-4xl font-extrabold">OrganicDesh — খেত থেকে আপনার থালি পর্যন্ত</h1>
        <p class="mt-3 text-gray-600">নিরাপদ, সনাক্তযোগ্য ও নিয়মিত অর্গানিক সবজি ডেলিভারি। প্রথম ২০০ পরিবারের জন্য বিশেষ ছাড়।</p>
        <div class="mt-4 flex gap-3">
          <a href="#packages" class="bg-green-600 text-white px-4 py-2 rounded">Order Now</a>
          <a href="#how" class="text-green-600 px-4 py-2 border border-green-600 rounded">Learn More</a>
        </div>
      </div>
      <div class="w-72 hidden md:block">
        <img src="https://images.unsplash.com/photo-1542838132-92c53300491e?w=700&q=80&auto=format&fit=crop" alt="basket" class="rounded shadow" />
      </div>
    </section>

    <!-- Packages + Subscribe form -->
    <section id="packages" class="mt-8 grid gap-6 md:grid-cols-2">
      <div class="bg-white rounded-xl p-6 shadow card-shadow">
        <h3 class="text-2xl font-semibold mb-3">আমাদের প্যাকেজ</h3>
        <p class="text-sm text-gray-600 mb-4">আপনার জীবন সহজ করার জন্য তিনটি প্যাকেজ। সাবস্ক্রাইব করে অর্ডার নিশ্চিত করুন।</p>

        <div class="grid gap-4 md:grid-cols-3">
          <div class="border rounded-lg p-4">
            <div class="text-lg font-semibold">Regular Delivery</div>
            <div class="text-green-600 font-bold mt-2">Tk. 120/day</div>
            <ul class="mt-3 text-sm text-gray-600 space-y-1">
              <li>• অর্ডার অনুযায়ী ডেলিভারি</li>
              <li>• কাস্টমাইজেবল</li>
            </ul>
            <div class="mt-3">
              <button data-plan="regular" class="choosePlan w-full bg-green-600 text-white py-2 rounded">Choose</button>
            </div>
          </div>

          <div class="border rounded-lg p-4">
            <div class="text-lg font-semibold">Weekly Package</div>
            <div class="text-green-600 font-bold mt-2">Tk. 700/week</div>
            <ul class="mt-3 text-sm text-gray-600 space-y-1">
              <li>• সাপ্তাহিক প্যাক</li>
              <li>• ব্যালান্সড সবজি</li>
            </ul>
            <div class="mt-3">
              <button data-plan="weekly" class="choosePlan w-full bg-green-600 text-white py-2 rounded">Choose</button>
            </div>
          </div>

          <div class="border rounded-lg p-4">
            <div class="text-lg font-semibold">Monthly Package</div>
            <div class="text-green-600 font-bold mt-2">Tk. 2700/month</div>
            <ul class="mt-3 text-sm text-gray-600 space-y-1">
              <li>• মাসিক সাবস্ক্রিপশন</li>
              <li>• অর্থ সাশ্রয়</li>
            </ul>
            <div class="mt-3">
              <button data-plan="monthly" class="choosePlan w-full bg-green-600 text-white py-2 rounded">Choose</button>
            </div>
          </div>
        </div>

        <hr class="my-6" />

        <!-- Subscribe form -->
        <div>
          <h4 class="font-medium">তাত্ক্ষণিক সাবস্ক্রাইব</h4>
          <form id="subscribeForm" class="mt-3 space-y-3">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-2">
              <input id="name" required class="border p-2 rounded" placeholder="নাম" />
              <input id="phone" required class="border p-2 rounded" placeholder="ফোন" />
            </div>
            <input id="email" class="border p-2 rounded w-full" placeholder="ইমেইল (ঐচ্ছিক)" />
            <input id="address" class="border p-2 rounded w-full" placeholder="ডেলিভারি ঠিকানা" />
            <div class="flex gap-2">
              <input id="ref" class="border p-2 rounded flex-1" placeholder="Referral code (optional)" />
              <button type="submit" class="bg-green-600 text-white px-4 py-2 rounded">Subscribe</button>
            </div>
          </form>
          <div id="msg" class="mt-3"></div>
        </div>

      </div>

      <!-- Right column: Referral + Customers + Reviews -->
      <div class="bg-white rounded-xl p-6 shadow card-shadow flex flex-col gap-4">
        <div>
          <h4 class="text-xl font-semibold">Referral System</h4>
          <p class="text-sm text-gray-600">আপনার রেফারেল কোড শেয়ার করে ক্রেডিট পান।</p>
          <div class="mt-3 p-3 bg-gray-50 rounded border">
            <div class="text-sm">Your referral code:</div>
            <div id="refCode" class="font-medium mt-1">—</div>
            <div class="text-xs text-gray-500 mt-1">Share this link to earn credit</div>
            <div class="mt-2 flex gap-2">
              <input id="refLink" class="border p-2 rounded flex-1 text-sm" readonly />
              <button id="copyRef" class="bg-green-600 text-white px-3 py-1 rounded">Copy</button>
            </div>
            <div class="text-xs text-gray-500 mt-2">Reward: Tk.100 credit when referred user completes first paid order.</div>
          </div>
        </div>

        <div>
          <h4 class="text-xl font-semibold">Customer Datastore (Mock)</h4>
          <div class="text-sm text-gray-600">মোট গ্রাহক: <span id="customerCount">0</span></div>
          <div id="customerList" class="mt-3 max-h-40 overflow-auto border rounded p-2 bg-gray-50"></div>
        </div>

        <div id="reviews" class="">
          <h4 class="text-xl font-semibold">Customer Reviews</h4>
          <div id="reviewArea" class="mt-3 space-y-4">
            <!-- JS injects current review -->
          </div>

          <div class="mt-4">
            <h5 class="font-medium">Add Review</h5>
            <form id="reviewForm" class="mt-2 space-y-2">
              <div class="flex gap-2">
                <input id="rname" class="border p-2 rounded flex-1" placeholder="Name (optional)" />
                <select id="rrating" class="border p-2 rounded w-28">
                  <option value="5">5★</option>
                  <option value="4">4★</option>
                  <option value="3">3★</option>
                  <option value="2">2★</option>
                  <option value="1">1★</option>
                </select>
              </div>
              <textarea id="rtext" class="border p-2 rounded w-full" placeholder="Write your review"></textarea>
              <button type="submit" class="bg-green-600 text-white px-3 py-1 rounded">Submit Review</button>
            </form>
          </div>
        </div>

      </div>
    </section>

    <!-- How it works -->
    <section id="how" class="mt-8 bg-white rounded-xl p-6 shadow card-shadow">
      <h3 class="text-2xl font-semibold mb-3">কিভাবে কাজ করে</h3>
      <div class="grid md:grid-cols-3 gap-4">
        <div class="p-4 bg-gray-50 rounded">
          <div class="font-semibold">1. চুক্তিবদ্ধ কৃষক</div>
          <div class="text-sm text-gray-600 mt-2">স্থানীয় অর্গানিক কৃষকের কাছ থেকে সরাসরি সংগ্রহ।</div>
        </div>
        <div class="p-4 bg-gray-50 rounded">
          <div class="font-semibold">2. প্যাক & কোয়ালিটি</div>
          <div class="text-sm text-gray-600 mt-2">প্রতিটি প্যাকে কোয়ালিটি চেক এবং স্যানিটাইজেশন।</div>
        </div>
        <div class="p-4 bg-gray-50 rounded">
          <div class="font-semibold">3. ডোরস্টেপ ডেলিভারি</div>
          <div class="text-sm text-gray-600 mt-2">নির্ধারিত সময়ে আপনার বাড়িতে ডেলিভারি।</div>
        </div>
      </div>
    </section>

    <!-- Footer / Contact -->
    <section id="contact" class="mt-8 mb-10">
      <div class="bg-white rounded-xl p-6 shadow card-shadow">
        <h3 class="text-2xl font-semibold mb-3">Contact</h3>
        <p class="text-sm text-gray-600">Contact: 01XXXXXXXXX | hello@organicdesh.com</p>
        <p class="text-sm text-gray-600 mt-2">Address: Dhaka, Bangladesh</p>
      </div>
    </section>

  </main>

  <footer class="bg-white border-t">
    <div class="max-w-6xl mx-auto p-6 text-sm text-gray-600 flex justify-between">
      <div>© <span id="curYear"></span> OrganicDesh — All rights reserved</div>
      <div>Made with ♥ for healthy homes</div>
    </div>
  </footer>

  <!-- JS: Interactivity & localStorage mock -->
  <script>
    // Utilities
    function el(id){return document.getElementById(id)}
    function qAll(sel){return document.querySelectorAll(sel)}

    // Mobile nav
    el('mobile-toggle').addEventListener('click', ()=> {
      const m = el('mobileNav'); m.classList.toggle('hidden');
    });

    // year
    el('curYear').innerText = new Date().getFullYear();

    // Data keys
    const CUSTOMER_KEY = 'od_customers_v1';
    const REVIEW_KEY = 'od_reviews_v1';

    // Load or init
    let customers = JSON.parse(localStorage.getItem(CUSTOMER_KEY) || '[]');
    let reviews = JSON.parse(localStorage.getItem(REVIEW_KEY) || '[]');

    // If no sample reviews, add some
    if (!reviews.length) {
      reviews = [
        {id: Date.now()-3000, name: 'Ayesha', rating:5, text:'সবজি খুবই তাজা। ডেলিভারি টাইমিংও ভালো।', date: new Date().toISOString()},
        {id: Date.now()-2000, name: 'Rafiq', rating:4, text:'লাইফ অনেক সহজ হয়েছে—সাবস্ক্রিপশন বেশ ভালো।', date: new Date().toISOString()},
        {id: Date.now()-1000, name: 'Mina', rating:5, text:'সরাসরি কৃষকের কাছ থেকে আসছে, গুণমান দুর্দান্ত।', date: new Date().toISOString()}
      ];
      localStorage.setItem(REVIEW_KEY, JSON.stringify(reviews));
    }

    // UI elements
    const refCodeEl = el('refCode');
    const refLinkEl = el('refLink');
    const copyRefBtn = el('copyRef');
    const customerCountEl = el('customerCount');
    const customerListEl = el('customerList');
    const reviewArea = el('reviewArea');

    // Generate a referral code for this browser/session (this emulates "your code")
    let myCode = localStorage.getItem('od_my_ref') || null;
    if (!myCode) {
      myCode = 'OD-' + Math.random().toString(36).slice(2,7).toUpperCase();
      localStorage.setItem('od_my_ref', myCode);
    }
    refCodeEl.innerText = myCode;
    refLinkEl.value = location.origin + location.pathname + '?ref=' + myCode;

    copyRefBtn.addEventListener('click', ()=> {
      refLinkEl.select(); refLinkEl.setSelectionRange(0, 99999);
      navigator.clipboard.writeText(refLinkEl.value).then(()=> {
        alert('Referral link copied to clipboard');
      });
    });

    // Render customer list
    function renderCustomers(){
      customerCountEl.innerText = customers.length;
      customerListEl.innerHTML = '';
      if (!customers.length) {
        customerListEl.innerHTML = '<div class="text-gray-500">কোনো গ্রাহক নেই</div>';
        return;
      }
      customers.forEach(c=> {
        const div = document.createElement('div');
        div.className = 'p-2 border-b last:border-b-0';
        div.innerHTML = `<div class="text-sm font-medium">${escapeHtml(c.name)} <span class="text-xs text-gray-500">(${escapeHtml(c.phone)})</span></div>
          <div class="text-xs text-gray-500">Code: ${escapeHtml(c.referral_code)} ${c.referred_by ? `(referred by ${escapeHtml(c.referred_by)})` : ''}</div>`;
        customerListEl.appendChild(div);
      });
    }

    // Escape helper
    function escapeHtml(s=''){ return String(s).replace(/[&<>"']/g, function(m){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]}); }

    // Subscribe form
    const subscribeForm = el('subscribeForm');
    let selectedPlan = 'weekly'; // default
    qAll('.choosePlan').forEach(btn => {
      btn.addEventListener('click', (e)=> {
        selectedPlan = e.target.dataset.plan;
        // highlight selection (visual)
        qAll('.choosePlan').forEach(b=> b.innerText = 'Choose');
        e.target.innerText = 'Selected ✓';
      });
    });

    subscribeForm.addEventListener('submit', (ev) => {
      ev.preventDefault();
      const name = el('name').value.trim();
      const phone = el('phone').value.trim();
      const email = el('email').value.trim();
      const address = el('address').value.trim();
      const referred_by = el('ref').value.trim() || null;

      if (!name || !phone) { showMsg('name and phone required', 'error'); return; }

      const referral_code = (name.replace(/[^a-zA-Z]/g,'').slice(0,4).toUpperCase() || 'OD') + '-' + Math.random().toString(36).slice(2,6).toUpperCase();
      const newCustomer = {
        id: Date.now(),
        name, phone, email, address,
        created_at: new Date().toISOString(),
        referral_code, referred_by
      };
      customers.unshift(newCustomer);
      localStorage.setItem(CUSTOMER_KEY, JSON.stringify(customers));

      // TODO: Create subscription object & call backend in real app
      showMsg(`স্বাগতম ${name}! আপনার রেফারেল কোড: ${referral_code}`, 'success');

      // update ref display to newest user (demo)
      renderCustomers();
      // Reset form
      subscribeForm.reset();
      // If user was referred, optionally credit referrer in real app
    });

    function showMsg(txt, type='success'){
      const msg = el('msg');
      msg.innerHTML = `<div class="${type==='success' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'} p-3 rounded">${escapeHtml(txt)}</div>`;
      setTimeout(()=> msg.innerHTML='', 6000);
    }

    // Reviews: simple carousel
    let reviewIdx = 0;
    function renderReview(){
      if (!reviews.length) { reviewArea.innerHTML = '<div class="text-gray-500">No reviews yet</div>'; return; }
      const r = reviews[reviewIdx];
      reviewArea.innerHTML = `
        <div class="p-4 border rounded bg-white">
          <div class="text-sm text-gray-600">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
          <div class="mt-2 font-medium">${escapeHtml(r.name)}</div>
          <div class="text-sm text-gray-700 mt-1">${escapeHtml(r.text)}</div>
          <div class="text-xs text-gray-400 mt-2">${new Date(r.date).toLocaleDateString()}</div>
        </div>
        <div class="flex gap-2 justify-center mt-2">
          <button id="prevRev" class="px-3 py-1 bg-gray-200 rounded">Prev</button>
          <button id="nextRev" class="px-3 py-1 bg-gray-200 rounded">Next</button>
        </div>
      `;
      el('prevRev').addEventListener('click', ()=> { reviewIdx = (reviewIdx-1+reviews.length)%reviews.length; renderReview(); });
      el('nextRev').addEventListener('click', ()=> { reviewIdx = (reviewIdx+1)%reviews.length; renderReview(); });
    }

    // auto rotate
    setInterval(()=> { reviewIdx = (reviewIdx+1)%reviews.length; renderReview(); }, 5000);

    // review submit
    el('reviewForm').addEventListener('submit', (ev)=> {
      ev.preventDefault();
      const name = el('rname').value.trim() || 'Guest';
      const rating = parseInt(el('rrating').value);
      const text = el('rtext').value.trim();
      if (!text) { alert('Write a review'); return; }
      const rev = { id: Date.now(), name, rating, text, date: new Date().toISOString() };
      reviews.unshift(rev);
      localStorage.setItem(REVIEW_KEY, JSON.stringify(reviews));
      el('rtext').value = ''; el('rname').value = '';
      reviewIdx = 0; renderReview();
      alert('Thank you for your review!');
    });

    // render initial UI
    function init(){
      renderCustomers();
      renderReview();
    }
    init();

    // small helper: read ?ref= from URL to pre-fill referral field
    (function handleQueryRef(){
      try {
        const url = new URL(location.href);
        const ref = url.searchParams.get('ref');
        if (ref) el('ref').value = ref;
      } catch(e){}
    })();

    // copy referral link on double click of refLink input
    el('refLink').addEventListener('dblclick', ()=> {
      navigator.clipboard.writeText(el('refLink').value);
      alert('Referral link copied');
    });

    // simple protection: disable form autocomplete for demo
    subscribeForm.setAttribute('autocomplete','off');

  </script>
</body>
</html>
# organic
