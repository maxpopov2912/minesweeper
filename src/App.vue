<template>
  <div class="page">
    <div class="header">
      <div class="title">Сапёр</div>
      <div class="subtitle">Найди все мины</div>
    </div>

    <div class="stats">
      <div class="stat">
        <div class="stat-val" :class="{ danger: flagsLeft < 0 }">{{ flagsLeft }}</div>
        <div class="stat-label">мин</div>
      </div>
      <div class="stat center">
        <button class="reset-btn" @click="init">{{ statusEmoji }}</button>
      </div>
      <div class="stat right">
        <div class="stat-val">{{ timeStr }}</div>
        <div class="stat-label">время</div>
      </div>
    </div>

    <div class="difficulty">
      <button
        v-for="d in difficulties"
        :key="d.key"
        class="diff-btn"
        :class="{ active: difficulty === d.key }"
        @click="setDifficulty(d.key)"
      >{{ d.label }}</button>
    </div>

    <div class="board" :style="boardStyle">
      <div
        v-for="cell in cells"
        :key="cell.id"
        class="cell"
        :class="cellClass(cell)"
        @click="reveal(cell)"
        @contextmenu.prevent="toggleFlag(cell)"
      >
        <template v-if="cell.revealed">
          <span v-if="cell.mine">💣</span>
          <span v-else-if="cell.count > 0" :class="'n' + cell.count">{{ cell.count }}</span>
        </template>
        <template v-else>
          <span v-if="cell.flagged">🚩</span>
        </template>
      </div>
    </div>

    <div class="banner" v-if="gameOver || won">
      <div class="banner-title" :class="won ? 'win' : 'lose'">
        {{ won ? 'Победа! 🎉' : 'Взрыв! 💥' }}
      </div>
      <div class="banner-sub" v-if="won">{{ timeStr }} · {{ flags }} флагов</div>
      <button class="restart-btn" @click="init">Играть снова</button>
    </div>

    <div class="hint">ПКМ или долгое нажатие — поставить флаг</div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

const difficulties = [
  { key: 'easy',   label: 'Легко',  cols: 9,  rows: 9,  mines: 10 },
  { key: 'medium', label: 'Норм',   cols: 16, rows: 16, mines: 40 },
  { key: 'hard',   label: 'Сложно', cols: 16, rows: 30, mines: 99 },
]

const difficulty = ref('easy')
const cells = ref([])
const gameOver = ref(false)
const won = ref(false)
const started = ref(false)
const seconds = ref(0)
const flags = ref(0)
let timer = null

const cfg = computed(() => difficulties.find(d => d.key === difficulty.value))
const cols = computed(() => cfg.value.cols)
const rows = computed(() => cfg.value.rows)
const totalMines = computed(() => cfg.value.mines)

const flagsLeft = computed(() => totalMines.value - flags.value)
const timeStr = computed(() => {
  const s = Math.min(seconds.value, 999)
  return String(s).padStart(3, '0')
})
const statusEmoji = computed(() => {
  if (won.value) return '😎'
  if (gameOver.value) return '😵'
  return '🙂'
})

const boardStyle = computed(() => ({
  gridTemplateColumns: `repeat(${cols.value}, 1fr)`,
  maxWidth: `${cols.value * 36}px`
}))

function idx(r, c) { return r * cols.value + c }

function init() {
  clearInterval(timer)
  gameOver.value = false
  won.value = false
  started.value = false
  seconds.value = 0
  flags.value = 0

  cells.value = Array.from({ length: rows.value * cols.value }, (_, i) => ({
    id: i,
    row: Math.floor(i / cols.value),
    col: i % cols.value,
    mine: false,
    revealed: false,
    flagged: false,
    count: 0,
    exploded: false,
  }))
}

function placeMines(safeId) {
  const candidates = cells.value.map(c => c.id).filter(id => id !== safeId)
  for (let i = candidates.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [candidates[i], candidates[j]] = [candidates[j], candidates[i]]
  }
  candidates.slice(0, totalMines.value).forEach(id => { cells.value[id].mine = true })

  cells.value.forEach(cell => {
    if (cell.mine) return
    cell.count = neighbors(cell).filter(n => n.mine).length
  })
}

function neighbors(cell) {
  const result = []
  for (let dr = -1; dr <= 1; dr++) {
    for (let dc = -1; dc <= 1; dc++) {
      if (dr === 0 && dc === 0) continue
      const r = cell.row + dr
      const c = cell.col + dc
      if (r >= 0 && r < rows.value && c >= 0 && c < cols.value)
        result.push(cells.value[idx(r, c)])
    }
  }
  return result
}

function reveal(cell) {
  if (gameOver.value || won.value || cell.flagged || cell.revealed) return

  if (!started.value) {
    started.value = true
    placeMines(cell.id)
    timer = setInterval(() => { seconds.value++ }, 1000)
  }

  if (cell.mine) {
    cell.exploded = true
    cell.revealed = true
    cells.value.forEach(c => { if (c.mine) c.revealed = true })
    gameOver.value = true
    clearInterval(timer)
    return
  }

  flood(cell)
  checkWin()
}

function flood(cell) {
  if (cell.revealed || cell.flagged || cell.mine) return
  cell.revealed = true
  if (cell.count === 0) neighbors(cell).forEach(flood)
}

function toggleFlag(cell) {
  if (gameOver.value || won.value || cell.revealed) return
  if (!cell.flagged && flagsLeft.value <= 0) return
  cell.flagged = !cell.flagged
  flags.value += cell.flagged ? 1 : -1
}

function checkWin() {
  const allSafeRevealed = cells.value.every(c => c.mine || c.revealed)
  if (allSafeRevealed) {
    won.value = true
    clearInterval(timer)
    cells.value.forEach(c => { if (c.mine) c.flagged = true })
  }
}

function cellClass(cell) {
  return {
    revealed: cell.revealed,
    hidden: !cell.revealed,
    mine: cell.revealed && cell.mine,
    exploded: cell.exploded,
    flagged: cell.flagged,
  }
}

function setDifficulty(key) {
  difficulty.value = key
  init()
}

onUnmounted(() => clearInterval(timer))
init()
</script>

<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'DM Sans', sans-serif;
  background: #0a0a0f;
  color: #f0ede8;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 40px 16px 80px;
}

.page { width: 100%; max-width: 600px; display: flex; flex-direction: column; align-items: center; gap: 20px; }

.header { text-align: center; }
.title { font-family: 'DM Serif Display', serif; font-size: 42px; line-height: 1; }
.subtitle { font-size: 13px; color: rgba(240,237,232,0.3); margin-top: 4px; letter-spacing: 0.08em; }

.stats { display: flex; align-items: center; justify-content: space-between; width: 100%; max-width: 320px; }
.stat { min-width: 60px; }
.stat.center { text-align: center; }
.stat.right { text-align: right; }
.stat-val { font-family: 'DM Serif Display', serif; font-size: 32px; line-height: 1; }
.stat-val.danger { color: #e8433a; }
.stat-label { font-size: 11px; color: rgba(240,237,232,0.25); text-transform: uppercase; letter-spacing: 0.1em; margin-top: 2px; }

.reset-btn { font-size: 28px; background: none; border: none; cursor: pointer; line-height: 1; padding: 4px; border-radius: 8px; transition: transform 0.1s; }
.reset-btn:hover { transform: scale(1.15); }

.difficulty { display: flex; gap: 8px; }
.diff-btn { padding: 8px 18px; border-radius: 100px; border: 1px solid rgba(255,255,255,0.1); background: transparent; color: rgba(240,237,232,0.4); font-family: 'DM Sans', sans-serif; font-size: 13px; cursor: pointer; transition: all 0.15s; }
.diff-btn:hover { border-color: rgba(255,255,255,0.25); color: #f0ede8; }
.diff-btn.active { border-color: #f0ede8; color: #f0ede8; background: rgba(255,255,255,0.06); }

.board { display: grid; gap: 3px; width: 100%; }

.cell {
  aspect-ratio: 1;
  border-radius: 6px;
  display: flex; align-items: center; justify-content: center;
  font-size: clamp(10px, 2.5vw, 16px);
  font-weight: 600;
  cursor: pointer;
  user-select: none;
  transition: background 0.1s, transform 0.1s;
}
.cell.hidden {
  background: #1e1e2e;
  border: 1px solid rgba(255,255,255,0.08);
}
.cell.hidden:hover { background: #26263a; transform: scale(1.05); }
.cell.revealed {
  background: #13131e;
  border: 1px solid rgba(255,255,255,0.04);
  cursor: default;
}
.cell.exploded { background: #3a1010; border-color: #e8433a; }
.cell.mine.revealed:not(.exploded) { background: #1a1a28; }
.cell.flagged { background: #1e1e2e; border-color: rgba(240,208,64,0.3); }

.n1 { color: #4a9de8; }
.n2 { color: #4caf72; }
.n3 { color: #e8433a; }
.n4 { color: #7c5cbf; }
.n5 { color: #e8433a; }
.n6 { color: #4caf72; }
.n7 { color: #f0ede8; }
.n8 { color: rgba(240,237,232,0.4); }

.banner { text-align: center; display: flex; flex-direction: column; align-items: center; gap: 8px; animation: pop 0.3s cubic-bezier(.4,0,.2,1); }
@keyframes pop { from { transform: scale(0.8); opacity: 0; } to { transform: scale(1); opacity: 1; } }
.banner-title { font-family: 'DM Serif Display', serif; font-size: 36px; }
.banner-title.win { color: #4caf72; }
.banner-title.lose { color: #e8433a; }
.banner-sub { font-size: 13px; color: rgba(240,237,232,0.35); }
.restart-btn { margin-top: 4px; padding: 10px 28px; border-radius: 100px; border: 1px solid rgba(255,255,255,0.15); background: rgba(255,255,255,0.05); color: #f0ede8; font-family: 'DM Sans', sans-serif; font-size: 14px; cursor: pointer; transition: all 0.15s; }
.restart-btn:hover { background: rgba(255,255,255,0.1); }

.hint { font-size: 11px; color: rgba(240,237,232,0.2); letter-spacing: 0.05em; }
</style>
