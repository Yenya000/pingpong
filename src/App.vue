<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from "vue";

// игровое поле
const field = ref(null);

// Координаты мячика
const ballX = ref(0);
const ballY = ref(0);

// Скорость мячика
let ballDx = 4;
let ballDy = 4;

// Позиции ракеток
const leftRectY = ref(0);
const rightRectY = ref(0);

// СЧЁТ
const leftScore = ref(0);
const rightScore = ref(0);

// Флаги нажатых клавиш
let leftMoveUp = false;
let leftMoveDown = false;
let rightMoveUp = false;
let rightMoveDown = false;

// Скорость ракеток
const paddleSpeed = 6;

// Размеры поля
let fieldW = 800;
let fieldH = 500;

// Размер мячика
let ballSize = 45;

// Размеры ракеток
const rectWidth = 12;
const rectHeight = 120;
const rectOffset = 20;

// Таймер анимации
let interval = null;

// Флаг игры
const isGameRunning = ref(false);

// ОБРАБОТЧИКИ КЛАВИАТУРЫ
function handleKeyDown(event) {
  if (!isGameRunning.value) return;
  
  const key = event.key;
  if (key === "w" || key === "W") {
    leftMoveUp = true;
    event.preventDefault();
  }
  if (key === "s" || key === "S") {
    leftMoveDown = true;
    event.preventDefault();
  }
  if (key === "ArrowUp") {
    rightMoveUp = true;
    event.preventDefault();
  }
  if (key === "ArrowDown") {
    rightMoveDown = true;
    event.preventDefault();
  }
}

function handleKeyUp(event) {
  const key = event.key;
  if (key === "w" || key === "W") {
    leftMoveUp = false;
    event.preventDefault();
  }
  if (key === "s" || key === "S") {
    leftMoveDown = false;
    event.preventDefault();
  }
  if (key === "ArrowUp") {
    rightMoveUp = false;
    event.preventDefault();
  }
  if (key === "ArrowDown") {
    rightMoveDown = false;
    event.preventDefault();
  }
}

// Сброс счёта
function resetScore() {
  leftScore.value = 0;
  rightScore.value = 0;
}

// Сброс мяча в центр
function resetBall() {
  ballX.value = fieldW / 2 - ballSize / 2;
  ballY.value = fieldH / 2 - ballSize / 2;
  
  // Случайное направление
  ballDx = (Math.random() > 0.5 ? 4 : -4);
  ballDy = (Math.random() > 0.5 ? 4 : -4);
}

// Сброс всей игры
function resetGame() {
  resetScore();
  resetBall();
  leftRectY.value = (fieldH - rectHeight) / 2;
  rightRectY.value = (fieldH - rectHeight) / 2;
}

// Старт игры
function startGame() {
  if (interval) {
    clearInterval(interval);
  }
  
  isGameRunning.value = true;
  resetGame();
  
  interval = setInterval(function() {
    if (!isGameRunning.value) return;
    
    // ДВИЖЕНИЕ ЛЕВОЙ РАКЕТКИ
    let newLeftY = leftRectY.value;
    if (leftMoveUp) newLeftY -= paddleSpeed;
    if (leftMoveDown) newLeftY += paddleSpeed;
    if (newLeftY < 0) newLeftY = 0;
    if (newLeftY + rectHeight > fieldH) newLeftY = fieldH - rectHeight;
    leftRectY.value = newLeftY;

    // ДВИЖЕНИЕ ПРАВОЙ РАКЕТКИ
    let newRightY = rightRectY.value;
    if (rightMoveUp) newRightY -= paddleSpeed;
    if (rightMoveDown) newRightY += paddleSpeed;
    if (newRightY < 0) newRightY = 0;
    if (newRightY + rectHeight > fieldH) newRightY = fieldH - rectHeight;
    rightRectY.value = newRightY;

    // ДВИЖЕНИЕ МЯЧИКА
    let newBallX = ballX.value + ballDx;
    let newBallY = ballY.value + ballDy;

    // Отскок от потолка и пола
    if (newBallY <= 0) {
      ballDy = -ballDy;
      newBallY = 0;
    }
    if (newBallY + ballSize >= fieldH) {
      ballDy = -ballDy;
      newBallY = fieldH - ballSize;
    }

    // ОЧКИ (отскок от стен)
    if (newBallX <= 0) {
      rightScore.value++;
      resetBall();
      return;
    }
    if (newBallX + ballSize >= fieldW) {
      leftScore.value++;
      resetBall();
      return;
    }

    // ОТСКОК ОТ ЛЕВОЙ РАКЕТКИ
    const leftX = rectOffset;
    if (
      newBallX <= leftX + rectWidth &&
      newBallX + ballSize >= leftX &&
      newBallY + ballSize >= leftRectY.value &&
      newBallY <= leftRectY.value + rectHeight
    ) {
      ballDx = Math.abs(ballDx);
      newBallX = leftX + rectWidth;
      ballDy = ballDy + (Math.random() - 0.5) * 2;
    }

    // ОТСКОК ОТ ПРАВОЙ РАКЕТКИ
    const rightX = fieldW - rectOffset - rectWidth;
    if (
      newBallX + ballSize >= rightX &&
      newBallX <= rightX + rectWidth &&
      newBallY + ballSize >= rightRectY.value &&
      newBallY <= rightRectY.value + rectHeight
    ) {
      ballDx = -Math.abs(ballDx);
      newBallX = rightX - ballSize;
      ballDy = ballDy + (Math.random() - 0.5) * 2;
    }

    ballX.value = newBallX;
    ballY.value = newBallY;
  }, 10);
}

// Стоп игры
function stopGame() {
  isGameRunning.value = false;
  if (interval) {
    clearInterval(interval);
    interval = null;
  }
}

onMounted(async () => {
  await nextTick();
  
  const el = field.value;
  if (el) {
    fieldW = el.clientWidth;
    fieldH = el.clientHeight;
    
    leftRectY.value = (fieldH - rectHeight) / 2;
    rightRectY.value = (fieldH - rectHeight) / 2;
    
    ballSize = 45;
    ballX.value = fieldW / 2 - ballSize / 2;
    ballY.value = fieldH / 2 - ballSize / 2;
  }
  
  window.addEventListener("keydown", handleKeyDown);
  window.addEventListener("keyup", handleKeyUp);
});

onBeforeUnmount(function() {
  stopGame();
  window.removeEventListener("keydown", handleKeyDown);
  window.removeEventListener("keyup", handleKeyUp);
});
</script>

<template>
  <div class="game">
    <div class="score">{{ leftScore }} : {{ rightScore }}</div>
    <div class="center">
      <div ref="field" class="field">
        <div class="racket left-racket" :style="{ top: leftRectY + 'px' }"></div>
        <div class="racket right-racket" :style="{ top: rightRectY + 'px' }"></div>
        <div class="ball" :style="{ left: ballX + 'px', top: ballY + 'px' }"></div>
      </div>
    </div>
    <div class="buttons">
      <button class="btn" @click="startGame">▶ СТАРТ</button>
      <button class="btn btn-stop" @click="stopGame">⏹ СТОП</button>
      <button class="btn btn-reset" @click="resetGame">🔄 СБРОС</button>
    </div>
    <div class="controls-info">
      <span>◀ ЛЕВАЯ: W / S</span>
      <span>▶ ПРАВАЯ: ↑ / ↓</span>
    </div>
  </div>
</template>

<style scoped>
.game {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: #0a0a0f;
  padding: 20px;
}

.score {
  font-size: 56px;
  font-weight: bold;
  color: #ff3ffc;
  text-shadow: 0 0 20px #ff3ffc, 0 0 40px #ff3ffc;
  margin-bottom: 20px;
  font-family: "Inter", monospace;
  letter-spacing: 8px;
}

.center {
  display: flex;
  justify-content: center;
  align-items: center;
}

.field {
  position: relative;
  width: 1000px;
  height: 600px;
  background: linear-gradient(135deg, #1a0033, #2d004d);
  border: 3px solid #ff3ffc;
  border-radius: 15px;
  box-shadow: 0 0 40px rgba(255, 63, 252, 0.5), inset 0 0 30px rgba(255, 63, 252, 0.2);
  overflow: hidden;
}

.racket {
  position: absolute;
  width: 14px;
  height: 130px;
  background: linear-gradient(90deg, #ff3ffc, #ff69ff);
  border: 2px solid #ff9eff;
  border-radius: 10px;
  box-shadow: 0 0 25px #ff3ffc, inset 0 0 10px #ff9eff;
  transition: top 0.02s linear;
}

.left-racket {
  left: 20px;
}

.right-racket {
  right: 20px;
}

.ball {
  position: absolute;
  width: 45px;
  height: 45px;
  background: radial-gradient(circle, #ff69ff, #ff3ffc);
  border-radius: 50%;
  border: 2px solid #ff9eff;
  box-shadow: 0 0 25px #ff3ffc, 0 0 50px #ff69ff;
  transition: left 0.01s linear, top 0.01s linear;
}

.buttons {
  display: flex;
  gap: 25px;
  margin-top: 35px;
}

.btn {
  background: linear-gradient(135deg, #ff3ffc, #ff69ff);
  color: white;
  padding: 14px 30px;
  font-size: 18px;
  font-weight: bold;
  min-width: 130px;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  box-shadow: 0 0 20px rgba(255, 63, 252, 0.6);
  transition: all 0.2s ease;
  font-family: "Inter", monospace;
  letter-spacing: 1px;
}

.btn:hover {
  transform: scale(1.05);
  box-shadow: 0 0 35px rgba(255, 63, 252, 0.9);
}

.btn-stop {
  background: linear-gradient(135deg, #ff3f6b, #ff698b);
}

.btn-reset {
  background: linear-gradient(135deg, #9b3fff, #b569ff);
}

.controls-info {
  margin-top: 30px;
  display: flex;
  gap: 60px;
  color: #ff3ffc;
  font-family: "Inter", monospace;
  font-size: 16px;
  font-weight: bold;
  text-shadow: 0 0 10px #ff3ffc;
  background: rgba(0, 0, 0, 0.7);
  padding: 12px 35px;
  border-radius: 50px;
  border: 1px solid #ff3ffc;
  backdrop-filter: blur(5px);
}

.controls-info span {
  letter-spacing: 1px;
}
</style>