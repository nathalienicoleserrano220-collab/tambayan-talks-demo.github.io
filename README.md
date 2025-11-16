# tambayan-talks-demo.github.io
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Tambayan Talks</title>
<style>
  :root{
    --bg:#0f1724; --panel:#0b1220; --muted:#94a3b8; --accent:#6ee7b7; --accent-2:#60a5fa;
    --glass: rgba(255,255,255,0.03);
    --radius:12px; --max-width:1100px;
    font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    color-scheme: dark;
  }
  *{box-sizing:border-box}
  body{
    margin:0; background:linear-gradient(180deg,#071020 0%, #0b1724 100%);
    color:#e6eef8; display:flex; align-items:center; justify-content:center;
    min-height:100vh; padding:28px;
  }

  .app{
    width:100%; max-width:var(--max-width); height:80vh;
    border-radius:18px; overflow:hidden; display:grid;
    grid-template-columns: 280px 1fr 320px; gap:14px;
    box-shadow: 0 12px 40px rgba(2,6,23,0.7);
  }

  /* Sidebar: conversations */
  .sidebar{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
    padding:16px; display:flex; flex-direction:column; gap:12px;
  }
  .brand{
    display:flex; align-items:center; gap:12px;
  }
  .logo{
    width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));
    display:flex;align-items:center;justify-content:center;font-weight:700;color:#012; font-size:18px;
  }
  .brand h1{font-size:16px;margin:0}
  .search{
    display:flex; gap:8px; align-items:center; background:var(--glass); padding:10px;border-radius:10px;
  }
  .search input{flex:1;background:transparent;border:0;color:var(--muted);outline:none;font-size:14px}
  .conversations{overflow:auto;padding-right:6px}
  .conv{
    display:flex; gap:10px; align-items:center; padding:10px;border-radius:10px; cursor:pointer;
  }
  .conv:hover{background:rgba(255,255,255,0.02)}
  .avatar{width:44px;height:44px;border-radius:10px;background:#102435;display:flex;align-items:center;justify-content:center;font-weight:700}
  .meta{flex:1}
  .meta .name{font-weight:600}
  .meta .last{font-size:12px;color:var(--muted);margin-top:4px}
  .badge{background:var(--accent);color:#012;padding:6px 8px;border-radius:999px;font-weight:700;font-size:12px}

  /* Chat area */
  .chat{
    background:linear-gradient(180deg, rgba(255,255,255,0.012), transparent);
    display:flex; flex-direction:column; overflow:hidden; border-radius:12px; padding:12px;
  }
  .chat-header{display:flex;align-items:center;gap:12px;padding:12px;border-bottom:1px solid rgba(255,255,255,0.03)}
  .chat-body{flex:1; overflow:auto;padding:14px; display:flex; flex-direction:column; gap:12px}
  .msg-row{display:flex; gap:10px; align-items:flex-end; max-width:75%;}
  .msg-row.me{margin-left:auto; flex-direction:row-reverse;}
  .msg-bubble{background:rgba(255,255,255,0.03); padding:10px 12px; border-radius:12px; font-size:14px; line-height:1.35}
  .msg-bubble.me{background:linear-gradient(90deg,var(--accent),var(--accent-2)); color:#012; border-radius:12px 12px 4px 12px}
  .time{font-size:11px;color:var(--muted); margin-top:6px}
  .chat-input{display:flex; gap:8px;padding:12px;border-top:1px solid rgba(255,255,255,0.02); align-items:center}
  .input-area{flex:1; display:flex; gap:8px; align-items:center; background:var(--glass); padding:8px;border-radius:999px}
  .input-area input{flex:1;background:transparent;border:0;color:inherit;outline:none;padding:6px 4px}
  .btn{background:transparent;border:0;color:inherit;cursor:pointer;padding:8px;border-radius:8px}
  .send{background:var(--accent); color:#012; font-weight:700; padding:10px 14px; border-radius:999px; border:0}

  /* Gizmo right panel */
  .gizmos{background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02)); padding:16px; border-radius:12px; display:flex; flex-direction:column; gap:12px;}
  .gizmo{background:rgba(255,255,255,0.02); padding:12px;border-radius:12px}
  .gizmo h3{margin:0 0 8px 0}
  .note{min-height:120px;padding:10px;background:rgba(0,0,0,0.12);border-radius:8px; color:var(--muted); outline:none}
  .poll .options{display:flex;flex-direction:column;gap:8px}
  .poll .opt{display:flex;gap:8px;align-items:center}
  .progress{height:10px;background:rgba(255,255,255,0.03);border-radius:999px;overflow:hidden}
  .progress > i{display:block;height:100%;background:linear-gradient(90deg,var(--accent),var(--accent-2))}
  .tiny{font-size:12px;color:var(--muted)}

  /* responsive */
  @media (max-width:980px){
    .app{grid-template-columns: 1fr; height:92vh; gap:10px}
    .gizmos{display:none}
    .sidebar{order:1}
    .chat{order:2}
  }
</style>
</head>
<body>
<div class="app" role="application" aria-label="Tambayan Talks chat app">
  <!-- LEFT: conversations -->
  <aside class="sidebar" aria-label="Conversations">
    <div class="brand">
      <div class="logo" aria-hidden="true">TT</div>
      <div>
        <h1>Tambayan Talks</h1>
        <div class="tiny">a cozy chat + gizmos</div>
      </div>
    </div>

    <div class="search" role="search">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="M21 21l-4.35-4.35" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/><circle cx="11" cy="11" r="6" stroke="currentColor" stroke-width="1.6"/></svg>
      <input id="contactSearch" placeholder="Search conversations..." aria-label="Search conversations" />
    </div>

    <div style="display:flex;gap:8px;align-items:center;justify-content:space-between">
      <div class="tiny">Recent</div>
      <button id="newChatBtn" class="btn tiny" title="New chat">+ New</button>
    </div>

    <div class="conversations" id="conversations" aria-live="polite"></div>
  </aside>

  <!-- CENTER: chat -->
  <main class="chat" aria-label="Chat">
    <header class="chat-header" id="chatHeader">
      <div class="avatar" id="chatAvatar">A</div>
      <div style="flex:1">
        <div id="chatName" style="font-weight:700">Select a conversation</div>
        <div id="chatStatus" class="tiny">—</div>
      </div>
      <div style="display:flex;gap:8px;align-items:center">
        <button id="callBtn" class="btn" title="Start call">📞</button>
        <button id="videoBtn" class="btn" title="Start video">🎥</button>
        <button id="infoBtn" class="btn" title="Conversation info">ℹ️</button>
      </div>
    </header>

    <section class="chat-body" id="chatBody" aria-live="polite" tabindex="0">
      <div class="tiny" id="emptyHint" style="text-align:center;color:var(--muted)">No conversation selected — pick or create one on the left.</div>
    </section>

    <div class="chat-input" aria-label="Message composer">
      <div class="input-area">
        <button class="btn" id="emojiBtn" title="Emoji">😊</button>
        <input id="messageInput" type="text" placeholder="Write a message..." aria-label="Message input" />
        <input id="fileInput" type="file" style="display:none" />
        <button class="btn" id="attachBtn" title="Attach file">📎</button>
        <div id="emojiMenu" style="display:none;position:absolute;background:var(--panel);padding:8px;border-radius:10px;box-shadow:0 8px 20px rgba(2,6,23,0.6)">
          <button class="btn emojiOpt">😀</button>
          <button class="btn emojiOpt">😂</button>
          <button class="btn emojiOpt">😍</button>
          <button class="btn emojiOpt">😮</button>
          <button class="btn emojiOpt">👍</button>
        </div>
      </div>
      <button id="sendBtn" class="send">Send</button>
    </div>
  </main>

  <!-- RIGHT: gizmo panel -->
  <aside class="gizmos" aria-label="Gadgets">
    <div class="gizmo">
      <h3>Sticky Note</h3>
      <div id="sticky" class="note" contenteditable="true" aria-label="Sticky note">Write a quick note... (saved)</div>
      <div class="tiny" style="margin-top:8px">Notes auto-save to your browser.</div>
    </div>

    <div class="gizmo poll" aria-live="polite">
      <h3>Quick Poll</h3>
      <input id="pollQuestion" placeholder="Poll question" style="width:100%;padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.04);color:inherit" />
      <div class="options" id="pollOptions" style="margin-top:8px">
        <label class="opt"><input type="radio" name="poll" value="A" /> Option A</label>
        <label class="opt"><input type="radio" name="poll" value="B" /> Option B</label>
      </div>
      <div style="display:flex;gap:8px;margin-top:8px">
        <button id="voteBtn" class="btn">Vote</button>
        <button id="addOptBtn" class="btn tiny">+ Option</button>
      </div>
      <div id="pollResult" style="margin-top:8px"></div>
    </div>

    <div class="gizmo">
      <h3>Gizmo: File Share</h3>
      <div class="tiny">Drag & drop a file into the chat or use attach.</div>
      <div style="margin-top:8px; display:flex; gap:8px">
        <button id="clearBtn" class="btn tiny">Clear Local Data</button>
      </div>
    </div>

  </aside>
</div>

<script>
/*
 Tambayan Talks - client-only demo
 - Saves data in localStorage under "tambayan_data_v1"
 - Simple chat UI with gizmo widgets
*/

const defaultData = {
  conversations: [
    { id: "c-1", name: "Anna", last: "Hey — see you later!", avatar: "A", messages: [
      {id:"m1", who:"them", text:"Hey! How's your day?", t: Date.now() - 1000*60*60},
      {id:"m2", who:"me", text:"All good! Working on a project.", t: Date.now() - 1000*60*45}
    ]},
    { id: "c-2", name: "Tambayan Group", last: "New poll available", avatar: "TG", messages: [
      {id:"m3", who:"them", text:"Let's meet tomorrow at 3pm.", t: Date.now() - 1000*60*60*5}
    ]},
  ],
  stickyNote: "Write a quick note... (saved)",
  poll: {question:"What's for merienda?", options:[{label:"Pandesal",votes:2},{label:"Merienda Chop",votes:1}], total:3}
};

function loadData(){
  try{
    const raw = localStorage.getItem('tambayan_data_v1');
    if(!raw) return JSON.parse(JSON.stringify(defaultData));
    return JSON.parse(raw);
  }catch(e){ return JSON.parse(JSON.stringify(defaultData)); }
}
function saveData(){ localStorage.setItem('tambayan_data_v1', JSON.stringify(DATA)); }

let DATA = loadData();
let selectedConvId = null;

const el = {
  conversations: document.getElementById('conversations'),
  chatName: document.getElementById('chatName'),
  chatBody: document.getElementById('chatBody'),
  chatAvatar: document.getElementById('chatAvatar'),
  chatStatus: document.getElementById('chatStatus'),
  messageInput: document.getElementById('messageInput'),
  sendBtn: document.getElementById('sendBtn'),
  newChatBtn: document.getElementById('newChatBtn'),
  contactSearch: document.getElementById('contactSearch'),
  sticky: document.getElementById('sticky'),
  pollQuestion: document.getElementById('pollQuestion'),
  pollOptions: document.getElementById('pollOptions'),
  pollResult: document.getElementById('pollResult'),
  addOptBtn: document.getElementById('addOptBtn'),
  voteBtn: document.getElementById('voteBtn'),
  attachBtn: document.getElementById('attachBtn'),
  fileInput: document.getElementById('fileInput'),
  clearBtn: document.getElementById('clearBtn'),
  emojiBtn: document.getElementById('emojiBtn'),
  emojiMenu: document.getElementById('emojiMenu'),
  emojiOpts: null,
  emptyHint: document.getElementById('emptyHint')
};

function renderConversations(filter=""){
  el.conversations.innerHTML = "";
  const list = DATA.conversations.filter(c => c.name.toLowerCase().includes(filter.toLowerCase()));
  list.forEach(c=>{
    const div = document.createElement('div');
    div.className = 'conv';
    div.tabIndex=0;
    div.innerHTML = \`<div class="avatar">\${c.avatar}</div>
      <div class="meta"><div class="name">\${c.name}</div><div class="last">\${c.last||''}</div></div>
      <div class="badge tiny" style="display:\${c.unread ? 'block':'none'}">\${c.unread||''}</div>\`;
    div.addEventListener('click',()=> selectConversation(c.id));
    el.conversations.appendChild(div);
  });
}
function selectConversation(id){
  selectedConvId = id;
  const c = DATA.conversations.find(x=>x.id===id);
  if(!c) return;
  el.chatName.textContent = c.name;
  el.chatAvatar.textContent = c.avatar;
  el.chatStatus.textContent = "Active • online";
  el.emptyHint.style.display = 'none';
  renderMessages(c);
  renderConversations(el.contactSearch.value);
}
function renderMessages(conv){
  el.chatBody.innerHTML = '';
  conv.messages.forEach(m=>{
    const row = document.createElement('div');
    row.className = "msg-row " + (m.who==='me' ? 'me' : '');
    row.innerHTML = \`<div class="msg-bubble \${m.who==='me' ? 'me':''}">\${escapeHtml(m.text)}<div class="time">\${formatTime(m.t)}</div></div>\`;
    el.chatBody.appendChild(row);
  });
  // scroll to bottom
  setTimeout(()=> el.chatBody.scrollTop = el.chatBody.scrollHeight, 30);
}

function formatTime(ts){
  const d = new Date(ts);
  return d.toLocaleString();
}

function escapeHtml(s){
  return (s||'').replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;').replaceAll('\\n','<br>');
}

// send message
el.sendBtn.addEventListener('click', sendMsg);
el.messageInput.addEventListener('keydown', (e)=>{ if(e.key==='Enter' && !e.shiftKey) { e.preventDefault(); sendMsg(); }});

function sendMsg(){
  const text = el.messageInput.value.trim();
  if(!text) return;
  if(!selectedConvId){
    // create a quick chat
    const id = 'c-' + Date.now();
    const conv = {id, name: 'You (Draft)', avatar: 'Y', last: text, messages:[{id:'m-'+Date.now(), who:'me', text, t:Date.now()}]};
    DATA.conversations.unshift(conv);
    selectedConvId = id;
    saveData();
    renderConversations();
    selectConversation(id);
  } else {
    const c = DATA.conversations.find(x=>x.id===selectedConvId);
    c.messages.push({id:'m-'+Date.now(), who:'me', text, t:Date.now()});
    c.last = text;
    saveData();
    renderMessages(c);
    renderConversations();
    // simulate reply
    simulateReply(c);
  }
  el.messageInput.value = '';
}

function simulateReply(conv){
  // tiny simulated bot reply (for demo)
  setTimeout(()=>{
    const reply = {id:'m-'+Date.now(), who:'them', text:'(auto-reply) Got your message!', t:Date.now()};
    conv.messages.push(reply);
    conv.last = reply.text;
    saveData();
    if(conv.id === selectedConvId) renderMessages(conv);
    renderConversations();
  }, 900 + Math.random()*1400);
}

// new chat
el.newChatBtn.addEventListener('click', ()=>{
  const name = prompt('New conversation name?') || 'New friend';
  const id = 'c-'+Date.now();
  const conv = {id, name, avatar: initials(name), last:'', messages:[]};
  DATA.conversations.unshift(conv);
  saveData();
  renderConversations();
  selectConversation(id);
});

// search
el.contactSearch.addEventListener('input', (e)=> renderConversations(e.target.value));

// sticky note auto-save
el.sticky.textContent = DATA.stickyNote || '';
el.sticky.addEventListener('input', ()=>{
  DATA.stickyNote = el.sticky.textContent;
  saveData();
});

// poll widgets
function renderPoll(){
  el.pollQuestion.value = DATA.poll.question || '';
  el.pollOptions.innerHTML = '';
  DATA.poll.options.forEach((o,i)=>{
    const lab = document.createElement('label');
    lab.className='opt';
    lab.innerHTML = '<input type="radio" name="poll" value="'+i+'" /> ' + o.label + ' <span class="tiny" style="margin-left:8px">('+o.votes+')</span>';
    el.pollOptions.appendChild(lab);
  });
  renderPollResult();
}
function renderPollResult(){
  const total = DATA.poll.total || 0;
  el.pollResult.innerHTML = DATA.poll.options.map(o=>{
    const pct = total ? Math.round((o.votes/total)*100) : 0;
    return '<div style="margin-bottom:6px"><div class="tiny">'+escapeHtml(o.label)+' — '+pct+'% ('+o.votes+')</div><div class="progress"><i style="width:'+pct+'%"></i></div></div>';
  }).join('');
}

el.voteBtn.addEventListener('click', ()=>{
  const sel = document.querySelector('input[name="poll"]:checked');
  if(!sel) return alert('Pick an option first');
  const idx = Number(sel.value);
  DATA.poll.options[idx].votes += 1;
  DATA.poll.total = (DATA.poll.total||0)+1;
  saveData(); renderPoll(); 
});
el.addOptBtn.addEventListener('click', ()=>{
  const label = prompt('Option label?');
  if(!label) return;
  DATA.poll.options.push({label, votes:0});
  saveData(); renderPoll();
});
document.getElementById('pollQuestion').addEventListener('change', (e)=>{
  DATA.poll.question = e.target.value;
  saveData();
});

// attach file (basic: insert link to file in chat via local blob URL)
el.attachBtn.addEventListener('click', ()=> el.fileInput.click());
el.fileInput.addEventListener('change', async (e)=>{
  const f = e.target.files[0];
  if(!f) return;
  const url = URL.createObjectURL(f);
  const text = '[file] ' + f.name + ' (local)';
  if(!selectedConvId){
    alert('Select a conversation or create one first.');
    return;
  }
  const c = DATA.conversations.find(x=>x.id===selectedConvId);
  c.messages.push({id:'m-'+Date.now(), who:'me', text, t:Date.now(), file:{name:f.name, url}});
  c.last = text;
  saveData(); renderMessages(c); renderConversations();
});

// clear local data
el.clearBtn.addEventListener('click', ()=>{
  if(confirm('Clear all Tambayan local data? This cannot be undone.')) {
    localStorage.removeItem('tambayan_data_v1');
    DATA = JSON.parse(JSON.stringify(defaultData));
    selectedConvId = null;
    el.chatBody.innerHTML = '<div class="tiny" id="emptyHint" style="text-align:center;color:var(--muted)">No conversation selected — pick or create one on the left.</div>';
    renderConversations(); renderPoll();
    saveData();
  }
});

// mini emoji menu
el.emojiBtn.addEventListener('click', (e)=>{
  const m = el.emojiMenu;
  m.style.display = m.style.display==='none' ? 'block' : 'none';
  const rect = e.target.getBoundingClientRect();
  m.style.left = (rect.left) + 'px';
  m.style.top = (rect.top - 60) + 'px';
});
document.querySelectorAll('.emojiOpt').forEach(b=>{
  b.addEventListener('click', ()=> {
    el.messageInput.value += b.textContent;
    el.emojiMenu.style.display='none';
    el.messageInput.focus();
  });
});

// utils
function initials(name){
  return name.split(' ').map(s=>s[0]||'').slice(0,2).join('').toUpperCase();
}

// Load initial
renderConversations();
renderPoll();
if(DATA.conversations.length) selectConversation(DATA.conversations[0].id);

// show saved messages if selected
if(selectedConvId){
  const c = DATA.conversations.find(x=>x.id===selectedConvId);
  if(c) renderMessages(c);
}

function saveAndRender(){
  saveData();
  renderConversations(el.contactSearch.value);
}

// small helper to show message bubbles with file links
function renderMessages(conv){
  el.chatBody.innerHTML = '';
  if(!conv.messages.length){
    el.chatBody.innerHTML = '<div class="tiny" style="margin:auto;color:var(--muted)">No messages yet — say hi 👋</div>';
    return;
  }
  conv.messages.forEach(m=>{
    const row = document.createElement('div');
    row.className = 'msg-row ' + (m.who==='me' ? 'me' : '');
    const bubble = document.createElement('div');
    bubble.className = 'msg-bubble ' + (m.who==='me' ? 'me' : '');
    if(m.file){
      const a = document.createElement('a');
      a.href = m.file.url;
      a.textContent = '📎 ' + m.file.name;
      a.target = "_blank";
      a.style.color = 'inherit';
      bubble.appendChild(a);
      bubble.appendChild(document.createElement('br'));
    }
    const txt = document.createElement('div');
    txt.innerHTML = escapeHtml(m.text).replace(/\\n/g,'<br>');
    bubble.appendChild(txt);
    const time = document.createElement('div');
    time.className='time';
    time.textContent = formatTime(m.t);
    bubble.appendChild(time);
    row.appendChild(bubble);
    el.chatBody.appendChild(row);
  });
  setTimeout(()=> el.chatBody.scrollTop = el.chatBody.scrollHeight, 20);
  // update header last
  el.chatStatus.textContent = 'Active • online';
}

// small autosave interval
setInterval(()=>{ saveData(); }, 5000);

</script>
</body>
</html>
