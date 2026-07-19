<script>
  import { onMount } from 'svelte';
  import { Button, TextInput, Card, Checkbox, Badge } from '../components/index.js';

  let todos = [];
  let newTodoText = '';
  let filter = 'all'; // all, active, completed
  let error = '';

  // Load todos from localStorage on mount
  onMount(() => {
    loadTodos();
  });

  // Load todos from localStorage
  function loadTodos() {
    const saved = localStorage.getItem('todos');
    if (saved) {
      try {
        todos = JSON.parse(saved);
      } catch (e) {
        console.error('Failed to load todos:', e);
        todos = [];
      }
    }
  }

  // Save todos to localStorage
  function saveTodos() {
    localStorage.setItem('todos', JSON.stringify(todos));
  }

  // Add new todo
  function addTodo() {
    if (!newTodoText.trim()) {
      error = 'Please enter a task';
      return;
    }

    const newTodo = {
      id: Date.now(),
      text: newTodoText.trim(),
      completed: false,
      createdAt: new Date().toLocaleString()
    };

    todos = [...todos, newTodo];
    saveTodos();
    newTodoText = '';
    error = '';
  }

  // Toggle todo completion
  function toggleTodo(id) {
    todos = todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    );
    saveTodos();
  }

  // Delete todo
  function deleteTodo(id) {
    todos = todos.filter(todo => todo.id !== id);
    saveTodos();
  }

  // Clear completed todos
  function clearCompleted() {
    todos = todos.filter(todo => !todo.completed);
    saveTodos();
  }

  // Filter todos
  $: filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });

  // Statistics
  $: totalTodos = todos.length;
  $: completedTodos = todos.filter(todo => todo.completed).length;
  $: activeTodos = totalTodos - completedTodos;
  $: completionPercentage = totalTodos > 0 ? Math.round((completedTodos / totalTodos) * 100) : 0;

  // Handle Enter key
  function handleKeyPress(e) {
    if (e.key === 'Enter') {
      addTodo();
    }
  }
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 py-8 px-4">
  <div class="max-w-2xl mx-auto">
    <!-- Header -->
    <div class="text-center mb-8">
      <h1 class="text-4xl font-bold text-gray-800 mb-2">📝 My Todo List</h1>
      <p class="text-gray-600">Organize your tasks and boost productivity</p>
    </div>

    <!-- Stats Card -->
    <Card title="Progress" bordered={true} class="mb-6">
      <div class="grid grid-cols-3 gap-4">
        <div class="text-center">
          <p class="text-2xl font-bold text-blue-600">{totalTodos}</p>
          <p class="text-sm text-gray-600">Total Tasks</p>
        </div>
        <div class="text-center">
          <p class="text-2xl font-bold text-green-600">{completedTodos}</p>
          <p class="text-sm text-gray-600">Completed</p>
        </div>
        <div class="text-center">
          <p class="text-2xl font-bold text-orange-600">{activeTodos}</p>
          <p class="text-sm text-gray-600">Active</p>
        </div>
      </div>
      <div class="mt-4">
        <div class="flex justify-between items-center mb-2">
          <span class="text-sm font-medium text-gray-700">Completion Rate</span>
          <span class="text-sm font-bold text-blue-600">{completionPercentage}%</span>
        </div>
        <div class="w-full bg-gray-200 rounded-full h-3">
          <div
            class="bg-gradient-to-r from-blue-500 to-indigo-600 h-3 rounded-full transition-all duration-300"
            style="width: {completionPercentage}%"
          />
        </div>
      </div>
    </Card>

    <!-- Add Todo Form -->
    <Card title="Add New Task" bordered={true} class="mb-6">
      <div class="flex gap-2">
        <TextInput
          placeholder="What needs to be done?"
          bind:value={newTodoText}
          on:keypress={handleKeyPress}
          error={error}
        />
        <Button variant="primary" size="md" onClick={addTodo} class="flex-shrink-0">
          Add
        </Button>
      </div>
    </Card>

    <!-- Filter Buttons -->
    <div class="flex gap-2 mb-6 flex-wrap">
      <button
        on:click={() => (filter = 'all')}
        class={`px-4 py-2 rounded-lg font-medium transition ${
          filter === 'all'
            ? 'bg-blue-600 text-white'
            : 'bg-white text-gray-700 border border-gray-300 hover:bg-gray-50'
        }`}
      >
        All ({totalTodos})
      </button>
      <button
        on:click={() => (filter = 'active')}
        class={`px-4 py-2 rounded-lg font-medium transition ${
          filter === 'active'
            ? 'bg-blue-600 text-white'
            : 'bg-white text-gray-700 border border-gray-300 hover:bg-gray-50'
        }`}
      >
        Active ({activeTodos})
      </button>
      <button
        on:click={() => (filter = 'completed')}
        class={`px-4 py-2 rounded-lg font-medium transition ${
          filter === 'completed'
            ? 'bg-blue-600 text-white'
            : 'bg-white text-gray-700 border border-gray-300 hover:bg-gray-50'
        }`}
      >
        Completed ({completedTodos})
      </button>
    </div>

    <!-- Todos List -->
    <Card title="Tasks" bordered={true} class="mb-6">
      {#if filteredTodos.length === 0}
        <div class="text-center py-8">
          <p class="text-gray-500 text-lg">
            {filter === 'all'
              ? 'No tasks yet. Add one to get started!'
              : filter === 'active'
                ? 'All tasks completed! 🎉'
                : 'No completed tasks yet.'}
          </p>
        </div>
      {:else}
        <div class="space-y-2">
          {#each filteredTodos as todo (todo.id)}
            <div
              class="flex items-center gap-3 p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition group"
            >
              <Checkbox
                id={`todo-${todo.id}`}
                checked={todo.completed}
                on:change={() => toggleTodo(todo.id)}
              />
              <div class="flex-grow">
                <label
                  for={`todo-${todo.id}`}
                  class={`cursor-pointer text-base ${
                    todo.completed
                      ? 'line-through text-gray-400'
                      : 'text-gray-800 font-medium'
                  }`}
                >
                  {todo.text}
                </label>
                <p class="text-xs text-gray-500 mt-1">{todo.createdAt}</p>
              </div>
              <div class="flex items-center gap-2">
                {#if todo.completed}
                  <Badge variant="success" size="sm">Done</Badge>
                {/if}
                <button
                  on:click={() => deleteTodo(todo.id)}
                  class="px-3 py-1 text-sm font-medium text-red-600 bg-red-50 rounded-lg hover:bg-red-100 transition opacity-0 group-hover:opacity-100"
                >
                  Delete
                </button>
              </div>
            </div>
          {/each}
        </div>
      {/if}
    </Card>

    <!-- Action Buttons -->
    {#if completedTodos > 0}
      <div class="flex gap-2 mb-6">
        <Button variant="secondary" onClick={clearCompleted} class="w-full">
          Clear Completed ({completedTodos})
        </Button>
      </div>
    {/if}

    <!-- Footer -->
    <div class="text-center text-gray-600 text-sm">
      <p>💾 Your tasks are automatically saved to your browser's local storage</p>
    </div>
  </div>
</div>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }
</style>