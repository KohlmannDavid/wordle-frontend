<script setup>
import { ref, onMounted } from 'vue'

const API = 'https://wordle-backend-ouvv.onrender.com'

const playerName = ref('')
const timeInSeconds = ref(0)
const attempts = ref(1)
const scores = ref([])
const message = ref('')

async function loadScores() {
  const response = await fetch(`${API}/scores`)
  scores.value = await response.json()
}

async function saveScore() {
  try {
    const response = await fetch(`${API}/scores`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        playerName: playerName.value,
        timeInSeconds: timeInSeconds.value,
        attempts: attempts.value,
      }),
    })
    if (!response.ok) throw new Error()
    message.value = 'Highscore gespeichert'
    playerName.value = ''
    await loadScores()
  } catch (e) {
    message.value = 'Speichern fehlgeschlagen'
  }
}

onMounted(loadScores)
</script>

<template>
  <h2>Highscore speichern</h2>
  <input v-model="playerName" placeholder="Name" />
  <input v-model.number="timeInSeconds" type="number" min="0" placeholder="Zeit in Sekunden" />
  <input v-model.number="attempts" type="number" min="1" max="6" placeholder="Versuche" />
  <button @click="saveScore">Speichern</button>
  <p>{{ message }}</p>

  <h2>Bestenliste</h2>
  <ul>
    <li v-for="score in scores" :key="score.id">
      {{ score.playerName }}: {{ score.timeInSeconds }} s, {{ score.attempts }} Versuche
    </li>
  </ul>
</template>