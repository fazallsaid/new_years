<script setup>
import { onMounted, ref } from 'vue'

const canvas = ref(null)
let ctx
const particles = []
const fireworks = []
let isRunning = false
let textIndex = 0
const texts = ['S E L A M A T  T A H U N  B A R U',
  '2 0 2 5!',
  'S E M O G A',
  'A P A  Y A N G  J A D I  R E S O L U S I  K I T A  T A H U N  I N I',
  'A K A N  T E R W U J U D  D I  T A H U N  I N I  J U G A',
  'C H E E R S',
  'F A Z A L  S A I D']
const textDuration = 8000 // 10 seconds in milliseconds
let textStartTime = Date.now()
const newYear = new Date('2025-01-01T00:00:00+07:00') // Set New Year's date and time with timezone
const countdown = ref('')
const countdownTitle = ref('MENUJU TAHUN BARU 2025')

const random = (min, max) => Math.random() * (max - min) + min

class Firework {
  constructor() {
    this.x = random(0, canvas.value.width)
    this.y = canvas.value.height
    this.sx = this.x
    this.sy = this.y
    this.tx = random(0, canvas.value.width)
    this.ty = random(canvas.value.height * 0.3, canvas.value.height * 0.6)
    this.speed = random(3, 6)
    this.angle = Math.atan2(this.ty - this.sy, this.tx - this.sx)
    this.acceleration = 1.015
    this.brightness = random(60, 80)
    this.radius = random(1, 2)
    this.hue = random(0, 360)
    this.text = texts[textIndex]
    this.particleCount = random(40, 60) // Reduced particle count
  }

  update() {
    this.x = this.x + Math.cos(this.angle) * this.speed
    this.y = this.y + Math.sin(this.angle) * this.speed
    this.speed *= this.acceleration

    if (Math.abs(this.x - this.tx) < 5 && Math.abs(this.y - this.ty) < 5) {
      return true
    }
    return false
  }

  draw() {
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2)
    ctx.fillStyle = `hsl(${this.hue}, 100%, ${this.brightness}%)`
    ctx.shadowBlur = 4 // Reduced shadow blur
    ctx.fill()
    ctx.closePath()
  }
}

class Particle {
  constructor(x, y, hue, text, angle) {
    this.x = x
    this.y = y
    this.hue = hue
    this.text = text
    this.brightness = random(60, 85)
    this.radius = random(1, 2)
    this.speed = random(1, 4)
    this.angle = angle || random(0, Math.PI * 2)
    this.friction = 0.97
    this.gravity = 0.2
    this.alpha = 1
    this.decay = random(0.015, 0.02)
    this.fontSize = random(16, 28)
    this.trail = []
    this.maxTrailLength = 2 // Reduced trail length
  }

  update() {
    this.trail.unshift({ x: this.x, y: this.y })
    if (this.trail.length > this.maxTrailLength) {
      this.trail.pop()
    }

    this.speed *= this.friction
    this.x += Math.cos(this.angle) * this.speed
    this.y += Math.sin(this.angle) * this.speed + this.gravity
    this.alpha -= this.decay
    return this.alpha <= 0
  }

  draw() {
    ctx.save()
    ctx.globalAlpha = this.alpha
    ctx.font = `${this.fontSize}px 'League Spartan'`
    ctx.fillStyle = `hsla(${this.hue}, 100%, ${this.brightness}%, ${this.alpha})`
    ctx.shadowBlur = 6 // Reduced shadow blur
    ctx.fillText(this.text, this.x, this.y)

    for (let i = 0; i < this.trail.length; i++) {
      const point = this.trail[i]
      ctx.globalAlpha = (this.alpha * (i + 1)) / this.trail.length / 2
      ctx.beginPath()
      ctx.arc(point.x, point.y, this.radius, 0, Math.PI * 2)
      ctx.fill()
    }

    ctx.restore()
  }
}

const createTextParticles = (x, y, text, hue) => {
  const letterCount = text.length
  const angleStep = (Math.PI * 2) / (letterCount * 2) // Reduced particles per letter

  for (let i = 0; i < letterCount; i++) {
    for (let j = 0; j < 2; j++) {
      const angle = angleStep * (i * 2 + j)
      particles.push(new Particle(x, y, hue, text[i], angle))
    }
  }
}

const updateCountdown = () => {
  const now = new Date()
  const diff = newYear - now

  if (diff <= 0) {
    countdown.value = ''
    countdownTitle.value = ''
    isRunning = true
    return
  }

  const days = Math.floor(diff / (1000 * 60 * 60 * 24))
  const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
  const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60))
  const seconds = Math.floor((diff % (1000 * 60)) / 1000)

  countdown.value = `${days} Hari ${hours} Jam ${minutes} Menit ${seconds} Detik`
}

const animate = () => {
  ctx.fillStyle = 'rgba(0, 0, 0, 0.2)'
  ctx.fillRect(0, 0, canvas.value.width, canvas.value.height)

  if (!isRunning) {
    updateCountdown()
    ctx.save()
    ctx.fillStyle = '#fff'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'

    // Draw countdown title
    ctx.font = "24px 'League Spartan'"
    ctx.fillText(countdownTitle.value, canvas.value.width / 2, canvas.value.height / 2 - 30)

    // Draw countdown with a card-like background
    ctx.font = "18px 'League Spartan'"
    const countdownTextWidth = ctx.measureText(countdown.value).width
    const padding = 20
    const cardX = canvas.value.width / 2 - countdownTextWidth / 2 - padding
    const cardY = canvas.value.height / 2 - 10
    const cardWidth = countdownTextWidth + padding * 2
    const cardHeight = 40
    ctx.fillStyle = 'rgba(0, 0, 0, 0.5)'
    ctx.roundRect(cardX, cardY, cardWidth, cardHeight, 10)
    ctx.fill()
    ctx.fillStyle = '#fff'
    ctx.fillText(countdown.value, canvas.value.width / 2, canvas.value.height / 2 + 10)

    ctx.restore()
    requestAnimationFrame(animate)
    return
  }

  // Draw centered text with duration
  const currentTime = Date.now()
  if (currentTime - textStartTime > textDuration) {
    textIndex = (textIndex + 1) % texts.length
    textStartTime = currentTime
  }

  ctx.save()
  ctx.font = "48px 'League Spartan'"
  ctx.fillStyle = '#fff'
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  ctx.fillText(texts[textIndex], canvas.value.width / 2, canvas.value.height / 2)
  ctx.restore()

  // Reduced firework frequency
  if (Math.random() < 0.25) {
    const count = Math.floor(random(1, 3))
    for (let i = 0; i < count; i++) {
      fireworks.push(new Firework())
    }
  }

  // Reduced burst frequency
  if (Math.random() < 0.01) {
    const burstCount = Math.floor(random(4, 6))
    for (let i = 0; i < burstCount; i++) {
      fireworks.push(new Firework())
    }
  }

  for (let i = fireworks.length - 1; i >= 0; i--) {
    if (fireworks[i].update()) {
      const fw = fireworks[i]
      createTextParticles(fw.x, fw.y, fw.text, fw.hue)
      for (let j = 0; j < fw.particleCount; j++) {
        particles.push(new Particle(fw.x, fw.y, fw.hue, '', undefined))
      }
      fireworks.splice(i, 1)
    } else {
      fireworks[i].draw()
    }
  }

  // Stricter particle limit
  while (particles.length > 500) {
    particles.shift()
  }

  for (let i = particles.length - 1; i >= 0; i--) {
    if (particles[i].update()) {
      particles.splice(i, 1)
    } else {
      particles[i].draw()
    }
  }

  requestAnimationFrame(animate)
}

onMounted(() => {
  ctx = canvas.value.getContext('2d', { alpha: false }) // Optimized context
  canvas.value.width = window.innerWidth
  canvas.value.height = window.innerHeight

  // Add rounded corners to the card
  if (!ctx.roundRect) {
    ctx.roundRect = function (x, y, w, h, r) {
      if (w < 2 * r) r = w / 2
      if (h < 2 * r) r = h / 2
      this.beginPath()
      this.moveTo(x + r, y)
      this.arcTo(x + w, y, x + w, y + h, r)
      this.arcTo(x + w, y + h, x, y + h, r)
      this.arcTo(x, y + h, x, y, r)
      this.arcTo(x, y, x + w, y, r)
      this.closePath()
      return this
    }
  }

  window.addEventListener('resize', () => {
    canvas.value.width = window.innerWidth
    canvas.value.height = window.innerHeight
  })

  // Load League Spartan font from Google Fonts
  const link = document.createElement('link')
  link.rel = 'stylesheet'
  link.href = 'https://fonts.googleapis.com/css2?family=League+Spartan:wght@400;700&display=swap'
  document.head.appendChild(link)

  animate()
})
</script>

<template>
  <div class="fireworks-container">
    <canvas ref="canvas"></canvas>
  </div>
</template>

<style scoped>
.fireworks-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  background: #000;
  overflow: hidden;
}

canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
</style>
