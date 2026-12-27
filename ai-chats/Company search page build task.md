# Company search page build task

**Created:** 12/27/2026, 9:38:42 AM
**Updated:** 12/27/2026, 9:54:11 AM
**Exported:** 12/27/2026, 10:00:32 AM
**Model:** claude-sonnet-5-6
**Link:** [https://claude.ai/chat/a9af89e7-0647-3ac4-93ea-91e4e2529a96](https://claude.ai/chat/a9af89e7-0647-3ac4-93ea-91e4e2529a96)

---

## User
**2026-12-27T04:08:42.803Z**

FileSure (filesure.in) holds the official records of every Indian company and LLP: master data, directors, financials, filings and the original MCA documents. A small team builds it with the best AI tools available.
Use AI. We expect it. Claude, ChatGPT, Cursor, Copilot, anything you like. We are not testing whether you can work without AI. We are testing how well you work with it: how you prompt it, how you check it, and what you make with it.
There is one task. It takes about 3 hours. Send everything from the [Send your work](https://careers.filesure.in/project/send) tab by Tuesday, 29 December at 11:59 pm India time.
The task: build a company search
People rarely type a company’s name the way it’s registered. Build a search page over our list of 600 made-up companies that finds the right one anyway. It should:

* Find companies by name, old name or company number, even with a spelling mistake
* Show enough to tell two similar companies apart
* Filter by state and status
* Make it clear when nothing matches, and what to try next

[Download the company list (CSV)](https://careers.filesure.in/public/data/companies.csv)
Then put the page online on any free host (GitHub Pages, Vercel, Netlify, …).
Design counts as much as the code. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:

* How clear and pleasant it is to use, the first time, with no instructions
* Layout, typography, spacing and colour
* How it looks and works on a phone as well as on a laptop
* What it shows when the input is empty, wrong, or very long

What to send

1. Live link to the page. It must open for anyone, without signing in.
2. Code repository. A public GitHub link, with all your code pushed.
3. Your full AI chats. Every conversation you had with AI for this task, unedited. We read them to see how you prompt. For Claude.ai or ChatGPT, share links to the chats, and also save each chat as a Markdown file (.md) in a folder named ai-chats in your repository. Use a chat-export browser extension: it saves the whole chat as Markdown in one click. We need Markdown, not PDF or screenshots. Open the file and check it shows your own messages in full. Don’t ask the AI to write out the chat for you: that is a rewrite, not the chat. We can’t always open share links, and a chat we can’t read counts as not sent. For Claude Code, Cursor or another editor, export the chat history into that same folder.
4. A video, 10 minutes or less, with your screen, face and voice. Show the page working, explain one design decision you are proud of, walk through the code, and show at least one place the AI got something wrong and how you caught it.

Without the AI chats and the video, the project is not reviewed.
The next round: live, with your AI tools
If we shortlist you, we meet for 30 minutes on a video call. You share your screen, and we ask you to change something in your own page, live, using whatever AI tools you like, while you talk us through it.
What we look at

* Does it work? We’ll search for misspelt names, old names and near-twins.
* Is it well designed? Would a first-time visitor understand it and enjoy it?
* How do you prompt? Clear asks, good context, steering the AI when it goes wrong, not just accepting its first answer.
* Do you understand what you built? Can you explain it simply?

## Claude
**2026-12-27T04:09:01.284Z**

I opened the CSV. The hard part is less the spelling mistakes than **telling companies apart**, and your design should start there.

- **Identical names:** "Manthan Logistics Private Limited" appears 5 times, so each result needs state, incorporation year, status and company number visible without clicking.
- **Old names that collide with current ones:** "Udayan Healthcare Limited" is a current name, and also the old name of Vasundhra Packaging Limited. Results should say *why* they matched.
- **Inconsistent suffixes:** old names often say "Pvt Ltd" where current names say "Private Limited", and some names have "(India)" while others have "India". Search should normalise these.

**Suggested approach**

- Use plain HTML, CSS and JavaScript with no backend. 600 rows can easily be searched in the browser, it's simple to explain on a call, and it hosts free on GitHub Pages or Vercel.
- Rank exact company number first, then exact name, old name, partial match and finally misspelling.
- Be stricter with numbers than names, because one wrong character can point to a different company. Label those results "close number", not a match.
- When filters hide every match, say so and offer a one-tap "clear filters".

**Test searches to keep**

| Search | What should happen |
|---|---|
| `manthan logistics` | The twins are easy to tell apart |
| `bluepeek` | Finds Bluepeak despite the typo |
| `tarangini healthcare` | Shows the current company and the one formerly using that name |
| `devgiri textile pvt` | Handles the singular and "pvt" |
| `zzzz` | Gives useful next steps |

**For your submission:** this chat counts as one of your AI chats, so export it too. As we build, note real mistakes of mine for the video, with the search that exposed each one.

They're judging your choices, so make the first design call yourself: **when a CA lands on this page, what do you think they most often have in hand: a half-remembered name, an old name from a document, or a company number?** Tell me your view and why, and I'll build the first version around it. The deadline is this Tuesday, 29 December, so it's worth getting a rough version online early.

## User
**2026-12-27T04:09:47.198Z**

show me the project

## Claude
**2026-12-27T04:10:41.042Z**

I'll build a first working version of the search page you can open and try.

I've created a first version of the search page as an artifact. **The preview holds only 16 sample companies.** To search all 600, use the file picker at the bottom to choose your downloaded `companies.csv`.

It searches current names, old names and numbers, allows for typos, filters by state and status, and tells you when filters are hiding a match. Each result shows state, incorporation date, capital and number, so twins can be told apart.

**To put it online**
1. Create a public GitHub repository.
2. Add `company-search.html`, renamed to `index.html`, with `companies.csv` in the same folder.
3. Turn on GitHub Pages under Settings → Pages.

Use that GitHub Pages address as your live link, since this preview is private to you.

**I haven't tested it**, so try these and tell me what looks wrong:
- `bluepeek` and `devgiri textile pvt`
- `manthan logistics`, to see whether the twins are easy to tell apart
- a company number with one digit changed
- a very long string of nonsense, on your phone

Write down anything that fails, with the exact search, because that's real material for your video. Before recording, also make sure you can explain `dist` (typo tolerance), `nameScore` (name matching) and `match` (ranking) in your own words.

#### 📦 Artifact: company-search
**Type:** code | **Language:** html

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Company search</title>
<meta name="claude:search" content="A search page for a list of made-up Indian companies. Find one by name, former name or company number, even with a typo, and filter by state and status.">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f6f8fb;--card:#fff;--ink:#132238;--mute:#566479;--line:#d8dee8;--accent:#1d4ed8;--ok:#0f6b45;--warn:#8a5200;--bad:#a52a2a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0f1724;--card:#172234;--ink:#e8eef8;--mute:#a3b0c4;--line:#2c3a51;--accent:#8fb4ff;--ok:#6fd3a4;--warn:#f0bd65;--bad:#ff9c9c}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0f1724;--card:#172234;--ink:#e8eef8;--mute:#a3b0c4;--line:#2c3a51;--accent:#8fb4ff;--ok:#6fd3a4;--warn:#f0bd65;--bad:#ff9c9c}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "IBM Plex Sans",system-ui,sans-serif;overflow-wrap:anywhere}
main{max-width:760px;margin:auto;padding:40px 16px}
h1{font-size:1.9rem;line-height:1.2;margin:0 0 6px}
p{margin:0 0 12px}.mute{color:var(--mute)}
input,select,button{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:6px;padding:9px 12px}
#q{width:100%;font-size:1.15rem;padding:15px 16px;border:2px solid var(--ink);margin:10px 0}
.filters{display:flex;gap:8px;flex-wrap:wrap}.filters select{flex:1;min-width:150px}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
#status{margin:24px 0 8px;font-weight:500}
ul{list-style:none;margin:0;padding:0;background:var(--card);border:1px solid var(--line);border-radius:8px}
ul:empty{display:none}
li{padding:16px;border-top:1px solid var(--line)}li:first-child{border:0}
.top{display:flex;justify-content:space-between;gap:12px;align-items:start}
h2{font-size:1.08rem;margin:0}
.st{font-size:.85rem;font-weight:600;white-space:nowrap;color:var(--bad)}.Active{color:var(--ok)}.Amalgamated,.Under{color:var(--warn)}
.why{font-size:.9rem;color:var(--accent);margin:2px 0}
dl{display:grid;grid-template-columns:repeat(3,1fr);gap:8px 16px;margin:10px 0}
dt{font-size:.8rem;color:var(--mute)}dd{margin:0;font-weight:500}
.num{display:flex;gap:10px;align-items:center;flex-wrap:wrap;font-variant-numeric:tabular-nums;letter-spacing:.03em}
.num button,.chip{font-size:.85rem;padding:4px 10px}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin:8px 0}
#more{margin-top:12px;width:100%}
#source{margin-top:28px;font-size:.9rem}
@media(max-width:520px){main{padding-top:24px}dl{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<main>
<h1>Find a company</h1>
<p class="mute">Search by current name, old name or company number. Spelling doesn’t need to be exact.</p>
<input id="q" type="search" aria-label="Company name, old name or number" placeholder="Company name or number" autocomplete="off" spellcheck="false">
<div class="filters">
<select id="state" aria-label="State"><option value="">All states</option></select>
<select id="stat" aria-label="Status"><option value="">All statuses</option></select>
</div>
<p id="status" aria-live="polite">Loading companies…</p>
<div id="help"></div>
<ul id="list"></ul>
<button id="more" hidden>Show more</button>
<div id="source" class="mute"></div>
</main>
<script>
const SAMPLE=`company_number,name,old_name,state,incorporated,status,paid_up_capital_inr
U16488TG1997PTC100685,Manthan Logistics Private Limited,Harbourly Electricals Private Limited,Telangana,1997-10-23,Active,42900000
U41667KA1994PTC104110,Manthan Logistics Private Limited,,Karnataka,1994-04-25,Active,600000
U36240MH2012PTC125756,Manthan Logistics Private Limited,,Maharashtra,2012-01-07,Amalgamated,12900000
U10578RJ2006PTC147813,Manthan Logistics Private Limited,,Rajasthan,2006-11-19,Active,14600000
U98736TG2000PTC157129,Manthan Logistics Private Limited,Harbourly Trading Pvt Ltd,Telangana,2000-12-05,Active,32800000
U10105KL2018PLC137675,Manthan Logistics Limited,,Kerala,2018-02-17,Amalgamated,30300000
U86586MH2014PLC102740,Vasundhra Packaging Limited,Udayan Healthcare Limited,Maharashtra,2014-05-09,Under Liquidation,19400000
U42279DL2015PLC104384,Udayan Healthcare Limited,,Delhi,2015-01-12,Active,27200000
U36867UP2001PLC136990,Udayan Healthcare Limited,,Uttar Pradesh,2001-07-06,Active,4000000
U29988TG1989PTC117262,Girnar Healthcare Private Limited,Tarangini Healthcare Pvt Ltd,Telangana,1989-05-06,Active,43700000
U59649WB2003PTC144114,Tarangini Healthcare Private Limited,,West Bengal,2003-02-17,Strike Off,42900000
U93631MH2005PTC109864,Devgiri Textiles Private Limited,,Maharashtra,2005-01-17,Active,15100000
U63084KA1992PTC113563,Devgiri Textiles Private Limited,,Karnataka,1992-04-24,Active,28800000
U93600GJ1999PTC133154,Devgiri Textiles Private Limited,,Gujarat,1999-04-25,Amalgamated,25500000
U26441RJ1988PLC100137,Bluepeak Infra India Limited,,Rajasthan,1988-03-18,Active,1500000
U61825MH1991PTC101233,Bluepeak Chemicals Private Limited,,Maharashtra,1991-09-28,Active,38800000`;
const $=id=>document.getElementById(id);
let data=[],shown=20;
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const norm=s=>s.toLowerCase().replace(/&/g,' and ').replace(/[^a-z0-9]+/g,' ').replace(/\bpvt\b/g,'private').replace(/\bltd\b/g,'limited').trim();
const words=s=>norm(s).split(' ').filter(w=>w&&w!=='private'&&w!=='limited');

/* Edit distance that counts two swapped letters as one mistake */
function dist(a,b){
  const d=[...Array(a.length+1)].map((_,i)=>[i]);
  for(let j=1;j<=b.length;j++)d[0][j]=j;
  for(let i=1;i<=a.length;i++)for(let j=1;j<=b.length;j++){
    d[i][j]=Math.min(d[i-1][j]+1,d[i][j-1]+1,d[i-1][j-1]+(a[i-1]!==b[j-1]));
    if(i>1&&j>1&&a[i-1]===b[j-2]&&a[i-2]===b[j-1])d[i][j]=Math.min(d[i][j],d[i-2][j-2]+1);
  }
  return d[a.length][b.length];
}
function wordScore(q,w){
  if(q===w)return 1;
  if(w.startsWith(q))return .9;
  const max=q.length>=8?2:q.length>=4?1:0;
  if(max){const e=dist(q,w);if(e<=max)return .8-.1*e}
  return 0;
}
/* Every word typed must match some word in the name */
function nameScore(q,name){
  if(!name)return 0;
  const qw=words(q),nw=words(name);
  if(!qw.length)return 0;
  if(qw.join(' ')===nw.join(' '))return 1;
  const s=qw.map(x=>Math.max(0,...nw.map(w=>wordScore(x,w))));
  if(s.every(Boolean))return s.reduce((a,b)=>a+b)/s.length*.95-Math.max(0,nw.length-qw.length)*.01;
  const joined=qw.join('');
  return joined.length>5&&nw.join('').includes(joined)?.7:0;
}
function match(q,c){
  const id=q.replace(/[\s-]/g,'').toUpperCase();
  if(/^[A-Z]?\d[A-Z0-9]+$/.test(id)&&id.replace(/\D/g,'').length>=5){
    if(c.num===id)return{score:3,why:'Exact company number'};
    if(c.num.includes(id))return{score:2,why:'Number contains what you typed'};
    if(id.length>=19&&dist(id,c.num)<=2)return{score:1,why:'Close number, not exact. Check it before relying on it.'};
    return null;
  }
  const a=nameScore(q,c.name),b=nameScore(q,c.old)*.96;
  if(!a&&!b)return null;
  let score=Math.max(a,b);
  /* If "private" or "limited" was typed, use it to break ties */
  const n=norm(q),isPvt=/private/.test(norm(a>=b?c.name:c.old));
  if(/private/.test(n)&&isPvt||/limited/.test(n)&&!/private/.test(n)&&!isPvt)score+=.02;
  const why=b>a?'Matched an old name':a<.8?'Close spelling':'';
  return{score,why};
}
const money=n=>n>=1e7?'₹'+ +(n/1e7).toFixed(2)+' crore':'₹'+ +(n/1e5).toFixed(2)+' lakh';
const date=s=>new Date(s+'T00:00:00').toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'});

function row({c,why}){
  const same=data.filter(x=>norm(x.name)===norm(c.name)).length;
  return `<li><div class="top"><h2>${esc(c.name)}</h2><span class="st ${c.status.split(' ')[0]}">${esc(c.status)}</span></div>
  ${c.old?`<div class="mute">Formerly ${esc(c.old)}</div>`:''}${why?`<div class="why">${why}</div>`:''}
  ${same>1?`<div class="why">${same} companies share this name. Check the state and number.</div>`:''}
  <dl><div><dt>State</dt><dd>${esc(c.state)}</dd></div><div><dt>Incorporated</dt><dd>${date(c.date)}</dd></div><div><dt>Paid-up capital</dt><dd>${money(c.cap)}</dd></div></dl>
  <div class="num">${c.num}<button data-copy="${c.num}">Copy number</button></div></li>`;
}
function render(){
  const q=$('q').value.trim().slice(0,120),st=$('state').value,s=$('stat').value;
  let found=q?data.map(c=>{const m=match(q,c);return m&&{c,...m}}).filter(Boolean):data.map(c=>({c}));
  found.sort((a,b)=>(b.score||0)-(a.score||0)||a.c.name.localeCompare(b.c.name));
  const hits=found.filter(({c})=>(!st||c.state===st)&&(!s||c.status===s));
  let help='';
  const label=q.length>50?q.slice(0,50)+'…':q;
  $('status').textContent=!q&&!st&&!s?`${data.length} companies. Start typing, or try an example.`:hits.length?`${hits.length} ${hits.length===1?'company':'companies'}${q?` for “${label}”`:''}`:`No matches${q?` for “${label}”`:''}`;
  if(!q&&!st&&!s)help=`<div class="chips">${['Manthan Logistics','bluepeek','Tarangini Healthcare','U42279DL2015PLC104384'].map(x=>`<button class="chip" data-q="${x}">${x}</button>`).join('')}</div>`;
  else if(!hits.length){
    if(found.length)help=`<p>${found.length} ${found.length===1?'match is':'matches are'} hidden by your filters.</p><button data-clear>Clear filters</button>`;
    else help=`<p>Try one distinctive word from the name, a name the company used before, or its 21-character company number.</p>${words(q).length>1?`<button data-q="${esc(words(q)[0])}">Search “${esc(words(q)[0].slice(0,30))}” only</button>`:''}`;
  }
  $('help').innerHTML=help;
  $('list').innerHTML=q||st||s?hits.slice(0,shown).map(row).join(''):'';
  $('more').hidden=!(q||st||s)||hits.length<=shown;
}
function load(text,full){
  data=text.trim().split(/\r?\n/).slice(1).map(l=>{const [num,name,old,state,d,status,cap]=l.split(',');return{num,name,old,state,date:d,status,cap:+cap}});
  for(const [id,key,all] of [['state','state','All states'],['stat','status','All statuses']]){
    $(id).innerHTML=`<option value="">${all}</option>`+[...new Set(data.map(c=>c[key]))].sort().map(v=>`<option>${esc(v)}</option>`).join('');
  }
  $('source').innerHTML=full?'All companies on this list are made up.':`<p>Preview: only ${data.length} sample companies are loaded. Choose companies.csv to search the full list.</p><input type="file" id="file" accept=".csv" aria-label="Choose companies.csv">`;
  render();
}
$('q').oninput=$('state').onchange=$('stat').onchange=()=>{shown=20;render()};
$('more').onclick=()=>{shown+=20;render()};
document.addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  if(b.dataset.q){$('q').value=b.dataset.q;render()}
  if('clear' in b.dataset){$('state').value=$('stat').value='';render()}
  if(b.dataset.copy)navigator.clipboard.writeText(b.dataset.copy).then(()=>b.textContent='Copied',()=>b.textContent='Select the number to copy');
});
document.addEventListener('change',e=>{if(e.target.id==='file'&&e.target.files[0])e.target.files[0].text().then(t=>load(t,true))});
fetch('companies.csv').then(r=>{if(!r.ok)throw 0;return r.text()}).then(t=>load(t,true)).catch(()=>load(SAMPLE,false));
</script>
</body>
</html>
```

## User
**2026-12-27T04:12:38.231Z**

remove choose file from it and take this csv

## Claude
**2026-12-27T04:12:47.856Z**

I'll build your full CSV into the page and take out the file picker.

I've updated the artifact: **all 600 companies from your CSV are now built into the page**, and the file picker and 16-company sample are gone.

For GitHub Pages, download the new `company-search.html` and rename it to `index.html`. It no longer needs `companies.csv` beside it, though you can keep the CSV in the repository to show where the data came from. If the CSV changes, the page needs rebuilding.

I checked that 600 rows went in, but I haven't tested the searching in a browser. Try `bluepeek` and `manthan logistics` first and tell me what looks off.

## User
**2026-12-27T04:13:58.475Z**

Search by current name, old name or company number. Close spellings work too. this will look more good600 companies. Try one of these:
A misspelt name: Bluepeek SofwareAn old name: Everline Foods Pvt LtdA company number: U26441RJ1988PLC100137
Demo data: all companies listed here are made up. and take this

## Claude
**2026-12-27T04:14:10.684Z**

I'll put your wording and the three examples on the start screen.

I've updated the start screen with your intro line, "600 companies. Try one of these:", the three examples and the demo data note at the bottom. Tapping an example runs that search.

These are what each should find first:

- **Bluepeek Sofware:** the Bluepeak Software companies. There's more than one, so check that they're easy to tell apart.
- **Everline Foods Pvt Ltd:** Quillon Agro India Private Limited, marked as an old-name match.
- **U26441RJ1988PLC100137:** Bluepeak Infra India Limited.

Tap all three, then download the new `company-search.html` to replace `index.html` in your repository.

## User
**2026-12-27T04:14:44.998Z**

i want to make some small changes in interface

## Claude
**2026-12-27T04:14:46.540Z**

Sure. Which changes do you have in mind? Describe each one by what you see now and what you'd like instead, for example "the status filter should sit next to the search box" or "make the company names bigger on phones". A screenshot with a short note works well too.

## User
**2026-12-27T04:15:07.671Z**

dont give names in list

## Claude
**2026-12-27T04:15:09.854Z**

Which list do you mean? If it's the **three examples on the start screen**, I can take out the names and keep only the labels ("A misspelt name", "An old name", "A company number"), so tapping one still runs the search. If you mean the **search results**, I'd keep the company names there, because people need them to pick the right company.

## User
**2026-12-27T04:15:35.448Z**

i will do it on my own

## Claude
**2026-12-27T04:15:37.539Z**

Sure. Here's where to look in `index.html`:

- **Example names on the start screen:** find `<strong>${x}</strong>` and delete it. The tap will still run the search.
- **Company names in the results:** find `<h2>${esc(c.name)}</h2>` in the `row` function.

Save the file and open it in your browser to check it before pushing to GitHub. Doing a change yourself is also good practice for the live round. Don't forget to export this chat for your `ai-chats` folder. Good luck!

## User
**2026-12-27T04:17:59.233Z**

how does it look?

### Attachment: index.html _(11.5 KB, text/html)_
````
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Company search | FileSure</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Public+Sans:wght@400;500;700&display=swap">
<style>
:root{color-scheme:light dark;--bg:#f5f7fa;--card:#fff;--ink:#14213d;--mute:#56627a;--line:#d9dfe9;--blue:#1d4ed8;--hit:#fde68a;--ok:#166534;--bad:#b42318;--warn:#92580a;--gone:#5b4b9a}
@media (prefers-color-scheme:dark){:root{--bg:#0e1524;--card:#172033;--ink:#e8edf7;--mute:#9daac2;--line:#2c3850;--blue:#8fb0ff;--hit:#6b5310;--ok:#6fd492;--bad:#ff8f85;--warn:#f0b962;--gone:#b9a9f5}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Public Sans",system-ui,sans-serif}
main,header,footer{max-width:760px;margin:auto;padding:0 16px}
header{padding-top:40px}
h1{font-size:clamp(1.6rem,5vw,2.25rem);line-height:1.15;margin:0 0 8px;letter-spacing:-.02em}
p{margin:0 0 12px}.mute,footer{color:var(--mute)}
input,select,button{font:inherit;color:inherit}
.bar{position:sticky;top:0;background:var(--bg);padding:12px 0;z-index:1}
#q{width:100%;padding:16px 18px;font-size:1.1rem;background:var(--card);border:2px solid var(--ink);border-radius:10px}
.filters{display:flex;gap:8px;margin-top:8px}
select{flex:1;min-width:0;padding:10px;background:var(--card);border:1px solid var(--line);border-radius:8px}
button{cursor:pointer;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 14px}
:focus-visible{outline:3px solid var(--blue);outline-offset:2px}
ul{list-style:none;margin:0;padding:0}
#list{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
#list:empty{display:none}
li{padding:18px;border-top:1px solid var(--line);overflow-wrap:anywhere}li:first-child{border:0}
.top{display:flex;justify-content:space-between;gap:12px;align-items:start}
h2{font-size:1.08rem;margin:0;line-height:1.35}
.status{font-size:.85rem;font-weight:700;white-space:nowrap}
.Active{color:var(--ok)}.Strike{color:var(--bad)}.Under{color:var(--warn)}.Amalgamated{color:var(--gone)}
mark{background:var(--hit);color:inherit;border-radius:2px}
.old{color:var(--mute);font-size:.93rem}
dl{display:grid;grid-template-columns:1.3fr 1fr 1fr;gap:8px 16px;margin:12px 0 0}
dt{font-size:.8rem;color:var(--mute)}dd{margin:0;font-weight:500}
.cin{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:10px;font-variant-numeric:tabular-nums;letter-spacing:.03em}
.cin button{font-size:.8rem;padding:2px 10px;letter-spacing:0}
.twin{font-size:.85rem;color:var(--warn);margin:8px 0 0}
#note{margin:8px 0 12px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0 16px}
.chips button{max-width:100%;text-align:left;overflow-wrap:anywhere}
#more{display:block;margin:16px auto}#more[hidden]{display:none}
footer{font-size:.85rem;padding-top:32px;padding-bottom:32px}
@media (max-width:520px){header{padding-top:24px}dl{grid-template-columns:1fr 1fr}li{padding:16px}}
</style>
</head>
<body>
<header>
<h1>Find a company</h1>
<p class="mute">Search by current name, old name or company number. Close spellings work too.</p>
</header>
<main>
<div class="bar">
<input id="q" type="search" maxlength="200" autocomplete="off" spellcheck="false" aria-label="Company name or number" placeholder="Company name or number">
<div class="filters">
<select id="state" aria-label="State"><option value="">All states</option></select>
<select id="status" aria-label="Status"><option value="">All statuses</option></select>
</div>
</div>
<div id="note" aria-live="polite">Loading companies…</div>
<ul id="list"></ul>
<button id="more" hidden>Show more</button>
</main>
<footer>Demo data: all companies listed here are made up.</footer>
<script>
const $=id=>document.getElementById(id);
const esc=s=>s.replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const SUFFIX=['private','limited','pvt','ltd'];
const words=s=>s.toLowerCase().replace(/&/g,' and ').split(/[^a-z0-9]+/).filter(Boolean);
let data=[],limit=20;

function parseCSV(text){
  const rows=[];let row=[],cell='',quoted=false;
  for(let i=0;i<text.length;i++){const c=text[i];
    if(quoted){if(c=='"'){if(text[i+1]=='"'){cell+='"';i++}else quoted=false}else cell+=c}
    else if(c=='"')quoted=true;
    else if(c==','){row.push(cell);cell=''}
    else if(c=='\n'){row.push(cell);rows.push(row);row=[];cell=''}
    else if(c!='\r')cell+=c}
  if(cell||row.length){row.push(cell);rows.push(row)}
  const head=rows.shift().map(h=>h.replace('\uFEFF','').trim());
  return rows.filter(r=>r.length==head.length).map(r=>Object.fromEntries(head.map((h,i)=>[h,r[i].trim()])));
}

// Edit distance; two swapped letters count as one mistake
function dist(a,b){
  const d=[...Array(a.length+1)].map((_,i)=>[i]);
  for(let j=1;j<=b.length;j++)d[0][j]=j;
  for(let i=1;i<=a.length;i++)for(let j=1;j<=b.length;j++){
    d[i][j]=Math.min(d[i-1][j]+1,d[i][j-1]+1,d[i-1][j-1]+(a[i-1]!=b[j-1]));
    if(i>1&&j>1&&a[i-1]==b[j-2]&&a[i-2]==b[j-1])d[i][j]=Math.min(d[i][j],d[i-2][j-2]+1);
  }
  return d[a.length][b.length];
}
const allowed=w=>w.length<4?0:w.length<7?1:2;

function wordScore(q,w,loose){
  if(q==w)return 1;
  if(w.startsWith(q))return .9;
  if(q.length>2&&w.includes(q))return .75;
  const max=allowed(q)+(loose&&q.length>2?1:0);
  if(!max)return 0;
  const d=Math.min(dist(q,w),dist(q,w.slice(0,q.length))+.5);
  return d<=max?.8-d*.15:0;
}

// Ignore "Private Limited", including partly typed or misspelt forms
const isSuffix=w=>SUFFIX.some(s=>w==s||(w.length>2&&s.startsWith(w))||(w.length>4&&dist(w,s)<=1));

function nameScore(q,name,loose){
  if(!name)return {score:0};
  const ws=words(name).filter(w=>!SUFFIX.includes(w)),hits=new Set();
  let total=0,missed=0;
  for(const t of q){
    let best=0,at='';
    for(const w of ws){const s=wordScore(t,w,loose);if(s>best){best=s;at=w}}
    if(best){total+=best;hits.add(at)}
    else if(q.length>1&&dist(t,'india')<=1)total+=.6; // "India" is optional, so near-twins still show
    else missed++;
  }
  if(!missed)return {score:total/q.length-.01*Math.max(0,ws.length-q.length),hits};
  // Handles missing or extra spaces, e.g. "blue peak"
  const a=q.join(''),b=ws.join('');
  if(a.length>4&&b.includes(a))return {score:.7,hits:new Set(ws)};
  return {score:0};
}

function numberScore(n,cin){
  if(cin==n)return 2;
  if(cin.includes(n))return 1;
  if(n.length>=19){const d=dist(n,cin);if(d<=2)return .8-d*.1}
  return 0;
}

function search(raw,loose){
  const compact=raw.replace(/[^a-z0-9]/gi,'').toUpperCase();
  const isNum=/^([UL]\d{2}|\d{4})[A-Z0-9]*$/.test(compact);
  let q=words(raw).slice(0,12);
  const core=q.filter(w=>!isSuffix(w));
  if(!raw.trim())return data.map(c=>({c,score:0}));
  if(!isNum&&!core.length)return [];
  return data.map(c=>{
    if(isNum)return {c,score:numberScore(compact,c.company_number),num:compact};
    const now=nameScore(core,c.name,loose),old=nameScore(core,c.old_name,loose);
    return old.score*.95>now.score?{c,score:old.score*.95,hits:old.hits,viaOld:true}:{c,score:now.score,hits:now.hits};
  }).filter(r=>r.score>0).sort((a,b)=>b.score-a.score||(b.c.status=='Active')-(a.c.status=='Active')||a.c.name.localeCompare(b.c.name));
}

const mark=(text,hits)=>text.split(/([A-Za-z0-9]+)/).map(p=>hits&&hits.has(p.toLowerCase())?`<mark>${esc(p)}</mark>`:esc(p)).join('');
const money=n=>{n=+n;return n>=1e7?`₹${+(n/1e7).toFixed(2)} crore`:`₹${+(n/1e5).toFixed(2)} lakh`};
const date=s=>new Date(s+'T00:00').toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'});
const twinKey=c=>words(c.name).filter(w=>!SUFFIX.includes(w)&&w!='india').join(' ');

function card({c,hits,viaOld,num}){
  let cin=esc(c.company_number);
  if(num&&cin.includes(num))cin=cin.replace(num,`<mark>${num}</mark>`);
  return `<li><div class="top"><h2>${mark(c.name,viaOld?null:hits)}</h2><span class="status ${c.status.split(' ')[0]}">${esc(c.status)}</span></div>
  ${c.old_name?`<div class="old">${viaOld?'Matched old name: ':'Formerly '}${mark(c.old_name,viaOld?hits:null)}</div>`:''}
  <dl><div><dt>State</dt><dd>${esc(c.state)}</dd></div><div><dt>Incorporated</dt><dd>${date(c.incorporated)}</dd></div><div><dt>Paid-up capital</dt><dd>${money(c.paid_up_capital_inr)}</dd></div></dl>
  <div class="cin"><span>${cin}</span><button data-copy="${esc(c.company_number)}">Copy number</button></div>
  ${c.twins>1?`<p class="twin">${c.twins} companies have near-identical names. Check the state and number.</p>`:''}</li>`;
}

const chip=(label,q)=>`<button data-q="${esc(q)}">${esc(label)}</button>`;

function render(){
  const raw=$('q').value.trim(),st=$('state').value,status=$('status').value;
  const all=search(raw),found=all.filter(r=>(!st||r.c.state==st)&&(!status||r.c.status==status));
  const short=raw.length>50?raw.slice(0,50)+'…':raw;
  history.replaceState(null,'',raw||st||status?'?'+new URLSearchParams({q:raw,state:st,status}):location.pathname);
  let note='';
  if(!raw&&!st&&!status){
    const old=data.find(c=>c.old_name),any=data[1]||data[0];
    note=`<p class="mute">${data.length} companies. Try one of these:</p><div class="chips">${chip('A misspelt name: Bluepeek Sofware','Bluepeek Sofware')}${old?chip('An old name: '+old.old_name,old.old_name):''}${chip('A company number: '+any.company_number,any.company_number)}</div>`;
    $('list').innerHTML='';$('more').hidden=true;$('note').innerHTML=note;return;
  }
  if(found.length){
    note=`<p class="mute">${found.length} ${found.length==1?'company':'companies'}${raw?` for “${esc(short)}”, best match first`:''}</p>`;
  }else{
    note=`<h2>No company found${raw?` for “${esc(short)}”`:''}</h2>`;
    if(all.length&&(st||status))note+=`<p>${all.length} ${all.length==1?'match is':'matches are'} hidden by your filters.</p><button data-clear>Clear filters</button>`;
    else{
      const near=[...new Set(search(raw,true).slice(0,8).map(r=>r.viaOld?r.c.old_name:r.c.name))].slice(0,3);
      if(near.length)note+=`<p>Did you mean:</p><div class="chips">${near.map(n=>chip(n,n)).join('')}</div>`;
      note+=`<p class="mute">Try just the first word or two of the name, an old name, or the last 6 digits of the company number.</p><button data-q="">Start again</button>`;
    }
  }
  $('note').innerHTML=note;
  $('list').innerHTML=found.slice(0,limit).map(card).join('');
  $('more').hidden=found.length<=limit;
}

const reset=()=>{limit=20;render()};
$('q').addEventListener('input',reset);
$('state').onchange=$('status').onchange=reset;
$('more').onclick=()=>{limit+=20;render()};
document.addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  if(b.dataset.q!==undefined){$('q').value=b.dataset.q;$('state').value=$('status').value='';reset();scrollTo(0,0)}
  if(b.dataset.clear!==undefined){$('state').value=$('status').value='';reset()}
  if(b.dataset.copy)navigator.clipboard.writeText(b.dataset.copy).then(()=>b.textContent='Copied',()=>b.textContent='Copy failed');
});

fetch('companies.csv').then(r=>{if(!r.ok)throw 0;return r.text()}).then(t=>{
  data=parseCSV(t);
  const counts={};data.forEach(c=>counts[twinKey(c)]=(counts[twinKey(c)]||0)+1);
  data.forEach(c=>c.twins=counts[twinKey(c)]);
  for(const [id,key] of [['state','state'],['status','status']])
    [...new Set(data.map(c=>c[key]))].sort().forEach(v=>$(id).add(new Option(v,v)));
  const p=new URLSearchParams(location.search);
  for(const id of ['q','state','status'])$(id).value=p.get(id)||'';
  render();
}).catch(()=>{$('note').textContent=location.protocol=='file:'?'This page was opened as a file, so the browser cannot read the company list. Open it through a local server or the live website.':'The company list did not load. Refresh the page to try again.'});
</script>
</body>
</html>

````

## Claude
**2026-12-27T04:18:31.384Z**

I'll open it with your CSV and check it at laptop and phone sizes.

It looks clean and calm, and it works well at both sizes. I ran it with your CSV: there was no sideways scrolling or script errors, and your misspelt, old-name and "no match" searches behaved sensibly.

**Fix these before sending**

1. **A wrong company number looks like a correct one.** I changed the last digit to `U26441RJ1988PLC100138`, and it showed Bluepeak Infra India with "1 company… best match first" and no warning. A CA could copy the wrong company. Add a label such as "Close number, not an exact match".
2. **The twin warning repeats on every card.** For `manthan logistics` the same orange sentence appears 7 times, so it stops being noticed. Say it once above the list.
3. **Cards are tall on phones.** Only about one result fits on the first screen. Putting state and year on one line and "Copy number" beside the number would help.

**What's working**
- The highlighted words show why each result matched.
- State, date, capital and number make the twins distinguishable.
- The empty screen's examples tell a first-time visitor what to do.

The design is tidy but plain. If you want one decision to talk about in your video, make the twins easier to compare, for example by making the state stand out next to each name.

The first problem is also a good "where the AI got it wrong" moment if AI wrote this code. In that case, include that chat in `ai-chats` too. Should I fix these three, or will you?

## User
**2026-12-27T04:20:22.673Z**

there are many manthan logistics with different states and dates

### Attachment: excerpt_from_previous_claude_message.txt _(0.2 KB, txt)_
````
The twin warning repeats on every card. For manthan logistics the same orange sentence appears 7 times, so it stops being noticed. Say it once above the list.
````

## Claude
**2026-12-27T04:20:27.231Z**

Yes, and all of them should stay. They're different companies. I meant only that the **orange warning sentence** should appear once, above the list, instead of on every card.

> 7 companies have near-identical names. Check the state, incorporation date and number.

State alone isn't always enough. Two of the "Manthan Logistics Private Limited" companies are in Telangana:

| State | Incorporated | Old name |
|---|---|---|
| Telangana | 23 Oct 1997 | Harbourly Electricals Private Limited |
| Telangana | 5 Dec 2000 | Harbourly Trading Pvt Ltd |

So each card should keep its state, date, old name and number. I'd also show state and incorporation date on one line directly under the name, so people can scan down the list and compare them. Would you like me to make that change in your `index.html`?

## User
**2026-12-27T04:21:09.137Z**

incorporated is diff

## Claude
**2026-12-27T04:21:11.887Z**

Yes, all five "Manthan Logistics Private Limited" companies have different incorporation dates, including the two in Telangana (1997 and 2000). That makes the date one of the best ways to tell them apart, so it should be easy to spot.

I'd put it right under the name:

> **Manthan Logistics Private Limited**
> Telangana, incorporated 23 Oct 1997

> **Manthan Logistics Private Limited**
> Telangana, incorporated 5 Dec 2000

Paid-up capital and company number would stay below, and the cards would be shorter on phones. Do you want me to make this change in your `index.html`?

## User
**2026-12-27T04:21:37.889Z**

make readme file

## Claude
**2026-12-27T04:21:46.338Z**

I'll write a README that matches the `index.html` you uploaded.

I've written `README.md` to match your `index.html`: what the page does, how to run it, how the search works and its known limitations.

Before you push it:

- Add your live link near the top.
- Make sure `companies.csv` sits beside `index.html`, or the list won't load.
- Create the `ai-chats` folder with your exported chats, or remove that row from the table.
- If you fix the close-number warning, delete that line under "Known limitations".

#### 📦 Artifact: README
**Type:** document | **Language:** markdown

# Company search

A search page over a list of 600 made-up Indian companies. It finds a company even when the name isn’t typed the way it’s registered.

**Live page:** _add your link here_

## What it does

- Searches current names, old names and company numbers
- Allows for spelling mistakes, and treats “Private Limited” and “Pvt Ltd” as optional
- Shows state, incorporation date, status, paid-up capital and company number, to tell similar companies apart
- Filters by state and status
- When nothing matches, suggests what to try next

## Run it on your computer

The page reads `companies.csv`, so opening `index.html` directly will not work. Start a local server in this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles and search |
| `companies.csv` | The company list |
| `ai-chats/` | The AI conversations used to build this |

## How search works

1. The page reads the CSV in the browser. There is no server or database.
2. Each typed word is compared with the words in current and old names. Exact matches score highest, then word beginnings, parts of words and close spellings.
3. Close spellings are found using edit distance: the number of letter changes needed to turn one word into another.
4. Company numbers can match in full, in part, or with up to two mistakes when nearly the whole number is typed.
5. Results are sorted by score, with active companies first when scores are equal.

## Known limitations

- A company number with a mistake in it is not yet labelled as a close match, so check the number before relying on it.
- Very short searches, such as one letter, return many results.

## User
**2026-12-27T04:22:14.547Z**

i want flowchart also

## Claude
**2026-12-27T04:22:21.455Z**

I'll add a flowchart of the search to your README.

I've added a flowchart to `README.md`, showing the path from typing a search to seeing results or a "no match" message. GitHub draws it as a diagram when you view the file, though some other viewers will show only the code.

For your video, you can walk through this chart first and then open the code. Follow one example, such as `Bluepeek Sofware`, from the search box to the results so you're explaining it in your own words.

## User
**2026-12-27T04:23:14.945Z**

spelling mistakes

## Claude
**2026-12-27T04:23:19.093Z**

If you mean how the search handles them, it counts how many letter changes turn the typed word into a word in a company name. A changed, missing, extra or swapped letter each counts as one.

| Length of typed word | Mistakes allowed |
|---|---|
| 1 to 3 letters | none |
| 4 to 6 letters | 1 |
| 7 or more letters | 2 |

For `Bluepeek Sofware`, "bluepeek" is one change from "bluepeak", and "sofware" is missing one letter from "software". Both are within the limit, so the Bluepeak Software companies appear.

If nothing matches, the page tries again with one extra mistake allowed (for words of 3 letters or more) and shows the results as "Did you mean".

In your video, you can explain this using the `allowed`, `dist` and `wordScore` functions. If you meant a spelling mistake you've seen on the page or in the README, tell me the word and where it is.

## User
**2026-12-27T04:23:32.071Z**

show in readme

## Claude
**2026-12-27T04:23:37.094Z**

I've added a "Spelling mistakes" section to `README.md`, with the table of allowed mistakes and the `Bluepeek Sofware` example. Download this new copy and replace the one in your repository, keeping your live link if you've already added it.

## User
**2026-12-27T04:24:09.703Z**

can i make changes in this file also

## Claude
**2026-12-27T04:24:11.439Z**

Yes, `README.md` is a plain text file, so you can change anything in it. Open it in any text editor, or on GitHub open the file, click the pencil icon, edit and then commit the change. The Preview tab shows how it will look before you save.

A few basics:

- `## Title` makes a heading.
- `- item` makes a bullet.
- Text between backticks, like `index.html`, shows as code.
- In the flowchart, you can change the words inside `[ ]` or `{ }`. Keep the brackets and arrows as they are, or the diagram may not draw.

If I update the README again here, my copy won't include your own edits, so upload your latest version first.

