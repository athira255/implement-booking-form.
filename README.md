.<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><title>AC service booking</title><meta name="claude:search" content="A practice AC service booking site with fictional data, with overview, service catalog, schedule, validation and docs tabs. Search services, filter them and add simulated bookings."><style>
:root{--bg:#f8fafc;--card:#fff;--ink:#0f172a;--mu:#5b667a;--ac:#1746d1;--on:#fff;--ln:#e2e8f0;color-scheme:light dark}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0b1120;--card:#131c2e;--ink:#eef2f8;--mu:#a3b1c6;--ac:#8fb0ff;--on:#0b1120;--ln:#27344d}}
:root[data-theme=dark]{--bg:#0b1120;--card:#131c2e;--ink:#eef2f8;--mu:#a3b1c6;--ac:#8fb0ff;--on:#0b1120;--ln:#27344d;color-scheme:dark}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 system-ui,sans-serif}a{color:var(--ac);text-decoration:none}:focus-visible{outline:3px solid var(--ac)}
nav{position:sticky;top:env(safe-area-inset-top,0px);background:var(--card);border-bottom:1px solid var(--ln);display:flex;gap:1.1rem;align-items:center;padding:0 1rem;overflow-x:auto;white-space:nowrap;z-index:2}
nav a{color:var(--mu);padding:1rem 0;border-bottom:2px solid transparent}nav b{margin-right:auto}nav a[aria-current]{color:var(--ac);border-color:var(--ac)}
main{max-width:64rem;margin:auto;padding:1.5rem 1rem}h1{font-size:clamp(1.8rem,6vw,2.8rem);line-height:1.1;letter-spacing:-.02em;margin:.3rem 0 .8rem}h2{font-size:1.25rem;margin:2rem 0 .7rem}h3{margin:.2rem 0;font-size:1.05rem}small,.mu{color:var(--mu)}
.hero,.grid{display:grid;gap:1rem;grid-template-columns:repeat(auto-fit,minmax(min(17rem,100%),1fr));align-items:start}.hero{align-items:center}.hero svg{width:100%;border-radius:14px}
.card{background:var(--card);border:1px solid var(--ln);border-radius:12px;padding:1rem}.stat b{display:block;font-size:1.8rem}
.btn{display:inline-block;background:var(--ac);color:var(--on);border:1px solid var(--ac);border-radius:8px;padding:.6rem 1rem;font:inherit;cursor:pointer}.alt{background:var(--card);color:var(--ink);border-color:var(--ln)}
input,select{font:inherit;width:100%;padding:.65rem;border:1px solid var(--ln);border-radius:8px;background:var(--card);color:var(--ink)}
.wide{overflow-x:auto}textarea{font:inherit;width:100%;padding:.65rem;border:1px solid var(--ln);border-radius:8px;background:var(--card);color:var(--ink)}label{display:block;margin:.8rem 0}label input:not([type=checkbox]),label select{display:block}input[type=checkbox]{width:auto}[aria-invalid=true]{border-color:var(--bad)}.err{display:block;color:var(--bad)}#sum:not(:empty){border:2px solid var(--bad);border-radius:10px;padding:1rem}#sum button{background:none;border:0;padding:0;color:var(--bad);text-decoration:underline;font:inherit;cursor:pointer}:root{--bad:#c81e1e}:root[data-theme=dark]{--bad:#ff8a8a}@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bad:#ff8a8a}}table{border-collapse:collapse;width:100%;background:var(--card)}td,th{border:1px solid var(--ln);padding:.5rem;text-align:left}</style></head><body><nav><b>CoolSlot</b><a href="#overview">Overview</a><a href="#services">Services</a><a href="#schedule">Schedule</a><a href="#validation">Validation</a><a href="#docs">Docs</a><a href="#book">Book Service</a></nav><main id="app"></main><script>window.SERVICES=[
 {
  "service_id": "SERVICE-0001",
  "name": "Sample A",
  "duration_min": 84,
  "price": 306,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0002",
  "name": "Sample B",
  "duration_min": 16,
  "price": 374,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0003",
  "name": "Sample C",
  "duration_min": 19,
  "price": 375,
  "available_slot": "09:00"
 },
 {
  "service_id": "SERVICE-0004",
  "name": "Sample B",
  "duration_min": 73,
  "price": 117,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0005",
  "name": "Sample C",
  "duration_min": 29,
  "price": 290,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0006",
  "name": "Sample C",
  "duration_min": 51,
  "price": 125,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0007",
  "name": "Sample C",
  "duration_min": 78,
  "price": 321,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0008",
  "name": "Sample C",
  "duration_min": 61,
  "price": 246,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0009",
  "name": "Sample A",
  "duration_min": 81,
  "price": 101,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0010",
  "name": "Sample B",
  "duration_min": 54,
  "price": 185,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0011",
  "name": "Sample C",
  "duration_min": 22,
  "price": 166,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0012",
  "name": "Sample C",
  "duration_min": 24,
  "price": 400,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0013",
  "name": "Sample C",
  "duration_min": 85,
  "price": 433,
  "available_slot": "09:00"
 },
 {
  "service_id": "SERVICE-0014",
  "name": "Sample B",
  "duration_min": 73,
  "price": 132,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0015",
  "name": "Sample C",
  "duration_min": 65,
  "price": 233,
  "available_slot": "09:00"
 },
 {
  "service_id": "SERVICE-0016",
  "name": "Sample C",
  "duration_min": 41,
  "price": 122,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0017",
  "name": "Sample C",
  "duration_min": 74,
  "price": 138,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0018",
  "name": "Sample A",
  "duration_min": 18,
  "price": 401,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0019",
  "name": "Sample B",
  "duration_min": 66,
  "price": 81,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0020",
  "name": "Sample A",
  "duration_min": 58,
  "price": 174,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0021",
  "name": "Sample C",
  "duration_min": 70,
  "price": 342,
  "available_slot": "15:30"
 },
 {
  "service_id": "SERVICE-0022",
  "name": "Sample A",
  "duration_min": 33,
  "price": 380,
  "available_slot": "11:00"
 },
 {
  "service_id": "SERVICE-0023",
  "name": "Sample B",
  "duration_min": 25,
  "price": 281,
  "available_slot": "09:00"
 },
 {
  "service_id": "SERVICE-0024",
  "name": "Sample A",
  "duration_min": 45,
  "price": 207,
  "available_slot": "15:30"
 }
];
</script><script>(function(g){
function problems(r,seen){const p=[];
if(!/^SERVICE-\d{4}$/.test(r.service_id||''))p.push('invalid service_id');
else if(seen&&seen.has(r.service_id))p.push('duplicate service_id');
if(!String(r.name??'').trim())p.push('name missing');
if(!(Number.isFinite(r.duration_min)&&r.duration_min>0))p.push('duration_min must be above 0');
if(!(Number.isFinite(r.price)&&r.price>=0))p.push('price must be 0 or more');
if(!/^([01]\d|2[0-3]):[0-5]\d$/.test(r.available_slot||''))p.push('available_slot must be HH:MM');
return p}
function check(rows){const seen=new Set();return (Array.isArray(rows)?rows:[]).map(r=>{const p=problems(r,seen);seen.add(r.service_id);return{r,p}})}
g.check=check;if(typeof module!='undefined')module.exports={check}
})(typeof window!='undefined'?window:globalThis);
</script><script>
const $=s=>document.querySelector(s),R=window.SERVICES,good=check(R).filter(x=>!x.p.length).map(x=>x.r);
const AC={'Sample A':'AC general service','Sample B':'AC gas refill','Sample C':'AC installation'},names=Object.keys(AC),slots=['09:00','11:00','15:30'];
let saved=[];try{saved=JSON.parse(localStorage.getItem('bookings'))||[]}catch(e){}
const range=(a,k)=>Math.min(...a.map(r=>r[k]))+'–'+Math.max(...a.map(r=>r[k]));
const table=(h,rows)=>`<div class="wide"><table><tr>${h.map(x=>'<th>'+x+'</th>').join('')}</tr>${rows.map(r=>'<tr>'+r.map(x=>'<td>'+x+'</td>').join('')+'</tr>').join('')}</table></div>`;
const card=r=>`<article class="card"><small>${r.service_id} · Slot ${r.available_slot}</small><h3>${r.name}</h3><small>${AC[r.name]} (illustrative)</small><p>${r.duration_min} min · price ${r.price}</p><a class="btn alt" href="#${r.service_id}">View details &amp; book →</a></article>`;
const art='<svg viewBox="0 0 400 300" role="img" aria-label="Illustration of a room with an air conditioner"><rect width="400" height="300" fill="#e8dfd0"/><rect y="230" width="400" height="70" fill="#c9ad86"/><rect x="30" y="50" width="120" height="180" fill="#bfe3f5" stroke="#475569" stroke-width="6"/><path d="M90 50v180M30 140h120" stroke="#475569" stroke-width="4"/><rect x="190" y="55" width="170" height="55" rx="12" fill="#fff"/><path d="M205 95h140" stroke="#334155" stroke-width="6"/><path d="M225 122q12 14 0 30M275 122q12 14 0 30M325 122q12 14 0 30" stroke="#38a3d8" stroke-width="5" fill="none"/><rect x="230" y="185" width="135" height="70" rx="8" fill="#a47b50"/><path d="M175 205q-40-50 0-90q40 40 0 90" fill="#4d7c59"/><path d="M155 205h40l-6 45h-28z" fill="#9a5b3c"/></svg>';
const V={
overview:()=>`<div class="hero"><div><small>Simulated booking · synthetic practice data</small><h1>Cool, clear AC service booking.</h1><p class="mu">Browse ${good.length} practice records, try a booking and check the validation rules.</p><a class="btn" href="#services">Browse ${good.length} services →</a> <a class="btn alt" href="#validation">Run validation tests</a></div>${art}</div>
<div class="grid" style="margin-top:1.5rem">${[['Total services',good.length],['Service groups',3],['Daily time slots',3],['Price span (units)',range(good,'price')]].map(([a,b])=>`<div class="card stat"><small>${a}</small><b>${b}</b></div>`).join('')}</div>
<h2>Service categories</h2><div class="grid">${names.map(n=>{const a=good.filter(r=>r.name===n);return `<div class="card"><h3>${n}</h3><small>${AC[n]}</small><p>${a.length} services · ${range(a,'duration_min')} min · price ${range(a,'price')}</p></div>`}).join('')}</div>`,
services:()=>`<h1>Service catalog</h1><div class="grid"><input id="q" aria-label="Search" placeholder="Search ID or name"><select id="n" aria-label="Group"><option value="">All groups</option>${names.map(n=>`<option>${n}</option>`).join('')}</select><select id="s" aria-label="Time"><option value="">All time slots</option>${slots.map(n=>`<option>${n}</option>`).join('')}</select><select id="o" aria-label="Sort"><option value="service_id">Sort: Service ID</option><option value="price">Sort: price</option><option value="duration_min">Sort: duration</option></select><select id="v" aria-label="View"><option>Grid</option><option>Table</option></select></div><p id="c" role="status"></p><div id="out"></div>`,
schedule:()=>`<h1>Schedule &amp; bookings</h1><h2>My simulated bookings (${saved.length})</h2><div class="card">${saved.length?saved.map(b=>`<p>${b.id} · ${b.date} · ${b.slot}</p>`).join('')+'<button class="btn alt" id="clear">Clear bookings</button>':'No simulated bookings yet.'}<p><small>Kept in this browser only. Nothing is sent.</small></p></div><h2>Availability by time</h2><div class="grid">${slots.map(s=>{const a=good.filter(r=>r.available_slot===s);return `<div class="card"><h3>${s}</h3><small>${a.length} services</small>${a.map(r=>`<p><a href="#${r.service_id}">${r.name} · ${r.service_id}</a></p>`).join('')}</div>`}).join('')}</div>`,
validation:()=>{const x=R[0],bad=a=>check(a).filter(y=>y.p.length).length;const T=[['T01 All supplied records',0,bad(R)],['T02 Empty input',0,check([]).length],['T03 Duration -5',1,bad([{...x,duration_min:-5}])],['T04 Duplicate ID',1,bad([x,x])],['T05 Time 25:00',1,bad([{...x,available_slot:'25:00'}])]];return '<h1>Validation</h1><p class="mu">These checks run now, in your browser. T02 counts rows returned; the others count invalid records.</p>'+table(['Case','Expected','Observed','Result'],T.map(t=>[...t,t[1]===t[2]?'PASS':'FAIL']))},
docs:()=>'<h1>Workflow &amp; assumptions</h1><div class="grid">'+[['01 Input','24 synthetic records from the supplied mock data'],['02 Validation','Required fields, formats, ranges, duplicate IDs'],['03 Checks','Five cases on the Validation tab'],['04 Output','Catalog, details, schedule']].map(([a,b])=>`<div class="card"><h3>${a}</h3>${b}</div>`).join('')+'</div><h2>Data dictionary</h2>'+table(['Field','Meaning','Rule'],[['service_id','Synthetic identifier','SERVICE-0000, unique'],['name','Fictional name','Not blank'],['duration_min','Minutes','Above 0'],['price','Currency not specified','0 or more'],['available_slot','Time, zone not specified','HH:MM, 24-hour']])+'<h2>Limitations</h2><p>AC labels are made up for Sample A, B and C. Bookings are simulated. The rules above were chosen for this project.</p>'};
let pick='';
const local=()=>{const d=new Date();return new Date(d-d.getTimezoneOffset()*6e4).toISOString().slice(0,10)};
const F={service:'Service',date:'Booking date',att:'Attendees',name:'Full name',email:'Email address',phone:'Phone number',notes:'Session notes',ok:'Acknowledgement'};
const field=(id,label,control)=>`<label>${label}${control}<small class="err" id="e-${id}"></small></label>`;
const inp=(id,type,extra='')=>`<input id="${id}" type="${type}" autocomplete="off" ${extra}>`;
V.book=()=>`<h1>Booking form</h1><p class="mu">Use fictional details only. Nothing is sent. Only the service, date, time and attendee count are saved in this browser.</p><p><button class="btn alt" id="good">Fill valid example</button> <button class="btn alt" id="wrong">Test invalid inputs</button></p><div class="grid"><form class="card" id="form" novalidate><div id="sum" role="alert" tabindex="-1"></div>${field('service','Service *',`<select id="service">${good.map(r=>`<option value="${r.service_id}">${r.service_id} — ${r.name} (${r.duration_min} min · ${r.price} · ${r.available_slot})</option>`).join('')}</select>`)}${field('date','Booking date *',inp('date','date',`min="${local()}"`))}${field('att','Attendees (1–6) *',inp('att','number','min="1" max="6"'))}${field('name','Full name *',inp('name','text'))}${field('email','Email address *',inp('email','email'))}${field('phone','Phone number (optional)',inp('phone','tel'))}${field('notes','Session notes (optional, 300 max)','<textarea id="notes" rows="3"></textarea><small id="count"></small>')}<label><input type="checkbox" id="ok"> I confirm this is a simulated booking with fictional data. *<small class="err" id="e-ok"></small></label><button class="btn">Submit simulated booking</button> <button type="reset" class="btn alt">Clear form</button><p id="done" role="status"></p></form><aside>${art}<div class="card" id="summary"></div></aside></div>`;
function errors(v){const e={},r=good.find(x=>x.service_id===v.service);
if(!r)e.service='Choose a service.';
if(!v.date||v.date<local())e.date='Choose today or a later date.';
else if(r&&saved.some(b=>b.id===r.service_id&&b.date===v.date&&b.slot===r.available_slot))e.date='This service is already booked for that date and time.';
if(!/^[1-6]$/.test(v.att))e.att='Enter a whole number from 1 to 6.';
if(!/\p{L}/u.test(v.name))e.name='Enter a name that contains letters.';
if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v.email))e.email='Enter an email such as alex@example.com.';
const n=v.phone.replace(/\D/g,'').length;if(v.phone&&(!/^\+?[\d\s()-]+$/.test(v.phone)||n<7||n>15))e.phone='Enter 7 to 15 digits, or leave blank.';
if(v.notes.length>300)e.notes='Shorten the note to 300 characters or fewer.';
if(!v.ok)e.ok='Tick the box to continue.';return e}
function initBook(){const read=()=>Object.fromEntries(Object.keys(F).map(k=>[k,k==='ok'?$('#ok').checked:$('#'+k).value.trim()]));
const show=e=>{for(const k in F){$('#e-'+k).textContent=e[k]||'';$('#'+k).setAttribute('aria-invalid',!!e[k])}const l=Object.keys(e);$('#sum').innerHTML=l.length?`<b>Fix ${l.length} issue(s):</b>`+l.map(k=>`<div><button type="button" data-f="${k}">${F[k]}</button>: ${e[k]}</div>`).join(''):''};
const summary=()=>{const v=read(),r=good.find(x=>x.service_id===v.service),a=/^[1-6]$/.test(v.att)?+v.att:0;$('#count').textContent=v.notes.length+' / 300';$('#summary').innerHTML=`<h3>Booking summary</h3><p>${r.service_id} · ${r.name}<br>${AC[r.name]} (illustrative)<br>Duration: ${r.duration_min} min<br>Time: ${r.available_slot}<br>Price per attendee: ${r.price}<br>Attendees: ${a||'—'}</p><b>Estimated total: ${a?a*r.price+' units':'—'}</b><br><small>Currency is not specified.</small>`};
const fill=v=>{for(const k in v)k==='ok'?$('#ok').checked=v[k]:$('#'+k).value=v[k];$('#done').textContent='';summary()};
if(pick)$('#service').value=pick;pick='';
$('#form').oninput=()=>{summary();$('#done').textContent='';if($('#sum').textContent)show(errors(read()))};
$('#form').onreset=()=>setTimeout(()=>{show({});$('#done').textContent='';summary()});
$('#sum').onclick=x=>{const k=x.target.dataset.f;if(k)$('#'+k).focus()};
$('#good').onclick=()=>{fill({date:local(),att:'2',name:'Alex Rivera',email:'alex@example.com',phone:'+1 555 010 0200',notes:'Synthetic test booking.',ok:true});show({})};
$('#wrong').onclick=()=>{fill({date:'2020-01-01',att:'10',name:'12345',email:'alex@invalid',phone:'abc12',notes:'x'.repeat(380),ok:false});show(errors(read()))};
$('#form').onsubmit=x=>{x.preventDefault();const v=read(),e=errors(v);show(e);$('#done').textContent='';if(Object.keys(e).length)return $('#sum').focus();const r=good.find(y=>y.service_id===v.service);saved.push({id:r.service_id,date:v.date,slot:r.available_slot,att:+v.att});let kept=true;try{localStorage.setItem('bookings',JSON.stringify(saved))}catch(z){kept=false}$('#done').textContent='Simulated booking added'+(kept?'. See the Schedule tab.':' for this visit only.')};
summary()}
function detail(r){const d=new Date(),today=new Date(d-d.getTimezoneOffset()*6e4).toISOString().slice(0,10);$('#app').innerHTML=`<a href="#services">← All services</a><h1>${r.name}: ${AC[r.name]}</h1><div class="card"><p>${r.service_id}<br>${r.duration_min} min · price ${r.price} · ${r.available_slot}</p><a class="btn" href="#book" id="b">Book this service →</a></div>`;
$('#b').onclick=()=>pick=r.service_id}
function draw(){const q=$('#q').value.toLowerCase(),n=$('#n').value,s=$('#s').value,k=$('#o').value;const a=good.filter(r=>(r.service_id+' '+r.name+' '+AC[r.name]).toLowerCase().includes(q)&&(!n||r.name===n)&&(!s||r.available_slot===s)).sort((x,y)=>k==='service_id'?x[k].localeCompare(y[k]):x[k]-y[k]);$('#c').textContent=`Showing ${a.length} of ${good.length} services`;$('#out').innerHTML=$('#v').value==='Grid'?`<div class="grid">${a.map(card).join('')}</div>`:table(['service_id','name','duration_min','price','available_slot'],a.map(r=>[`<a href="#${r.service_id}">${r.service_id}</a>`,r.name,r.duration_min,r.price,r.available_slot]))}
function route(){const h=location.hash.slice(1),r=good.find(x=>x.service_id===h),p=r?'services':V[h]?h:'overview';document.querySelectorAll('nav a').forEach(a=>a.hash==='#'+p?a.setAttribute('aria-current','page'):a.removeAttribute('aria-current'));if(r)detail(r);else{$('#app').innerHTML=V[p]();if(p==='book')initBook();if(p==='services'){document.querySelectorAll('#app input,#app select').forEach(e=>e.oninput=draw);draw()}if($('#clear'))$('#clear').onclick=()=>{saved=[];try{localStorage.removeItem('bookings')}catch(e){}route()}}scrollTo(0,0)}
addEventListener('hashchange',route);route();
</script></body></html>