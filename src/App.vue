<template>
  <div class="app">
    <!-- Top Bar -->
    <header class="topbar">
      <div class="brand">♜ <span>GLORY</span> ACADEMY</div>
      <div class="title">
        <div class="small">L3 SOD MULTIPLAYER GAME</div>
        <div class="big">Player 1 vs. Player 2</div>
      </div>
      <button class="gear">⚙</button>
    </header>

    <div class="layout">
      <!-- Sidebar -->
      <aside class="sidebar">
        <button class="nav active">▶ Active Game</button>
        <button class="nav">▦ Post-Match</button>
        <button class="nav">🎓 Puzzles</button>
        <button class="nav">👥 Friends</button>
        <div class="spacer"></div>
        <button class="resign">⛳ Resign</button>
      </aside>

      <!-- Board Area -->
      <main class="board-wrap">
        <div class="board-frame">
          <div class="board">
            <div
              v-for="i in 64"
              :key="i"
              :class="['sq', ((Math.floor((i-1)/8) + (i-1)%8) % 2 === 0) ? 'light' : 'dark']"
            />
          </div>
        </div>

        <!-- Bottom HUD -->
        <div class="hud">
          <div class="player">
            <img src="https://i.pravatar.cc/40" />
            <span>YOU</span>
          </div>
          <div class="clock">
            <div class="time">05:42</div>
            <div class="turn">YOUR TURN</div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
// static UI only – no logic
</script>

<style>
* { box-sizing: border-box; }
body { margin: 0; font-family: Inter, system-ui, Arial; background:#0b1020; }

.app { color:#eaeaf0; }

/* Top Bar */
.topbar{
  height:64px; display:grid; grid-template-columns:1fr auto 1fr;
  align-items:center; padding:0 24px;
  background:linear-gradient(#0f1428,#0a0f1f);
  border-bottom:1px solid #1c2240;
}
.brand{ font-weight:700; letter-spacing:.5px; }
.brand span{ color:#2f6bff; }
.title{ text-align:center; }
.title .small{ font-size:11px; opacity:.7; }
.title .big{ font-size:14px; }
.gear{ justify-self:end; background:#161c34; border:0; color:#fff; width:36px; height:36px; border-radius:8px; }

/* Layout */
.layout{ display:flex; height:calc(100vh - 64px); }

/* Sidebar */
.sidebar{
  width:240px; padding:16px;
  background:linear-gradient(180deg,#0c1226,#070b18);
  border-right:1px solid #1c2240;
  display:flex; flex-direction:column; gap:10px;
}
.nav{
  padding:12px 14px; border-radius:10px; border:0;
  background:transparent; color:#cfd6ff; text-align:left;
}
.nav.active{ background:#2f6bff; color:#fff; }
.spacer{ flex:1; }
.resign{ background:transparent; color:#ff5a5a; border:0; text-align:left; }

/* Board Area */
.board-wrap{
  flex:1; display:flex; flex-direction:column; align-items:center; justify-content: flex-start; padding-top: 36px;
  background:radial-gradient(ellipse at center,#111736,#060a18);
}
.board-frame{
  padding:10px; border-radius:10px;
  background:#5a3a1c; box-shadow:inset 0 0 0 4px #3c2613;
}
.board{
  width:384px; height:384px; display:grid; grid-template-columns:repeat(8,1fr);
}
.sq.light{ background:#f3ecd6; }
.sq.dark{ background:#7a4a28; }

/* Bottom HUD */
.hud{
  margin-top:18px; width:420px; display:flex; justify-content:space-between; align-items:center;
}
.player{ display:flex; align-items:center; gap:8px; }
.player img{ width:40px; height:40px; border-radius:10px; }
.player span{ font-size:12px; background:#2f6bff; padding:2px 6px; border-radius:6px; }
.clock{ text-align:center; }
.time{ background:#2f6bff; padding: 8px 16px; border-radius:12px; font-size:18px; }
.turn{ font-size:11px; margin-top:4px; opacity:.7; }
</style>
