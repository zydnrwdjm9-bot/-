# -<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>亞丁風雲：單機試煉</title>
<style>
  * { box-sizing: border-box; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none; }
  html, body {
    margin: 0; padding: 0; width: 100%; height: 100%;
    overflow: hidden; background: #141619; color: #f3efe6;
    font-family: -apple-system, BlinkMacSystemFont, "Noto Sans TC", sans-serif;
    touch-action: none;
  }
  canvas { display: block; width: 100vw; height: 100vh; }

  #startScreen {
    position: fixed; inset: 0; z-index: 30;
    background: radial-gradient(circle at top, #2d261d 0%, #121417 70%);
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    padding: 18px; overflow-y: auto;
  }
  .title { font-size: 26px; font-weight: 800; color: #f5c96b; letter-spacing: 2px; margin: 0 0 6px; text-align: center; }
  .subtitle { font-size: 13px; color: #c7bfb0; margin: 0 0 16px; text-align: center; }
  .class-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
    width: 100%; max-width: 420px; margin-bottom: 16px;
  }
  .class-card {
    background: rgba(255,255,255,0.06); border: 2px solid rgba(245,201,107,0.22);
    border-radius: 14px; padding: 12px; text-align: left; color: #f3efe6;
  }
  .class-card.active { border-color: #f5c96b; background: rgba(245,201,107,0.16); }
  .class-name { font-size: 17px; font-weight: 800; color: #ffe09a; margin-bottom: 4px; }
  .class-desc { font-size: 12px; color: #d7d0c2; line-height: 1.4; }
  .start-btn {
    width: 100%; max-width: 420px; padding: 14px; border: none; border-radius: 14px;
    background: linear-gradient(135deg, #f5c96b, #c98a2c); color: #1b1409;
    font-size: 17px; font-weight: 800; letter-spacing: 1px;
  }

  #hud {
    position: fixed; top: 8px; left: 8px; right: 8px; z-index: 10;
    display: none; justify-content: space-between; align-items: flex-start; gap: 8px;
    pointer-events: none;
  }
  .hud-box {
    background: rgba(15, 18, 22, 0.78); border: 1px solid rgba(245,201,107,0.3);
    border-radius: 12px; padding: 8px 10px; pointer-events: auto;
  }
  .stat-line { font-size: 12px; font-weight: 700; margin-bottom: 4px; display: flex; gap: 6px; align-items: center; }
  .bar { width: 132px; height: 9px; background: #2c2f36; border-radius: 99px; overflow: hidden; margin-bottom: 4px; }
  .bar > div { height: 100%; transition: width 0.1s; }
  .hp-fill { background: linear-gradient(90deg, #c92a2a, #ff6b6b); }
  .mp-fill { background: linear-gradient(90deg, #1c7ed6, #66d9e8); }
  .xp-fill { background: linear-gradient(90deg, #d99b26, #ffe066); }
  .top-btns { display: flex; flex-direction: column; gap: 6px; align-items: flex-end; }
  .mini-btn {
    border: 1px solid rgba(245,201,107,0.45); background: rgba(20, 23, 28, 0.86);
    color: #ffe3a3; border-radius: 10px; padding: 7px 10px; font-size: 12px; font-weight: 700;
  }
  .mini-btn.boss { border-color: #ff6b6b; color: #ffc9c9; background: rgba(88, 20, 20, 0.85); }

  #toast {
    position: fixed; top: 108px; left: 50%; transform: translateX(-50%); z-index: 15;
    background: rgba(15, 17, 20, 0.86); border: 1px solid rgba(245,201,107,0.4);
    color: #ffe8b0; padding: 6px 12px; border-radius: 99px; font-size: 12px;
    white-space: nowrap; max-width: 92vw; overflow: hidden; text-overflow: ellipsis;
    opacity: 0; transition: opacity 0.2s; pointer-events: none;
  }
  #toast.show { opacity: 1; }

  #controls {
    position: fixed; bottom: 14px; left: 14px; right: 14px; z-index: 10;
    display: none; justify-content: space-between; align-items: flex-end; pointer-events: none;
  }
  #joyBase {
    width: 118px; height: 118px; border-radius: 50%;
    background: rgba(255,255,255,0.08); border: 2px solid rgba(255,255,255,0.22);
    position: relative; pointer-events: auto;
  }
  #joyKnob {
    width: 48px; height: 48px; border-radius: 50%;
    background: rgba(245,201,107,0.65); border: 2px solid #fff3cf;
    position: absolute; left: 33px; top: 33px;
  }
  .action-pad {
    display: grid; grid-template-columns: repeat(2, 68px); gap: 10px; pointer-events: auto;
  }
  .act-btn {
    width: 68px; height: 68px; border-radius: 50%;
    border: 2px solid rgba(245,201,107,0.5); background: rgba(24,27,33,0.86);
    color: #fff3d6; font-size: 12px; font-weight: 800; line-height: 1.2;
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    padding: 4px; text-align: center;
  }
  .act-btn.atk {
    grid-column: span 2; width: 146px; height: 58px; border-radius: 30px;
    background: linear-gradient(135deg, #c93b2b, #8f1d14); border-color: #ff9c8f; font-size: 15px;
  }
  .act-sub { font-size: 10px; color: #f5c96b; font-weight: 600; margin-top: 2px; }

  #modal {
    position: fixed; inset: 0; z-index: 25; background: rgba(0,0,0,0.66);
    display: none; justify-content: center; align-items: center; padding: 14px;
  }
  .panel {
    width: 100%; max-width: 420px; max-height: 84vh; overflow-y: auto;
    background: #1c2026; border: 1px solid rgba(245,201,107,0.45);
    border-radius: 16px; padding: 14px;
  }
  .panel-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
  .panel-title { font-size: 17px; font-weight: 800; color: #f5c96b; }
  .close-btn { border: none; background: #343a40; color: #fff; border-radius: 8px; padding: 6px 10px; font-weight: 700; }
  .slot {
    background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.12);
    border-radius: 12px; padding: 10px; margin-bottom: 8px;
  }
  .slot-row { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  .slot-name { font-size: 14px; font-weight: 800; color: #ffe3a3; }
  .slot-meta { font-size: 12px; color: #c7bfb0; margin: 4px 0 8px; line-height: 1.4; }
  .btn-row { display: flex; gap: 6px; flex-wrap: wrap; }
  .p-btn {
    border: none; border-radius: 9px; padding: 8px 10px; font-size: 12px; font-weight: 800;
    background: #f5c96b; color: #1b1409;
  }
  .p-btn.alt { background: #3b5bdb; color: #fff; }
  .p-btn.warn { background: #c92a2a; color: #fff; }
  .p-btn.gray { background: #495057; color: #fff; }
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="startScreen">
  <h1 class="title">亞丁風雲：單機試煉</h1>
  <p class="subtitle">選一個職業出發，打怪掉寶、衝裝拚神兵、挑戰地圖 Boss</p>
  <div class="class-grid" id="classGrid"></div>
  <button class="start-btn" id="startBtn">進入原野</button>
</div>

<div id="hud">
  <div class="hud-box">
    <div class="stat-line"><span id="hudRole">騎士</span><span>Lv.<span id="hudLv">1</span></span><span style="color:#ffd43b">$<span id="hudGold">200</span></span></div>
    <div class="bar"><div class="hp-fill" id="hpBar"></div></div>
    <div class="bar"><div class="mp-fill" id="mpBar"></div></div>
    <div class="bar"><div class="xp-fill" id="xpBar"></div></div>
    <div style="font-size:11px;color:#d0c9bc;">HP <span id="hpTxt"></span> ｜ MP <span id="mpTxt"></span></div>
  </div>
  <div class="top-btns">
    <button class="mini-btn" id="openBagBtn">裝備／衝裝</button>
    <button class="mini-btn boss" id="bossBtn">挑戰 Boss</button>
    <button class="mini-btn" id="townBtn">回營地補血</button>
  </div>
</div>

<div id="toast"></div>

<div id="controls">
  <div id="joyBase"><div id="joyKnob"></div></div>
  <div class="action-pad">
    <button class="act-btn" id="potBtn">喝紅水<span class="act-sub" id="potCnt">x8</span></button>
    <button class="act-btn" id="skillBtn">職業技<span class="act-sub" id="skillCost">MP 12</span></button>
    <button class="act-btn atk" id="atkBtn">攻擊 / 鎖定</button>
  </div>
</div>

<div id="modal">
  <div class="panel">
    <div class="panel-head">
      <div class="panel-title">裝備強化與補給</div>
      <button class="close-btn" id="closeBagBtn">關閉</button>
    </div>
    <div id="bagBody"></div>
  </div>
</div>

<script>
const CLASSES = {
  knight: {
    id: 'knight', name: '騎士', color: '#ff8787',
    desc: '近戰高血防｜技能：衝擊之暈（範圍重擊＋暈眩）',
    hp: 190, mp: 50, atk: 20, def: 10, range: 64, cd: 0.42,
    skillName: '衝擊暈', mpCost: 14, wep: '雙手巨劍', arm: '鎖子重甲'
  },
  elf: {
    id: 'elf', name: '妖精', color: '#8ce99a',
    desc: '遠程射擊｜技能：三重矢（一次連射三支箭）',
    hp: 135, mp: 85, atk: 17, def: 6, range: 225, cd: 0.36,
    skillName: '三重矢', mpCost: 14, wep: '精靈長弓', arm: '葉紋皮甲'
  },
  mage: {
    id: 'mage', name: '法師', color: '#74c0fc',
    desc: '高爆發遠攻｜技能：烈炎爆（大範圍火球高傷）',
    hp: 115, mp: 130, atk: 22, def: 4, range: 210, cd: 0.48,
    skillName: '烈炎爆', mpCost: 20, wep: '星辰法杖', arm: '魔導長袍'
  },
  prince: {
    id: 'prince', name: '王族', color: '#ffd43b',
    desc: '均衡攻守｜技能：王者號令（回血＋短暫加攻）',
    hp: 160, mp: 80, atk: 18, def: 8, range: 72, cd: 0.40,
    skillName: '王者令', mpCost: 16, wep: '黃金權劍', arm: '王室胸甲'
  }
};

const WORLD = { w: 1800, h: 1800, townX: 900, townY: 900, bossX: 1480, bossY: 360 };
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
let selectedClass = 'knight';
let gameStarted = false;
let lastTime = 0;
let toastTimer = null;

const state = {
  player: null,
  enemies: [],
  projectiles: [],
  drops: [],
  texts: [],
  rings: [],
  cam: { x: 900, y: 900 },
  joy: { active: false, id: null, dx: 0, dy: 0 },
  inv: {
    gold: 200,
    potions: 8,
    wepScroll: 2,
    armScroll: 2,
    weapon: null,
    armor: null,
    spareWeapon: null,
    spareArmor: null
  }
};

function makeGear(slot, name, baseStat, safe, plus = 0) {
  return { slot, name, baseStat, safe, plus };
}

function gearPower(g) {
  if (!g) return 0;
  const bonus = g.plus <= g.safe ? g.plus * 4 : g.safe * 4 + (g.plus - g.safe) * 8;
  return g.baseStat + bonus;
}

function showToast(msg) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2200);
}

function addText(x, y, text, color = '#fff') {
