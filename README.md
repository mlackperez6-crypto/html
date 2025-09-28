# html<!doctype html>
<html lang="sw">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mikoa ya Tanzania - Onyesha kwa Linki</title>
  <style>
    body{font-family:system-ui,Segoe UI,Roboto,Helvetica,Arial;max-width:900px;margin:30px auto;padding:0 16px;color:#111}
    header{display:flex;gap:10px;align-items:center}
    button{padding:10px 14px;border-radius:8px;border:1px solid #ccc;background:#f7f7f7;cursor:pointer}
    input.search{flex:1;padding:10px;border-radius:8px;border:1px solid #ccc}
    ul{list-style:none;padding:0;margin-top:16px}
    li{padding:8px 10px;border-bottom:1px solid #eee}
    .hidden{display:none}
    .count{color:#666;font-size:0.95rem;margin-left:6px}
  </style>
</head>
<body>
  <header>
    <h1 style="margin:0;font-size:1.25rem">Mikoa ya Tanzania</h1>
    <span class="count" id="count"></span>
  </header>

  <p>Bonyeza button hapa chini au tumia utafutaji kuonyesha mkoa unayotaka:</p>

  <div style="display:flex;gap:10px;margin-bottom:12px">
    <button id="showAll">Onyesha Mikoa Yote</button>
    <button id="hideAll">Ficha</button>
    <input id="search" class="search" placeholder="Tafuta mkoa (mf. Mwanza, Dar es Salaam)..." />
  </div>

  <ul id="regionsList" class="hidden" aria-live="polite"></ul>

<script>
const regions = [
  "Arusha","Dar es Salaam","Dodoma","Geita","Iringa","Kagera","Katavi",
  "Kigoma","Kilimanjaro","Lindi","Manyara","Mara","Mbeya","Mjini Magharibi",
  "Morogoro","Mtwara","Mwanza","Njombe","Pemba North","Pemba South",
  "Pwani","Rukwa","Ruvuma","Shinyanga","Simiyu","Singida","Tabora",
  "Tanga","Unguja North","Unguja South","Songwe"
];
// NOTE: list imeundwa kulingana na orodha ya mikoa (31). Source: Wikipedia. :contentReference[oaicite:1]{index=1}

const listEl = document.getElementById('regionsList');
const showBtn = document.getElementById('showAll');
const hideBtn = document.getElementById('hideAll');
const search = document.getElementById('search');
const count = document.getElementById('count');

function render(filtered){
  listEl.innerHTML = '';
  if(filtered.length === 0){
    listEl.innerHTML = '<li><em>Hakuna mkoa unaolingana.</em></li>';
  } else {
    filtered.forEach(r=>{
      const li = document.createElement('li');
      // Link behavior: unaweza kubadilisha href au kuonyesha maelezo zaidi
      li.innerHTML = `<a href="#${r.replace(/\s+/g,'')}" style="text-decoration:none;color:inherit">${r}</a>`;
      listEl.appendChild(li);
    });
  }
  count.textContent = `${filtered.length} mkoa`;
}

showBtn.addEventListener('click', ()=>{
  render(regions);
  listEl.classList.remove('hidden');
  // scroll to list smoothly
  listEl.scrollIntoView({behavior:'smooth', block:'start'});
});

hideBtn.addEventListener('click', ()=>{
  listEl.classList.add('hidden');
});

search.addEventListener('input', (e)=>{
  const q = e.target.value.trim().toLowerCase();
  const filtered = regions.filter(r => r.toLowerCase().includes(q));
  render(filtered);
  listEl.classList.remove('hidden');
});
</script>
</body>
</html>
