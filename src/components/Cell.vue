<template>
  <div
    class="cell"
    :class="{
      'player-2': piece && piece.owner === 2,
      'selected': isSelected,
      'movable': isMovable
    }"
    @click="onClick"
  >
    <div v-if="piece" class="piece">
      {{ getPieceEmoji(piece.type) }}
    </div>
    <div v-if="isMovable && !piece" class="hint-dot"></div>
  </div>
</template>

<script setup lang="ts">
import { defineProps } from 'vue';

export interface Piece {
  type: 'lion' | 'giraffe' | 'elephant' | 'chick' | 'chicken';
  owner: 1 | 2;
}

const props = defineProps<{
  piece: Piece | null;
  isSelected?: boolean; // 追加
  isMovable?: boolean;  // 追加
  onClick: () => void;
}>();

function getPieceEmoji(type: string) {
  switch (type) {
    case 'lion':     return '🦁';
    case 'giraffe':  return '🦒';
    case 'elephant': return '🐘';
    case 'chick':    return '🐣';
    case 'chicken':  return '🐔';
    default: return '';
  }
}
</script>

<style scoped>
.cell {
  width: 80px;
  height: 80px;
  border: 1px solid #333;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  background-color: #f0d9b5;
  cursor: pointer;
  user-select: none;
  position: relative;
}

.player-2 .piece {
  transform: rotate(180deg);
}

/* 選択中のセル */
.selected {
  background-color: #ffcc00;
}

/* 移動可能なセル（ハイライト） */
.movable {
  background-color: #ffeb99;
}

/* 相手の駒を取れるときは赤っぽく */
.movable .player-2 .piece,
.movable .piece {
  /* 相手の駒がある場合にわかりやすくするならここで調整 */
}

/* 空きマスへの移動ヒント */
.hint-dot {
  width: 20px;
  height: 20px;
  background-color: rgba(0,0,0,0.1);
  border-radius: 50%;
}
</style>