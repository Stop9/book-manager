<template>
  <div :class="['book-card', { completed: book.completed }]">
    <div class="book-info">
      <h3>{{ book.title }}</h3>
      <p class="author">{{ book.author }}</p>
      <span class="genre">{{ book.genre }}</span>
    </div>
    
    <div class="book-actions">
      <!-- Рейтинг (только для прочитанных) -->
      <div v-if="book.completed" class="rating">
        <span 
          v-for="star in 5" 
          :key="star"
          @click="$emit('rate', star)"
          :style="{ cursor: 'pointer' }"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>
      </div>
      
      <!-- Кнопка "Прочитано" -->
      <button class="btn btn-primary" @click="$emit('toggle')">
        {{ book.completed ? 'Не прочитано' : 'Прочитано' }}
      </button>
      
      <!-- Кнопка удаления -->
      <button class="btn btn-danger" @click="$emit('delete')">
        Удалить
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
defineEmits(['toggle', 'delete', 'rate'])
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s;
}

.book-card.completed {
  background: #f0f7f0;
  opacity: 0.8;
}

.book-info {
  flex: 1;
}

.book-info h3 {
  margin-bottom: 4px;
  color: #333;
}

.author {
  color: #666;
  font-size: 0.9em;
  margin-bottom: 4px;
}

.genre {
  background: #e0e0e0;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8em;
}

.book-actions {
  display: flex;
  gap: 8px;
  align-items: center;
}

.rating {
  display: flex;
  gap: 2px;
}

.rating span {
  font-size: 20px;
  color: gold;
}

.btn {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9em;
  transition: background 0.3s;
}

.btn-primary {
  background: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background: #45a049;
}

.btn-danger {
  background: #f44336;
  color: white;
}

.btn-danger:hover {
  background: #da190b;
}
</style>