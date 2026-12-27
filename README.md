<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="JARVIS">
<title>J.A.R.V.I.S.</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root { --cyan: #00c8ff; --text: #e0faff; }
html, body { height: 100%; background: #020d16; color: var(--text); font-family: 'Share Tech Mono', monospace; overflow: hidden; }
body::before { content: ''; position: fixed; inset: 0; background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,200,255,0.012) 2px, rgba(0,200,255,0.012) 4px); pointer-events: none; z-index: 100; }
#app { position: fixed; inset: 0; display: flex; flex-direction: column; background: #020d16; }
#header { display: flex; justify-content: space-between; align-items: center; padding: 14px 20px; border-bottom: 1px solid rgba(0,200,255,0.15); flex-shrink: 0; }
#header-title { font-family: 'Orbitron', sans-serif; font-size: 13px; font-weight: 700; letter-spacing: 0.3em; color: var(--cyan); text-shadow: 0 0 14px rgba(0,200,255,0.6); }
#header-status { font-size: 9px; letter-spacing: 0.2em; color: rgba(0,200,255,0.8); animation: pulse 2s ease-in-out infinite; }
@keyframes pulse { 0%,100%{opacity:.5} 50%{opacity:1} }
#reactor-wrap { display: flex; justify-content: center; padding: 16px 0 8px; flex-shrink: 0; filter: drop-shadow(0 0 28px rgba(0,200,255,0.35)); }
@keyframes spin-cw { to { transform: rotate(360deg); } }
@keyframes spin-ccw { to { transform: rotate(-360deg); } }
.ring { transform-origin: 120px 120px; }
.r1 { animation: spin-cw 6s linear infinite; }
.r2 { animation: spin-ccw 4s linear infinite; }
.r3 { animation: spin-cw 3s linear infinite; }
.r4 { animation: spin-ccw 2s linear infinite; }
#chat { flex: 1; overflow-y: auto; padding: 10px 16px; display: flex; flex-direction: column; gap: 12px; -webkit-overflow-scrolling: touch; }
#empty-state { text-align: center; font-size: 10px; letter-spacing: 0.15em; color: rgba(0,200,255,0.4); margin: auto; line-height: 2.2; }
.msg { display: flex; flex-direction: column; gap: 4px; }
.msg.user { align-items: flex-end; }
.msg.assistant { align-items: flex-start; }
.msg-label { font-size: 8px; letter-spacing: 0.3em; color: rgba(0,200,255,0.7); }
.msg-bubble { font-size: 13px; line-height: 1.7; max-width: 88%; padding: 10px 14px; white-space: pre-wrap; overflow-wrap: anywhere; }
.msg.user .msg-bubble { background: rgba(0,100,200,0.22); border: 1px solid rgba(100,200,255,0.32); border-radius: 2px 0 2px 2px; }
.msg.assistant .msg-bubble { background: rgba(0,200,255,0.09); border: 1px solid rgba(0,200,255,0.28); border-radius: 0 2px 2px 2px; }
#input-row { display: flex; gap: 8px; padding: 12px 16px 20px; border-top: 1px solid rgba(0,200,255,0.1); flex-shrink: 0; }
#input-wrap { flex: 1; position: relative; }
#input-wrap::before { content: '›'; position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: rgba(0,200,255,0.5); font-size: 18px; }
#msg-input { width: 100%; background: rgba(0,200,255,0.05); border: 1px solid rgba(0,200,255,0.25); color: var(--text); font-family: 'Share Tech Mono', monospace; font-size: 16px; padding: 11px 12px 11px 30px; outline: none; border-radius: 2px; -webkit-appearance: none; }
#msg-input:focus { border-color: var(--cyan); }
#send-btn { background: rgba(0,200,255,0.1); border: 1px solid rgba(0,200,255,0.35); color: var(--cyan); font-family: 'Orbitron', sans-serif; font-size: 9px; font-weight: 700; letter-spacing: 0.2em; padding: 0 16px; cursor: pointer; border-radius: 2px; }
#footer { display: flex; justify-content: space-between; padding: 8px 20px; font-size: 8px; letter-spacing: 0.18em; color: rgba(0,200,255,0.4); flex-shrink: 0; }
</style>
</head>
<body>
<div id="app">
  <div id="header">
    <div id="header-title">J.A.R.V.I.S.</div>
    <div id="header-status">ONLINE · AWAITING INPUT</div>
  </div>
  <div id="reactor-wrap">
    <svg viewBox="0 0 240 240" width="200" height="200">
      <defs>
        <radialGradient id="core-grad">
          <stop offset="0%" stop-color="#a8f0ff"/>
          <stop offset="40%" stop-color="#00c8ff" stop-opacity="0.9"/>
          <stop offset="100%" stop-color="#0066ff" stop-opacity="0.2"/>
        </radialGradient>
      </defs>
      <g fill="none" stroke-width="1.5" opacity="0.7">
        <circle class="ring r1" cx="120" cy="120" r="110" stroke="#00c8ff" stroke-dasharray="20 8"/>
        <circle class="ring r2" cx="120" cy="120" r="90" stroke="#00c8ff" stroke-dasharray="12 6"/>
        <circle class="ring r3" cx="120" cy="120" r="70" stroke="#00c8ff" stroke-dasharray="8 4"/>
        <circle class="ring r4" cx="120" cy="120" r="50" stroke="#00c8ff" stroke-dasharray="5 5"/>
      </g>
      <circle cx="120" cy="120" r="32" fill="url(#core-grad)" opacity="0.9"/>
      <circle id="core-dot" cx="120" cy="120" r="18" fill="#a8f0ff"/>
      <path d="M98 120H142M109 101L131 139M131 101L109 139" stroke="#a8f0ff" stroke-width="1.5" opacity="0.8"/>
    </svg>
  </div>
  <div id="chat">
    <div id="empty-state">JUST A RATHER VERY INTELLIGENT SYSTEM<br>ALL SYSTEMS NOMINAL · STANDING BY</div>
  </div>
  <div id="input-row">
    <div id="input-wrap">
      <input id="msg-input" type="text" placeholder="Enter command or query..." autocomplete="off">
    </div>
    <button id="send-btn">TRANSMIT</button>
  </div>
  <div id="footer">
    <span>STARK INDUSTRIES · AI DIVISION</span>
    <span>NEURAL CORE v7.3.1</span>
  </div>
</div>
<script>
// Paste your Worker URL here. Never put an API key in this file.
const WORKER_URL = "https://jarvis.kyrylprotsenko67.workers.dev";

const $ = id => document.getElementById(id);
const chat = $('chat'), input = $('msg-input'), btn = $('send-btn');
const rings = document.querySelectorAll('.ring');
const history = [];
let busy = false;

function setProcessing(on) {
  busy = on;
  btn.disabled = input.disabled = on;
  $('header-status').textContent = on ? 'PROCESSING · NEURAL LINK ACTIVE' : 'ONLINE · AWAITING INPUT';
  $('core-dot').setAttribute('fill', on ? '#ff6b35' : '#a8f0ff');
  rings.forEach(r => r.setAttribute('stroke', on ? '#ff6b35' : '#00c8ff'));
}

function addMsg(role, text) {
  $('empty-state').style.display = 'none';
  const wrap = document.createElement('div');
  wrap.className = 'msg ' + role;
  const label = document.createElement('div');
  label.className = 'msg-label';
  label.textContent = role === 'user' ? 'YOU' : 'J.A.R.V.I.S.';
  const bubble = document.createElement('div');
  bubble.className = 'msg-bubble';
  bubble.textContent = text;
  wrap.append(label, bubble);
  chat.appendChild(wrap);
  chat.scrollTop = chat.scrollHeight;
}

async function send() {
  const text = input.value.trim();
  if (!text || busy) return;
  input.value = '';
  addMsg('user', text);
  history.push({ role: 'user', content: text });
  setProcessing(true);
  try {
    const res = await fetch(WORKER_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: history.slice(-20) })
    });
    if (!res.ok) throw new Error('error ' + res.status);
    const data = await res.json();
    const reply = data.choices[0].message.content;
    history.push({ role: 'assistant', content: reply });
    addMsg('assistant', reply);
  } catch (e) {
    history.pop();
    addMsg('assistant', 'Neural link disrupted, Sir. (' + e.message + ')');
  }
  setProcessing(false);
}

btn.onclick = send;
input.onkeydown = e => { if (e.key === 'Enter') send(); };
</script>
</body>
</html>
