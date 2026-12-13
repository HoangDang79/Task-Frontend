<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Task {
  id?: number
  title: string
  description: string
  deadline: string
  done: boolean
}

const tasks = ref<Task[]>([])

const newTitle = ref('')
const newDescription = ref('')
const newDeadline = ref('')
const newDone = ref(false)
const isSaving = ref(false)
const errorMessage = ref('')

const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL || 'https://task-app67.onrender.com'

function loadTasks() {
  fetch(baseUrl + '/tasks')
      .then(response => response.json())
      .then((result: Task[]) => {
        tasks.value = result
      })
      .catch(error => console.log('error', error))
}

function createTask() {
  if (!newTitle.value.trim()) return

  isSaving.value = true
  errorMessage.value = ''

  const payload = {
    title: newTitle.value.trim(),
    description: newDescription.value.trim(),
    deadline: newDeadline.value,
    done: newDone.value,
    isDone: newDone.value
  }

  fetch(baseUrl + '/tasks', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(payload)
  })
      .then(response => {
        if (!response.ok) {
          throw new Error('Serverfehler: ' + response.status)
        }
        return response.json()
      })
      .then((createdTask: Task) => {
        tasks.value.push(createdTask)
        newTitle.value = ''
        newDescription.value = ''
        newDeadline.value = ''
        newDone.value = false
      })
      .catch(error => {
        console.error('error', error)
        errorMessage.value = 'Task konnte nicht gespeichert werden.'
      })
      .finally(() => {
        isSaving.value = false
      })
}

onMounted(() => {
  loadTasks()
})
</script>

<template>
  <div class="task-container">
    <h2>Neue Aufgabe erstellen</h2>

    <form class="task-form" @submit.prevent="createTask">
      <input
          v-model="newTitle"
          type="text"
          placeholder="Titel (z. B. Milestone 4 abgeben)"
          required
      />
      <input
          v-model="newDescription"
          type="text"
          placeholder="Beschreibung"
      />
      <input
          v-model="newDeadline"
          type="date"
      />
      <label class="checkbox-label">
        <input v-model="newDone" type="checkbox" />
        Bereits erledigt
      </label>
      <button type="submit" :disabled="isSaving">
        {{ isSaving ? 'Speichert...' : 'Aufgabe speichern' }}
      </button>
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
    </form>

    <h2>Aufgabenliste</h2>

    <ul>
      <li
          v-for="task in tasks"
          :key="task.id ?? task.title"
          :style="{
          borderColor: task.done ? '#28a745' : '#dc3545',
          backgroundColor: task.done ? '#ecd9ce' : '#fff1ed'
        }"
      >
        <div class="task-details">
          <strong>{{ task.title }}</strong>
          <span class="deadline">{{ task.description }}</span>
          <span class="deadline">Fällig bis: {{ task.deadline }}</span>
        </div>
        <span class="status">{{ task.done ? '✅' : '❌' }}</span>
      </li>
    </ul>
  </div>
</template>

<style>
body {
  background-color: #f4ece4;
  margin: 0;
}
</style>

<style scoped>
.task-container {
  background-color: #e4c098;
  padding: 20px;
  border-radius: 8px;
  color: #5c1818;
  max-width: 500px;
  margin: 10px auto;
}
.task-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 24px;
}
.task-form input[type="text"],
.task-form input[type="date"] {
  padding: 10px;
  border: 1px solid #b88b5a;
  border-radius: 6px;
  background-color: #fff8f3;
  color: #5c1818;
  font-size: 0.95em;
}
.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9em;
}
.task-form button {
  padding: 10px;
  background-color: #5c1818;
  color: #fff8f3;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
}
.task-form button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.error {
  color: #b00020;
  font-size: 0.9em;
  margin: 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  padding: 12px;
  margin-bottom: 10px;
  border: 2px solid;
  border-radius: 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background-color 0.2s;
}
.task-details {
  display: flex;
  flex-direction: column;
}
.deadline {
  font-size: 0.85em;
  color: #666;
  margin-top: 4px;
}
.status {
  font-size: 1.2em;
}
</style>