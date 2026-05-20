<template>
  <div class="game-container">

    <!-- HUD -->
    <div class="hud">
      <h2>Coin Collector Game</h2>
      <p>Score: {{ score }}</p>
      <p>Time Left: {{ timeLeft }}</p>
    </div>

    <!-- Canvas -->
    <canvas
      ref="gameCanvas"
      width="800"
      height="500"
    ></canvas>
    <!-- Controls -->
    <div class="controls">
      <button @click="startGame">
        Start Game
      </button>
    </div>

  </div>
</template>
<script>
export default {
  name: 'App',

  data() {
    return {
      canvas: null,
      ctx: null,

      player: {
        x: 100,
        y: 100,
        width: 50,
        height: 50,
        color: 'blue',
        speed: 20
      },
      coin: {
        x: 300,
        y: 200,
        radius: 20,
        color: 'gold'
      },

      score: 0,
      timeLeft: 30,

      gameInterval: null,
      timerInterval: null,

      gameRunning: false
    }
  },
   mounted() {
    this.canvas = this.$refs.gameCanvas
    this.ctx = this.canvas.getContext('2d')

    this.drawGame()

    window.addEventListener('keydown', this.movePlayer)
  },

  beforeUnmount() {
    window.removeEventListener('keydown', this.movePlayer)
  },
  methods: {

    startGame() {

      clearInterval(this.gameInterval)
      clearInterval(this.timerInterval)

      this.score = 0
      this.timeLeft = 30
      this.gameRunning = true

      this.player.x = 100
      this.player.y = 100
      this.player.speed = 20

      this.randomizeCoin()
      this.gameInterval = setInterval(() => {
        this.drawGame()
        this.checkCollision()
      }, 100)

      this.timerInterval = setInterval(() => {
        this.timeLeft--

        if (this.timeLeft <= 0) {
          this.endGame()
        }
      }, 1000)
    },
    drawGame() {

      this.ctx.clearRect(0, 0, 800, 500)

      this.ctx.fillStyle = '#222'
      this.ctx.fillRect(0, 0, 800, 500)

      this.ctx.fillStyle = this.player.color
      this.ctx.fillRect(
        this.player.x,
        this.player.y,
        this.player.width,
        this.player.height
      )
      this.ctx.beginPath()
      this.ctx.arc(
        this.coin.x,
        this.coin.y,
        this.coin.radius,
        0,
        Math.PI * 2
      )

      this.ctx.fillStyle = this.coin.color
      this.ctx.fill()
    },
    movePlayer(event) {

      if (!this.gameRunning) return

      switch (event.key) {
        case 'ArrowUp':
          this.player.y -= this.player.speed
          break

        case 'ArrowDown':
          this.player.y += this.player.speed
          break
          case 'ArrowLeft':
          this.player.x -= this.player.speed
          break

        case 'ArrowRight':
          this.player.x += this.player.speed
          break
      }

      if (this.player.x < 0) this.player.x = 0
      if (this.player.y < 0) this.player.y = 0
      if (this.player.x > 750) this.player.x = 750
      if (this.player.y > 450) this.player.y = 450

      this.drawGame()
    },
    checkCollision() {

      const dx = this.player.x + 25 - this.coin.x
      const dy = this.player.y + 25 - this.coin.y

      const distance = Math.sqrt(dx * dx + dy * dy)

      if (distance < 40) {
        this.score++

        if (this.score % 5 === 0) {
          this.player.speed += 2
        }

        this.randomizeCoin()
      }
       },

    randomizeCoin() {
      this.coin.x = Math.random() * 700 + 50
      this.coin.y = Math.random() * 400 + 50
    },

    endGame() {

      clearInterval(this.gameInterval)
      clearInterval(this.timerInterval)

      this.gameRunning = false

      alert(`Game Over! Your score is ${this.score}`)
    }
  }
}
</script>

<style lang="scss">

$primaryColor: #42b883;
$backgroundColor: #111;
$textColor: white;

body {
  margin: 0;
  padding: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: $backgroundColor;
}

.game-container {
  text-align: center;
  padding: 20px;
  color: $textColor;
}

.hud {
  margin-bottom: 20px;

  h2 {
    color: $primaryColor;
  }

  p {
    font-size: 20px;
  }
}
canvas {
  border: 4px solid $primaryColor;
  background: black;
}

.controls {
  margin-top: 20px;

  button {
    padding: 12px 20px;
    font-size: 18px;
    border: none;
    background: $primaryColor;
    color: white;
    cursor: pointer;
    border-radius: 5px;
  }
  button:hover {
    opacity: 0.8;
  }
}

</style>