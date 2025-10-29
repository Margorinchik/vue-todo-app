<template>
  <div id="app">
    <div class="container">
      <header class="app-header">
        <h1>Мой Список Дел</h1>
        <p>Организация задач эффективно и красиво</p>
      </header>
      
      <main class="main-content">
        <div class="tasks-stats">
          Всего задач: <strong>{{ tasks.length }}</strong>
        </div>
        
        <div class="tasks-container">
          <TaskItem 
            v-for="task in tasks" 
            :key="task.id" 
            :task="task"
            class="task-item"
          />
        </div>
        
        <div v-if="tasks.length === 0" class="empty-state">
        Поздравляем! Все задачи выполнены!
        </div>
      </main>
    </div>
  </div>
</template>

<script>
import TaskItem from './components/TaskItem.vue'

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        {
          id: 1,
          title: 'Сходить на пары',
        },
        {
          id: 2,
          title: 'Покушать после пар',
        },
        {
          id: 3,
          title: 'После обеда лечь спать',
        },
        {
          id: 4,
          title: 'После сна сделать домашку',
        }
      ]
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

.app-header {
  text-align: center;
  margin-bottom: 40px;
  color: white;
}

.app-header h1 {
  font-size: 2.5em;
  margin-bottom: 10px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.app-header p {
  font-size: 1.2em;
  opacity: 0.9;
}

.main-content {
  background: white;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.tasks-stats {
  text-align: center;
  margin-bottom: 25px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
  font-size: 1.1em;
  color: #495057;
}

.tasks-container {
  display: grid;
  gap: 20px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #6c757d;
  font-size: 1.3em;
  background: #f8f9fa;
  border-radius: 15px;
  border: 2px dashed #dee2e6;
}

/* Адаптивность */
@media (max-width: 768px) {
  .container {
    padding: 10px;
  }
  
  .app-header h1 {
    font-size: 2em;
  }
  
  .main-content {
    padding: 20px;
  }
}
</style>