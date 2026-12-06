<!DOCTYPE html>
<html 语言=“zh-CN”>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="format-detection" content="telephone=no">
<meta name="theme-color" content="#dceeff">
<title>今天也没飞升·初始境界抽取</title>
<style>
  :root{
    --blue-50:#f5faff;
    --blue-100:#e8f4ff;
    --blue-200:#cbe4ff;
    --blue-300:#a8d2ff;
    --blue-500:#4a9eeb;
    --blue-600:#2b7fd4;
    --blue-700:#1d5fa3;
    --ink:#1c3d5a;
    --ink-soft:#5c7d99;
    --ink-light:#8fabc4;
  }

  *{ box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  html,body{ margin:0; padding:0; }

  body{
    font-family:-apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB",
                "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
    color:var(--ink);
    background-color:#e8f4ff;
    background-image:
      radial-gradient(circle at 18% 0%, #f7fcff 0%, rgba(247,252,255,0) 55%),
      radial-gradient(circle at 88% 12%, #d8ecff 0%, rgba(216,236,255,0) 52%),
      linear-gradient(170deg, #eef7ff 0%, #dceeff 52%, #cfe6ff 100%);
    background-attachment:fixed;
    min-height:100vh;
    padding:0 14px 46px;
    -webkit-font-smoothing:antialiased;
    touch-action:manipulation;
  }

  .app{ max-width:480px; margin:0 auto; }

  /* ---------- 头部 ---------- */
  header{ text-align:center; padding:30px 0 18px; }
  header h1{
    margin:0;
    font-size:clamp(23px, 6.4vw, 31px);
    letter-spacing:3px;
    font-weight:900;
    color:var(--blue-700);
    text-shadow:0 2px 0 rgba(255,255,255,.9), 0 6px 18px rgba(43,127,212,.18);
  }
  header .subtitle{
    margin:9px 0 0;
    font-size:clamp(12px, 3.4vw, 14px);
    letter-spacing:5px;
    color:#7aa7cd;
    font-weight:600;
  }

  /* ---------- 卡片 ---------- */
  .card{
    background:rgba(255,255,255,.9);
    border:1px solid rgba(168,210,255,.8);
    border-radius:20px;
    padding:20px 18px;
    margin-bottom:16px;
    box-shadow:0 10px 26px rgba(74,158,235,.13);
    -webkit-backdrop-filter:blur(6px);
    backdrop-filter:blur(6px);
    animation:fadeIn .4s ease both;
  }

  .card-title{
    display:flex; align-items:center; gap:9px;
    font-size:16px; font-weight:800; color:var(--blue-700);
    letter-spacing:1px; margin-bottom:8px;
  }
  .dot{
    width:8px; height:8px; border-radius:50%;
    background:linear-gradient(135deg,#6cb8f7,#2b7fd4);
    box-shadow:0 0 0 4px rgba(74,158,235,.16);
    flex:0 0 auto;
  }

  .hint{
    margin:0 0 14px;
    font-size:13px; color:var(--ink-light); line-height:1.7;
  }

  /* ---------- 输入框 ---------- */
  .input{
    width:100%;
    padding:14px 16px;
    border-radius:14px;
    border:1.5px solid var(--blue-200);
    background:#f8fcff;
    font-size:16px;
    color:var(--ink);
    outline:none;
    transition:border-color .2s, box-shadow .2s, background .2s;
    font-family:inherit;
  }
  .input::placeholder{ color:#a9c2d8; }
  .input:focus{
    border-color:var(--blue-500);
    background:#ffffff;
    box-shadow:0 0 0 4px rgba(74,158,235,.15);
  }

  /* ---------- 按钮 ---------- */
  .btn{
    display:block;
    width:100%;
    padding:14px;
    border:none;
    border-radius:14px;
    background:linear-gradient(135deg,#63b3f5,#2b7fd4);
    color:#fff;
    font-size:17px;
    font-weight:700;
    letter-spacing:2px;
    font-family:inherit;
    cursor:pointer;
    transition:transform .15s, box-shadow .2s, background .2s;
    box-shadow:0 7px 18px rgba(43,127,212,.3);
    -webkit-user-select:none; user-select:none;
  }
  .btn:active:not(:disabled){ transform:translateY(1px) scale(.99); }
  .btn:disabled{
    background:#c9dcec;
    color:#f2f8ff;
    box-shadow:none;
    cursor:not-allowed;
  }

  .tip{
    min-height:18px;
    margin:10px 0 0;
    font-size:13px;
    color:#e0762a;
    text-align:center;
    line-height:1.5;
  }

  /* ---------- 种族选择 ---------- */
  .race-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:12px;
  }
  .race-item{
    border:1.5px solid var(--blue-200);
    background:#f7fbff;
    border-radius:16px;
    padding:16px 8px 13px;
    text-align:center;
    cursor:pointer;
    transition:transform .18s, border-color .18s, background .18s, box-shadow .18s;
    -webkit-user-select:none; user-select:none;
  }
  .race-item .ri-icon{ font-size:26px; line-height:1; }
  .race-item .ri-name{
    margin-top:8px;
    font-weight:800;
    font-size:16px;
    color:var(--blue-700);
    letter-spacing:2px;
  }
  .race-item .ri-desc{
    margin-top:4px;
    font-size:11px;
    color:#9bb8d2;
    letter-spacing:1px;
  }
  .race-item.selected{
    border-color:var(--blue-500);
    background:linear-gradient(150deg,#eaf4ff,#d3e9ff);
    box-shadow:0 6px 16px rgba(74,158,235,.24);
    transform:translateY(-2px);
  }
  .race-item.selected .ri-name{ color:var(--blue-600); }

  /* ---------- 用户信息条 ---------- */
  .user-line{
    display:flex; flex-wrap:wrap; gap:8px;
    margin:4px 0 6px;
  }
  .chip{
    font-size:12.5px;
    padding:5px 11px;
    border-radius:999px;
    background:linear-gradient(135deg,#eaf4ff,#dbeaff);
    color:#3d7cb5;
    border:1px solid #cfe6ff;
    font-weight:600;
    letter-spacing:.5px;
  }
  .chip.name{ color:var(--blue-700); font-weight:800; }
  .chip.warn{ background:linear-gradient(135deg,#fff1e2,#ffe4c9); color:#c9741f; border-color:#ffdcb8; }

  /* ---------- 转盘 ---------- */
  .wheel-stage{
    position:relative;
    width:min(340px, 78vw);
    aspect-ratio:1 / 1;
    margin:18px auto 6px;
  }
  .wheel-rotor{
    position:absolute; inset:0;
    transform:rotate(0deg);
    transition:transform 4.2s cubic-bezier(.16,.72,.18,1);
    will-change:transform;
  }
  .wheel-rotor canvas{ display:block; width:100%; height:100%; }

  .pointer{
    position:absolute;
    top:-7px; left:50%;
    transform:translateX(-50%);
    width:0; height:0;
    border-left:11px solid transparent;
    border-right:11px solid transparent;
    border-top:21px solid #ff9d3c;
    z-index:6;
    pointer-events:none;
    filter:drop-shadow(0 3px 4px rgba(255,157,60,.45));
  }

  .wheel-hub{
    position:absolute;
    left:50%; top:50%;
    transform:translate(-50%,-50%);
    width:38%;
    aspect-ratio:1 / 1;
    border-radius:50%;
    background:linear-gradient(145deg,#ffffff,#f0f8ff);
    box-shadow:0 8px 24px rgba(43,127,212,.22), inset 0 0 0 3px #e3f1ff;
    display:flex; align-items:center; justify-content:center;
    font-size:clamp(21px, 7.2vw, 32px);
    font-weight:900;
    color:#1d5fa3;
    z-index:4;
    pointer-events:none;
    font-variant-numeric:tabular-nums;
    letter-spacing:.5px;
  }

  /* ---------- 结果 ---------- */
  .result-box{
    margin-top:16px;
    padding:14px 12px;
    border-radius:16px;
    background:linear-gradient(140deg,#eef7ff,#dceeff);
    border:1px dashed #a8d2ff;
    text-align:center;
    animation:popIn .42s cubic-bezier(.2,1.4,.5,1) both;
  }
  .rb-top{ font-size:12.5px; color:#7ba3c9; letter-spacing:3px; }
  .rb-realm{
    font-size:clamp(23px, 7vw, 29px);
    font-weight:900;
    color:#1d5fa3;
    margin:7px 0 6px;
    letter-spacing:4px;
    text-shadow:0 2px 0 rgba(255,255,255,.9);
  }
  .rb-detail{ font-size:12.5px; color:#6a8fab; letter-spacing:.5px; }

  /* ---------- 历史记录 ---------- */
  .history-list{ margin-top:6px; }
  .empty{
    text-align:center;
    color:#a9c2d8;
    font-size:13.5px;
    padding:20px 0;
    margin:0;
    letter-spacing:2px;
  }
  .h-item{
    background:linear-gradient(135deg,#f8fcff,#eef6ff);
    border:1px solid #dcecff;
    border-radius:14px;
    padding:12px 14px;
    margin-bottom:10px;
    animation:fadeIn .35s ease both;
  }
  .h-item:last-child{ margin-bottom:0; }
  .h-top{
    display:flex; flex-wrap:wrap; align-items:center;
    gap:6px; margin-bottom:7px;
  }
  .h-name{ font-weight:800; color:var(--blue-700); font-size:15px; letter-spacing:.5px; }
  .h-race{
    background:#e3f1ff; color:#3d8fd8;
    border-radius:6px; padding:1px 7px; font-size:11.5px; font-weight:600;
  }
  .h-no{
    background:#eaf4ff; color:#5b8cb8;
    border-radius:6px; padding:1px 7px; font-size:11.5px; font-weight:600;
  }
  .h-time{
    margin-left:auto; font-size:11.5px; color:#9bb8d2;
    font-variant-numeric:tabular-nums;
  }
  .h-bottom{ display:flex; align-items:baseline; gap:10px; }
  .h-val{ font-size:13px; color:var(--ink-soft); font-variant-numeric:tabular-nums; }
  .h-realm{ font-weight:900; color:#2b7fd4; font-size:16px; letter-spacing:2px; }

  /* ---------- 工具类 ---------- */
  .hide{ display:none !important; }

  @keyframes fadeIn{
    from{ opacity:0; transform:translateY(7px); }
    to{ opacity:1; transform:translateY(0); }
  }
  @keyframes popIn{
    from{ opacity:0; transform:scale(.92); }
    to{ opacity:1; transform:scale(1); }
  }

  @media (max-width:360px){
    .card{ padding:16px 14px; border-radius:17px; }
    .race-item{ padding:13px 6px 11px; }
    .race-item .ri-icon{ font-size:22px; }
  }
</style>
</head>
<body>

<div class="app">
  <header>
    <h1>今天也没飞升</h1>
    <p class="subtitle">初始境界抽取</p>
  </header>

  <!-- 第一步：姓名 -->
  <section class="card" id="step1">
    <div class="card-title"><span class="dot"></span>道号登记</div>
    <p class="hint">请填写你的姓名，作为本次抽取的身份凭证。</p>
    <input id="nameInput" class="input" type="text" maxlength="12"
           placeholder="请输入姓名" autocomplete="off" autocorrect="off"
           autocapitalize="off" spellcheck="false">
    <button class="btn" id="toRaceBtn" style="margin-top:14px;">下一步</button>
    <p class="tip" id="tip1"></p>
  </section>

  <!-- 第二步：种族 -->
  <section class="card hide" id="step2">
    <div class="card-title"><span class="dot"></span>选择种族</div>
    <p class="hint">种族一经选定不可修改，请慎重抉择。</p>
    <div class="race-grid" id="raceGrid">
      <div class="race-item" data-race="人族">
        <div class="ri-icon">👤</div>
        <div class="ri-name">人族</div>
        <div class="ri-desc">灵台清明</div>
      </div>
      <div class="race-item" data-race="妖族">
        <div class="ri-icon">🐯</div>
        <div class="ri-name">妖族</div>
        <div class="ri-desc">血脉冲霄</div>
      </div>
      <div class="race-item" data-race="鬼族">
        <div class="ri-icon">👻</div>
        <div class="ri-name">鬼族</div>
        <div class="ri-desc">阴煞入体</div>
      </div>
      <div class="race-item" data-race="魔族">
        <div class="ri-icon">😈</div>
        <div class="ri-name">魔族</div>
        <div class="ri-desc">魔焰滔天</div>
      </div>
    </div>
    <button class="btn" id="confirmRaceBtn" disabled style="margin-top:16px;">确认选择</button>
    <p class="tip" id="tip2"></p>
  </section>

  <!-- 第三步：转盘 -->
  <section class="card hide" id="step3">
    <div class="card-title"><span class="dot"></span>境界抽取</div>
    <div class="user-line">
      <span class="chip name" id="chipName">—</span>
      <span class="chip" id="chipRace">—</span>
      <span class="chip" id="chipLeft">剩余 2 次</span>
    </div>

    <div class="wheel-stage">
      <div class="pointer"></div>
      <div class="wheel-rotor" id="rotor">
        <canvas id="wheel"></canvas>
      </div>
      <div class="wheel-hub" id="hub">—</div>
    </div>

    <button class="btn" id="spinBtn" style="margin-top:10px;">开始抽取</button>

    <div class="result-box hide" id="resultBox">
      <div class="rb-top">本 次 境 界</div>
      <div class="rb-realm" id="rbRealm">—</div>
      <div class="rb-detail" id="rbDetail">—</div>
    </div>
  </section>

  <!-- 历史记录 -->
  <section class="card" id="historyCard">
    <div class="card-title"><span class="dot"></span>抽取记录</div>
    <div class="history-list" id="historyList">
      <p class="empty">暂无记录</p>
    </div>
  </section>
</div>

<script>
(function () {
  'use strict';

  /* =====================================================
     常量与全局状态
     ===================================================== */
  var STORE_KEY   = 'jrymf_xiuzhen_v1';
  var MAX_DRAWS   = 2;
  var TOTAL_VALUE = 700;
  var SPIN_MS     = 4200;

  var db = { users: {} };   // { users: { 姓名: { race, draws:[{value,realm,time,ts}] } } }

  var currentName  = '';
  var selectedRace = '';
  var spinning     = false;
  var rotorRotation = 0;

  /* =====================================================
     DOM
     ===================================================== */
  function $(id) { return document.getElementById(id); }

  var step1          = $('step1');
  var step2          = $('step2');
  var step3          = $('step3');
  var nameInput      = $('nameInput');
  var toRaceBtn      = $('toRaceBtn');
  var raceGrid       = $('raceGrid');
  var confirmRaceBtn = $('confirmRaceBtn');
  var tip1           = $('tip1');
  var tip2           = $('tip2');
  var chipName       = $('chipName');
  var chipRace       = $('chipRace');
  var chipLeft       = $('chipLeft');
  var rotor          = $('rotor');
  var hub            = $('hub');
  var spinBtn        = $('spinBtn');
  var resultBox      = $('resultBox');
  var rbRealm        = $('rbRealm');
  var rbDetail       = $('rbDetail');
  var historyList    = $('historyList');

  /* =====================================================
     工具函数
     ===================================================== */
  function esc(s) {
    return String(s).replace(/[&<>"']/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
  }

  function pad2(n) { return n < 10 ? '0' + n : '' + n; }

  function formatTime(d) {
    return d.getFullYear() + '年' + pad2(d.getMonth() + 1) + '月' + pad2(d.getDate()) + '日 ' +
           pad2(d.getHours()) + ':' + pad2(d.getMinutes()) + ':' + pad2(d.getSeconds());
  }

  function randInt(min, max) {
    return min + Math.floor(Math.random() * (max - min + 1));
  }

  /* =====================================================
     本地存储（同一设备永久保留，无法清空）
     ===================================================== */
  function loadDB() {
    try {
      var raw = localStorage.getItem(STORE_KEY);
      if (!raw) return;
      var parsed = JSON.parse(raw);
      if (parsed && typeof parsed === 'object' && parsed.users && typeof parsed.users === 'object') {
        db = { users: parsed.users };
      }
    } catch (e) {
      // 存储不可用或数据损坏时，退回内存态，保证页面不崩
      db = { users: {} };
    }
  }

  function saveDB() {
    try {
      localStorage.setItem(STORE_KEY, JSON.stringify(db));
    } catch (e) {
      // 忽略：隐私模式或配额不足时不影响本次使用
    }
  }

  /* =====================================================
     境界换算
     ===================================================== */
  function getRealm(v) {
    if (v < 25)  return '炼气初期';
    if (v < 50)  return '炼气中期';
    if (v < 75)  return '炼气后期';
    if (v < 100) return '炼气巅峰';
    if (v < 170) return '筑基初期';
    if (v < 240) return '筑基中期';
    if (v < 310) return '筑基后期';
    if (v < 400) return '筑基巅峰';
    if (v < 500) return '金丹初期';
    if (v < 600) return '金丹中期';
    return '金丹后期';
  }

  /* =====================================================
     加权随机
     0~100  : 30%
     100~400: 45%
     400~600: 20%
     600~700: 5%
     ===================================================== */
  function weightedValue() {
    var r = Math.random();
    if (r < 0.30) return randInt(0, 99);      // [0, 100)
    if (r < 0.75) return randInt(100, 399);   // [100, 400)
    if (r < 0.95) return randInt(400, 599);   // [400, 600)
    return randInt(600, 700);                 // [600, 700]
  }

  /* =====================================================
     绘制转盘
     ===================================================== */
  function drawWheel() {
    var canvas = $('wheel');
    if (!canvas || !canvas.getContext) return;

    var dpr = Math.min(window.devicePixelRatio || 1, 3);
    var S = 360;

    canvas.width  = Math.round(S * dpr);
    canvas.height = Math.round(S * dpr);

    var ctx = canvas.getContext('2d');
    if (!ctx) return;

    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, S, S);

    var cx = S / 2, cy = S / 2, R = S / 2 - 2;

    // 底盘
    var grd = ctx.createRadialGradient(cx, cy, R * 0.45, cx, cy, R);
    grd.addColorStop(0,    '#ffffff');
    grd.addColorStop(0.70, '#eef7ff');
    grd.addColorStop(1,    '#cbe4ff');

    ctx.beginPath();
    ctx.arc(cx, cy, R, 0, Math.PI * 2);
    ctx.fillStyle = grd;
    ctx.fill();

    // 外圈描边
    ctx.beginPath();
    ctx.arc(cx, cy, R - 1.5, 0, Math.PI * 2);
    ctx.strokeStyle = '#a8d2ff';
    ctx.lineWidth = 2.5;
    ctx.stroke();

    // 刻度
    for (var v = 0; v <= TOTAL_VALUE; v += 25) {
      var ang = -Math.PI / 2 + (v / TOTAL_VALUE) * Math.PI * 2;
      var major = (v % 100 === 0);
      var r1 = R - 5;
      var r2 = major ? R - 28 : R - 17;

      ctx.beginPath();
      ctx.moveTo(cx + Math.cos(ang) * r1, cy + Math.sin(ang) * r1);
      ctx.lineTo(cx + Math.cos(ang) * r2, cy + Math.sin(ang) * r2);
      ctx.strokeStyle = major ? '#3d8fd8' : '#a9cff0';
      ctx.lineWidth = major ? 3 : 1.4;
      ctx.lineCap = 'round';
      ctx.stroke();
    }

    // 数字标签
    ctx.font = 'bold 14px -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';

    for (var t = 0; t < TOTAL_VALUE; t += 100) {
      var a2 = -Math.PI / 2 + (t / TOTAL_VALUE) * Math.PI * 2;
      var rr = R - 44;
      var x = cx + Math.cos(a2) * rr;
      var y = cy + Math.sin(a2) * rr;
      ctx.fillStyle = (t === 0) ? '#2b7fd4' : '#6b98c2';
      ctx.fillText(String(t), x, y);
    }

    // 内圈装饰
    ctx.beginPath();
    ctx.arc(cx, cy, R * 0.42, 0, Math.PI * 2);
    ctx.strokeStyle = 'rgba(168,210,255,.65)';
    ctx.lineWidth = 1.5;
    ctx.stroke();
  }

  /* =====================================================
     转盘旋转
     ===================================================== */
  function rotateToValue(value) {
    // 指针在正上方（0 度位置），数值 v 对应顺时针角度 (v/700)*360
    // 因此需要把转盘逆时针旋转对应角度
    var offset = -(value / TOTAL_VALUE) * 360;
    var target = offset;
    var minTarget = rotorRotation - 360 * 5;   // 至少再转 5 圈

    while (target > minTarget) {
      target -= 360;
    }

    rotorRotation = target;
    rotor.style.transform = 'rotate(' + target + 'deg)';
  }

  function setRotorInstant(value) {
    var offset = -(value / TOTAL_VALUE) * 360;
    rotorRotation = offset;
    rotor.style.transition = 'none';
    rotor.style.transform = 'rotate(' + offset + 'deg)';
    // 强制重排，恢复过渡动画
    void rotor.offsetWidth;
    rotor.style.transition = '';
  }

  /* =====================================================
     步骤切换
     ===================================================== */
  function showStep(n) {
    step1.classList.toggle('hide', n !== 1);
    step2.classList.toggle('hide', n !== 2);
    step3.classList.toggle('hide', n !== 3);
  }

  /* =====================================================
     第一步：提交姓名
     ===================================================== */
  function handleNameNext() {
    var name = nameInput.value.replace(/\s+/g, ' ').trim();

    if (!name) {
      tip1.textContent = '请先填写你的姓名。';
      nameInput.focus();
      return;
    }
    if (name.length > 12) {
      tip1.textContent = '姓名太长啦，最多 12 个字。';
      return;
    }
    tip1.textContent = '';
    currentName = name;

    var u = db.users[name];

    if (u && u.race) {
      // 老用户：种族已锁定，直接进入抽取
      selectedRace = u.race;
      enterStep3();
    } else {
      // 新用户：进入种族选择
      selectedRace = '';
      confirmRaceBtn.disabled = true;
      var items = raceGrid.querySelectorAll('.race-item');
      for (var i = 0; i < items.length; i++) items[i].classList.remove('selected');
      tip2.textContent = '';
      showStep(2);
    }
  }

  /* =====================================================
     第二步：种族选择
     ===================================================== */
  function handleRaceClick(e) {
    var item = e.target.closest ? e.target.closest('.race-item') : null;
    if (!item) return;

    var items = raceGrid.querySelectorAll('.race-item');
    for (var i = 0; i < items.length; i++) items[i].classList.remove('selected');

    item.classList.add('selected');
    selectedRace = item.getAttribute('data-race');
    confirmRaceBtn.disabled = false;
    tip2.textContent = '';
  }

  function handleRaceConfirm() {
    if (!selectedRace) {
      tip2.textContent = '请先选择一个种族。';
      return;
    }
    if (!currentName) {
      showStep(1);
      return;
    }

    var u = db.users[currentName];
    if (!u) {
      u = { race: selectedRace, draws: [] };
      db.users[currentName] = u;
    } else {
      u.race = selectedRace;
    }
    saveDB();

    enterStep3();
  }

  /* =====================================================
<!DOCTYPE html>
     ===================================================== */
函数 进入步骤3() {
是 u= db。用户[当前名称];
    如果!u {
显示步骤(1);
      返回；
    }

chipName。
芯片竞赛。

    // 恢复上一次抽到的数值显示（不重置为 —）
    如果 (u.绘制 && u.绘制.长度 > 0) {
      是 最后= u.绘制[u.绘制.长度 - 1];
中心节点。
      设置转子瞬间值(最后。价值);
      显示结果(最后，u。绘制.长度);
    } 否则 {
中心节点。
resultBox。
      设置转子瞬间值(0);
    }

    刷新旋钮();
    显示步骤(3);
  }

  /* =====================================================
     抽取按钮状态
     ===================================================== */
  函数 刷新旋钮() {
    是 u= db。用户[当前名称];
    是 已使用 = (u && u.绘制) ? u.绘制.长度 : 0;
    是 左= MAX_DRAWS - 已使用；
    如果 (左 <0)left =0;

chipLeft。
chipLeft。

    如果 (旋转) {
      spinBtn.残疾 = 真实;
      spinBtn.文本内容 = '天机推演中…';
      返回；
    }

    如果 (左 <=0) {
      spinBtn.残疾 = 真实;
      spinBtn.文本内容 = '抽取次数已用完';
    } 否则 {
      spinBtn.残疾 = 虚假;
      spinBtn.文本内容 = '开始抽取（剩余 '+ 左侧 +' 次）';
    }
  }

  /* =====================================================
     结果展示
     ===================================================== */
  函数 显示结果(绘制, 不) {
    rbRealm.文本内容= 绘制。领域;
    rbDetail.文本内容 = '修为值 '+ 绘制。价值 + ' · 第 '+ 否 +' 次抽取 · '+ 绘制。时间;
    resultBox.classList.移除(‘隐藏’);
    // 重播动画
    resultBox.风格.动画 = ‘无’;
    无效resultBox。offsetWidth;
    resultBox.风格.动画 = '';
  }

  /* =====================================================
     执行抽取
     ===================================================== */
  函数 doSpin() {
    如果 (旋转) 返回;

    是 u= db。用户[当前名称];
    如果 (!u || !u。比赛) {
      显示步骤(1);
      返回；
    }
    如果 (!u.绘制) u.绘制 = [];
    如果 (u.绘制.长度 >= MAX_DRAWS) {
      刷新旋钮();
      返回；
    }

    spinning = 真实;
    刷新旋钮();
    resultBox.classList.添加(‘隐藏’);

    是 价值 = 加权值();
    hub.文本内容 = '···';

    rotateToValue(价值);

    window.setTimeout(函数 () {
      是 领域 = 获取领域(价值);
      是 现在 = 新日期();
      是 绘制 = {
        价值：价值，
        领域：领域，
        时间: 格式化时间(现在),
        ts：now.getTime()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts：now.获取时间()ts: now.获取时间()
      };

      u.绘制.推动(绘制);
      保存数据库();

      // 抽取结束后转盘中心保留数字，绝不变成 ---
中心节点。

      显示结果(绘制，u.绘制.长度);
renderHistory();

      spinning = 虚假;
      刷新旋钮();
    }，SPIN_MS +150);
  }

  /* =====================================================
     历史记录渲染
     ===================================================== */
  函数 renderHistory() {
    是 items = [];

    Object.钥匙(db.用户).forEach(函数 (名称) {
      是 u= db。用户[名称];
      如果 (!u || !u。绘制) 返回;
      u.绘制.forEach(函数 (d, i) {
        items.推动({
          名称：名称，
          比赛: u.比赛 || '—',
          不: i +1,
          价值: d.价值,
          领域: d.领域,
          时间: d.时间,
ts: d.ts || 0
        });
      });
    });

    如果 (项目。长度 === 0) {
historyList。
      返回；
    }

    项目。分类(函数 (a, b) { 返回 b.ts- a.ts; });

    是 html = '';
    对于 (是 i = 0; i < items。长度; i++) {
      是 it = items[i];
      html +=
        '<div class="h-item">' +
          '<div class="h-top">' +
            '<span class="h-name">' + esc(it.名称) + '</span>' +
            '<span class="h-race">' + esc(it.比赛) + '</span>' +
            '<span class="h-no">第 ' + it.不 + ' 次</span>' +
            '<span class="h-time">' + esc(it.时间) + '</span>' +
          '</div>' +
          '<div class="h-bottom">' +
            '<span class="h-val">修为 ' + it.价值 + '</span>' +
            '<span class="h-realm">' + esc(it.领域) + '</span>' +
          '</div>' +
        '</div>';
    }
historyList。
  }

  /* =====================================================
     事件绑定
     ===================================================== */
  toRaceBtn.addEventListener('click', handleNameNext);

  nameInput.addEventListener('keydown', function (e) {
    if (e.key === 'Enter' || e.keyCode === 13) {
      e.preventDefault();
      handleNameNext();
    }
  });

  raceGrid.addEventListener('click', handleRaceClick);
  confirmRaceBtn.addEventListener('click', handleRaceConfirm);
  spinBtn.addEventListener('click', doSpin);

  /* =====================================================
     启动
     ===================================================== */
  function init() {
    loadDB();
    drawWheel();
    renderHistory();
    showStep(1);
    nameInput.focus();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }

  // 避免某些内置浏览器旋转屏幕后 canvas 模糊
  window.addEventListener('orientationchange', function () {
    window.setTimeout(drawWheel, 260);
  });

})();
</script>
</body>
</html># -
