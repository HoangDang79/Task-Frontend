<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Task {
  title: string
  description: string
  deadline: string
  done: boolean
}

const tasks = ref<Task[]>([])

function loadTasks() {
  const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
  const endpoint = baseUrl + '/tasks'

  fetch(endpoint)
      .then(response => response.json())
      .then((result: Task[]) => {
        tasks.value = result
      })
      .catch(error => console.log('error', error))
}

onMounted(() => {
  loadTasks()
})
</script>

<template>
  <div class="task-container">
    <h2>Aufgabenliste</h2>

    <ul>
      <li
          v-for="task in tasks"
          :key="task.title"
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