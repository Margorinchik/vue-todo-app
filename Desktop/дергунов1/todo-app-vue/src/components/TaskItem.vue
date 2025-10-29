<template>
  <div class="task-card">
    <div class="task-header">
      <h3 class="task-title">{{ task.title }}</h3>
      <span class="task-id">#{{ task.id }}</span>
    </div>
    <div class="task-content">
      <p class="task-text">{{ task.text }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    task: {
      type: Object,
      required: true,
      validator: function(value) {
        // Проверяем, что объект task содержит все необходимые поля
        return (
          value.hasOwnProperty('id') &&
          value.hasOwnProperty('title') && 
          value.hasOwnProperty('text')
        )
      }
    }
  }
}
</script>

<style scoped>
.task-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  border-left: 4px solid #42b883;
  transition: all 0.3s ease;
  margin-bottom: 15px;
}

.task-card:hover {
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.task-title {
  color: #2c3e50;
  font-size: 1.2em;
  font-weight: 600;
  margin: 0;
}

.task-id {
  background: #42b883;
  color: white;
  padding: 4px 8px;
  border-radius: 20px;
  font-size: 0.8em;
  font-weight: 600;
}

.task-content {
  margin-top: 10px;
}

.task-text {
  color: #666;
  line-height: 1.5;
  margin: 0;
  font-size: 1em;
}
</style>