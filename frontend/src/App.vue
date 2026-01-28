<script setup lang="ts">
import { ref, onMounted } from 'vue';
import axios from 'axios';

interface Todo {
  id: number;
  content: string;
  completed: boolean;
}

const todos = ref<Todo[]>([]);
const newTodo = ref('');
const loading = ref(false);

const fetchTodos = async () => {
  try {
    const res = await axios.get('/api/todos');
    todos.value = res.data;
  } catch (err) {
    console.error('Failed to fetch todos', err);
  }
};

const addTodo = async () => {
  if (!newTodo.value.trim()) return;
  loading.value = true;
  try {
    const res = await axios.post('/api/todos', { content: newTodo.value });
    todos.value.unshift(res.data);
    newTodo.value = '';
  } catch (err) {
    console.error('Failed to add todo', err);
  } finally {
    loading.value = false;
  }
};

const toggleTodo = async (todo: Todo) => {
  try {
    const updated = !todo.completed;
    // Optimistic update
    todo.completed = updated;
    await axios.put(`/api/todos/${todo.id}`, { completed: updated });
  } catch (err) {
    // Revert on failure
    todo.completed = !todo.completed;
    console.error('Failed to update todo', err);
  }
};

const deleteTodo = async (id: number) => {
  try {
    await axios.delete(`/api/todos/${id}`);
    todos.value = todos.value.filter(t => t.id !== id);
  } catch (err) {
    console.error('Failed to delete todo', err);
  }
};

onMounted(fetchTodos);
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-gray-900 via-purple-900 to-violet-900 p-4 font-sans">
    <div class="w-full max-w-md bg-white/10 backdrop-blur-xl rounded-3xl shadow-2xl border border-white/20 overflow-hidden">
      
      <!-- Header -->
      <div class="p-8 pb-4">
        <h1 class="text-4xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-pink-300 to-violet-300 mb-2">
          Focus
        </h1>
        <p class="text-gray-400 text-sm">What do you want to achieve today?</p>
      </div>

      <!-- Input -->
      <div class="px-8 py-4">
        <div class="relative group">
          <input 
            v-model="newTodo" 
            @keyup.enter="addTodo"
            type="text" 
            placeholder="Add a new task..." 
            class="w-full bg-black/20 text-white placeholder-gray-500 rounded-xl py-4 px-6 focus:outline-none focus:ring-2 focus:ring-purple-500/50 transition-all border border-transparent focus:border-purple-500/30"
          />
          <button 
            @click="addTodo"
            :disabled="loading || !newTodo.trim()"
            class="absolute right-2 top-2 bottom-2 aspect-square bg-purple-600 hover:bg-purple-500 text-white rounded-lg flex items-center justify-center transition-all disabled:opacity-50 disabled:cursor-not-allowed group-focus-within:bg-purple-500"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
            </svg>
          </button>
        </div>
      </div>

      <!-- List -->
      <div class="px-8 pb-8">
        <div class="space-y-3 max-h-[60vh] overflow-y-auto pr-2 custom-scrollbar">
          <TransitionGroup name="list">
            <div 
              v-for="todo in todos" 
              :key="todo.id"
              class="group flex items-center justify-between p-4 bg-white/5 hover:bg-white/10 rounded-xl transition-all border border-white/5 hover:border-white/10"
            >
              <div class="flex items-center gap-4 overflow-hidden">
                <button 
                  @click="toggleTodo(todo)"
                  class="flex-shrink-0 w-6 h-6 rounded-full border-2 flex items-center justify-center transition-colors"
                  :class="todo.completed ? 'bg-green-500 border-green-500' : 'border-gray-500 hover:border-purple-400'"
                >
                  <svg v-if="todo.completed" xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                  </svg>
                </button>
                <span 
                  class="truncate text-lg transition-all"
                  :class="todo.completed ? 'text-gray-500 line-through' : 'text-gray-100'"
                >
                  {{ todo.content }}
                </span>
              </div>
              
              <button 
                @click="deleteTodo(todo.id)"
                class="opacity-0 group-hover:opacity-100 text-gray-400 hover:text-red-400 transition-all p-2 rounded-lg hover:bg-white/5"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </TransitionGroup>
          
          <div v-if="todos.length === 0" class="text-center py-10 text-gray-500">
            <p>No tasks yet. Add one to get started!</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateY(20px);
}

/* Custom Scrollbar */
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
}
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background-color: rgba(255, 255, 255, 0.2);
}
</style>
