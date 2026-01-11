<template>
  <div class="game-container">
    <h2>🦁 vue3 どうぶつしょうぎ (千日手対応) 🦁</h2>

    <div class="hand-area player-2">
      <span>相手(AI)の持ち駒:</span>
      <div v-for="(p, i) in player2Hand" :key="i" class="hand-piece">
        {{ getEmoji(p.type) }}
      </div>
    </div>

    <div class="board">
      <Cell
        v-for="cell in cells"
        :key="cell.id"
        :piece="cell.piece"
        :is-selected="selectedCell?.id === cell.id"
        :is-movable="movableCellIds.has(cell.id)"
        :on-click="() => handleCellClick(cell)"
      />
    </div>

    <div class="hand-area player-1">
      <span>自分の持ち駒:</span>
      <div 
        v-for="(p, i) in player1Hand" 
        :key="i" 
        class="hand-piece" 
        :class="{ 'selected-hand': selectedHandIndex === i }"
        @click="handleHandClick(p, i, 1)"
      >
        {{ getEmoji(p.type) }}
      </div>
    </div>
    
    <div class="status">
      <span v-if="winner">
        <span v-if="winner === 3" style="color: blue;">
          🛑 <strong>千日手により「引き分け」です</strong> 🛑
        </span>
        <span v-else>
          🎉 <strong>{{ winner === 1 ? 'あなたの勝ちです！' : 'AIの勝ちです...' }}</strong> 🎉
        </span>
        <br>
        <button @click="initGame">もう一度遊ぶ</button>
      </span>
      
      <span v-else>
        手番: {{ turn === 1 ? '自分 (先手)' : 'AI (思考中...)' }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref, onMounted } from 'vue';
import Cell, { type Piece } from './Cell.vue';

// --- 型定義 ---
interface CellState {
  id: number;
  x: number;
  y: number;
  piece: Piece | null;
}

interface Move {
  type: 'move' | 'drop';
  fromId?: number;
  toId: number;
  handIndex?: number;
  score?: number;
}

const width = 3;
const height = 4;

const MOVES: Record<string, { x: number, y: number }[]> = {
  lion:     [{x:-1,y:-1}, {x:0,y:-1}, {x:1,y:-1}, {x:-1,y:0}, {x:1,y:0}, {x:-1,y:1}, {x:0,y:1}, {x:1,y:1}],
  giraffe:  [{x:0,y:-1}, {x:-1,y:0}, {x:1,y:0}, {x:0,y:1}],
  elephant: [{x:-1,y:-1}, {x:1,y:-1}, {x:-1,y:1}, {x:1,y:1}],
  chick:    [{x:0,y:-1}],
  chicken:  [{x:-1,y:-1}, {x:0,y:-1}, {x:1,y:-1}, {x:-1,y:0}, {x:1,y:0}, {x:0,y:1}] 
};

const PIECE_VALUES: Record<string, number> = {
  lion: 10000,
  giraffe: 6,
  elephant: 5,
  chicken: 10,
  chick: 3
};

// --- State ---
const cells = reactive<CellState[]>([]);
const turn = ref<1 | 2>(1);
// 1:自分勝ち, 2:AI勝ち, 3:引き分け(千日手)
const winner = ref<1 | 2 | 3 | null>(null);

const selectedCell = ref<CellState | null>(null);
const selectedHandIndex = ref<number | null>(null);
const movableCellIds = ref<Set<number>>(new Set());
const player1Hand = reactive<Piece[]>([]);
const player2Hand = reactive<Piece[]>([]);

// ★追加：局面の履歴
const history = ref<string[]>([]);

// --- ヘルパー ---
function getEmoji(type: string) {
  switch (type) {
    case 'lion': return '🦁';
    case 'giraffe': return '🦒';
    case 'elephant': return '🐘';
    case 'chick': return '🐣';
    case 'chicken': return '🐔';
    default: return '';
  }
}

function getCellAt(x: number, y: number) {
  return cells.find(c => c.x === x && c.y === y);
}

// 初期化
function initGame() {
  winner.value = null;
  turn.value = 1;
  history.value = []; // 履歴リセット
  
  cells.length = 0;
  let id = 0;
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      let piece: Piece | null = null;
      if (y === 0) {
        if (x === 0) piece = { type: 'giraffe', owner: 2 };
        if (x === 1) piece = { type: 'lion', owner: 2 };
        if (x === 2) piece = { type: 'elephant', owner: 2 };
      }
      if (y === 1 && x === 1) piece = { type: 'chick', owner: 2 };
      if (y === 2 && x === 1) piece = { type: 'chick', owner: 1 };
      if (y === 3) {
        if (x === 0) piece = { type: 'elephant', owner: 1 };
        if (x === 1) piece = { type: 'lion', owner: 1 };
        if (x === 2) piece = { type: 'giraffe', owner: 1 };
      }
      cells.push({ id, x, y, piece });
      id++;
    }
  }
  player1Hand.length = 0;
  player2Hand.length = 0;
  clearSelection();

  // 初期局面を履歴に登録
  recordHistory();
}

function clearSelection() {
  selectedCell.value = null;
  selectedHandIndex.value = null;
  movableCellIds.value.clear();
}

// ★追加：現在の盤面状態を文字列化して履歴に追加＆千日手チェック
function recordHistory() {
  // 盤面、持ち駒、手番をすべて含めて文字列化する
  // (reactiveなオブジェクトなので、必要なプロパティだけ抽出してJSON化するのが安全)
  const state = JSON.stringify({
    cells: cells.map(c => ({ id: c.id, piece: c.piece })), 
    h1: player1Hand,
    h2: player2Hand,
    t: turn.value
  });

  history.value.push(state);

  // 同じ局面が3回現れたかチェック (本来のルールは「同一局面3回」で千日手)
  const count = history.value.filter(h => h === state).length;
  if (count >= 3) {
    winner.value = 3; // 引き分けフラグ
  }
}

// --- 移動可能範囲の計算 ---
function getMovableCellIds(cell: CellState): number[] {
  const piece = cell.piece;
  if (!piece) return [];
  const moves = MOVES[piece.type];
  const results: number[] = [];
  moves.forEach(m => {
    const dy = piece.owner === 1 ? m.y : -m.y;
    const nx = cell.x + m.x;
    const ny = cell.y + dy;
    if (nx >= 0 && nx < width && ny >= 0 && ny < height) {
      const target = getCellAt(nx, ny);
      if (target) {
        if (!target.piece || target.piece.owner !== piece.owner) {
          results.push(target.id);
        }
      }
    }
  });
  return results;
}

function calculateMovableArea(cell: CellState) {
  const ids = getMovableCellIds(cell);
  movableCellIds.value = new Set(ids);
}

// --- イベントハンドラ ---
function handleHandClick(_p: Piece, index: number, owner: number) {
  if (winner.value || turn.value !== owner) return;
  selectedCell.value = null;
  selectedHandIndex.value = index;
  const emptyIds = cells.filter(c => !c.piece).map(c => c.id);
  movableCellIds.value = new Set(emptyIds);
}

function handleCellClick(clickedCell: CellState) {
  if (winner.value || turn.value === 2) return;

  if (selectedHandIndex.value !== null && movableCellIds.value.has(clickedCell.id)) {
    executeDrop(1, selectedHandIndex.value, clickedCell.id);
    finishTurn();
    return;
  }

  if (selectedCell.value && movableCellIds.value.has(clickedCell.id)) {
    executeMove(selectedCell.value.id, clickedCell.id);
    finishTurn();
    return;
  }

  if (clickedCell.piece && clickedCell.piece.owner === turn.value) {
    selectedCell.value = clickedCell;
    selectedHandIndex.value = null;
    calculateMovableArea(clickedCell);
    return;
  }
  clearSelection();
}

// --- コアロジック ---
function executeMove(fromId: number, toId: number): boolean {
  const fromCell = cells.find(c => c.id === fromId)!;
  const toCell = cells.find(c => c.id === toId)!;
  const piece = fromCell.piece!;
  
  if (toCell.piece) {
    if (toCell.piece.type === 'lion') {
      winner.value = piece.owner;
      return true;
    }
    const captured = { ...toCell.piece };
    captured.owner = piece.owner;
    if (captured.type === 'chicken') captured.type = 'chick';
    if (piece.owner === 1) player1Hand.push(captured);
    else player2Hand.push(captured);
  }

  toCell.piece = piece;
  fromCell.piece = null;

  if (piece.type === 'chick') {
    if ((piece.owner === 1 && toCell.y === 0) || (piece.owner === 2 && toCell.y === 3)) {
      piece.type = 'chicken';
    }
  }
  return false;
}

function executeDrop(owner: number, handIndex: number, toId: number) {
  const hand = owner === 1 ? player1Hand : player2Hand;
  const [piece] = hand.splice(handIndex, 1);
  const toCell = cells.find(c => c.id === toId)!;
  toCell.piece = piece;
}

// ターン終了処理
function finishTurn() {
  clearSelection();
  if (winner.value) return;

  // ターン交代
  turn.value = turn.value === 1 ? 2 : 1;

  // ★ここで履歴を記録し、千日手判定を行う
  recordHistory();
  if (winner.value) return; // もし千日手になったら終了

  // AIのターンなら思考開始
  if (turn.value === 2) {
    setTimeout(() => makeCpuMove(), 100);
  }
}

// --- AI (Minimax) ---
function evaluateBoard(): number {
  if (winner.value === 2) return 100000;
  if (winner.value === 1) return -100000;
  
  let score = 0;
  cells.forEach(c => {
    if (c.piece) {
      const val = PIECE_VALUES[c.piece.type] || 0;
      if (c.piece.owner === 2) score += val;
      else score -= val;
    }
  });
  player2Hand.forEach(p => score += (PIECE_VALUES[p.type] * 1.1));
  player1Hand.forEach(p => score -= (PIECE_VALUES[p.type] * 1.1));
  return score;
}

function generateAllMoves(owner: number): Move[] {
  const moves: Move[] = [];
  cells.forEach(cell => {
    if (cell.piece && cell.piece.owner === owner) {
      const targetIds = getMovableCellIds(cell);
      targetIds.forEach(tid => {
        moves.push({ type: 'move', fromId: cell.id, toId: tid });
      });
    }
  });
  const hand = owner === 1 ? player1Hand : player2Hand;
  const emptyCells = cells.filter(c => !c.piece);
  hand.forEach((_p, idx) => {
    emptyCells.forEach(ec => {
      moves.push({ type: 'drop', handIndex: idx, toId: ec.id });
    });
  });
  return moves;
}

function minimax(depth: number, isMaximizing: boolean, alpha: number, beta: number): number {
  // ※AI思考内での千日手予測は重くなるため省略し、純粋な盤面評価のみ行う
  if (depth === 0 || winner.value) return evaluateBoard();

  const owner = isMaximizing ? 2 : 1;
  const moves = generateAllMoves(owner);

  if (isMaximizing) {
    let maxEval = -Infinity;
    for (const move of moves) {
      const backup = saveState();
      applyMove(move, owner);
      const evalVal = minimax(depth - 1, false, alpha, beta);
      restoreState(backup);
      maxEval = Math.max(maxEval, evalVal);
      alpha = Math.max(alpha, evalVal);
      if (beta <= alpha) break; 
    }
    return maxEval === -Infinity ? -10000 : maxEval; 
  } else {
    let minEval = Infinity;
    for (const move of moves) {
      const backup = saveState();
      applyMove(move, owner);
      const evalVal = minimax(depth - 1, true, alpha, beta);
      restoreState(backup);
      minEval = Math.min(minEval, evalVal);
      beta = Math.min(beta, evalVal);
      if (beta <= alpha) break;
    }
    return minEval === Infinity ? 10000 : minEval;
  }
}

function saveState() {
  return {
    cells: JSON.parse(JSON.stringify(cells)),
    p1Hand: JSON.parse(JSON.stringify(player1Hand)),
    p2Hand: JSON.parse(JSON.stringify(player2Hand)),
    winner: winner.value
  };
}

function restoreState(backup: any) {
  cells.splice(0, cells.length, ...backup.cells);
  player1Hand.splice(0, player1Hand.length, ...backup.p1Hand);
  player2Hand.splice(0, player2Hand.length, ...backup.p2Hand);
  winner.value = backup.winner;
}

function applyMove(move: Move, owner: number) {
  if (move.type === 'move') {
    executeMove(move.fromId!, move.toId);
  } else {
    executeDrop(owner, move.handIndex!, move.toId);
  }
}

function makeCpuMove() {
  if (winner.value) return;
  const DEPTH = 3; 
  const moves = generateAllMoves(2); 
  if (moves.length === 0) {
    winner.value = 1; 
    return;
  }

  let bestMove: Move | null = null;
  let maxEval = -Infinity;

  for (const move of moves) {
    const backup = saveState();
    applyMove(move, 2);
    const evalVal = minimax(DEPTH - 1, false, -Infinity, Infinity);
    restoreState(backup);

    if (evalVal > maxEval) {
      maxEval = evalVal;
      bestMove = move;
    }
  }

  const finalMove = bestMove || moves[Math.floor(Math.random() * moves.length)];
  
  if (finalMove.type === 'move') {
    executeMove(finalMove.fromId!, finalMove.toId);
  } else {
    executeDrop(2, finalMove.handIndex!, finalMove.toId);
  }
  
  finishTurn();
}

onMounted(() => {
  initGame();
});
</script>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: sans-serif;
  user-select: none;
}
.board {
  display: grid;
  grid-template-columns: repeat(3, 80px);
  grid-template-rows: repeat(4, 80px);
  gap: 2px;
  background-color: #555;
  border: 5px solid #555;
  margin: 10px 0;
}
.hand-area {
  min-height: 60px;
  width: 250px;
  background-color: #eee;
  border-radius: 8px;
  padding: 10px;
  display: flex;
  gap: 5px;
  align-items: center;
  flex-wrap: wrap; 
}
.hand-piece {
  font-size: 1.5rem;
  border: 1px solid #ccc;
  width: 34px;
  height: 34px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  cursor: pointer;
}
.hand-piece.selected-hand {
  background-color: #ffcc00;
  border: 2px solid orange;
  transform: scale(1.1);
}
.status {
  margin-top: 10px;
  font-weight: bold;
  text-align: center;
}
button {
  margin-top: 5px;
  padding: 5px 10px;
  cursor: pointer;
}
</style>