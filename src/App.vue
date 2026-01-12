<script setup>
import { computed, onMounted, ref, watch } from 'vue';


  const task = ref('')
  const tasks = ref([])
  const count = ref(0)

  const countDone = computed(() =>
  tasks.value.filter(t => t.done).length
  )


   onMounted(() => {
    const savedTasks = localStorage.getItem('tasks')
    if (savedTasks) {
      tasks.value = JSON.parse(savedTasks)
      count.value = tasks.value.length
    }
  })



  watch(tasks, (newTasks) => {
    localStorage.setItem('tasks', JSON.stringify(newTasks))
    count.value = newTasks.length
  }, { deep: true})

  const addNewTask = () => {
    
    if (!task.value || task.value === '') {
      return;
    }

    const exists = tasks.value.some(
      t => t.name.toLowerCase().trim() === task.value.toLowerCase().trim()
    )

    if (exists) {
      alert("Task already exists!")
      return
    }

    tasks.value.push({
      id: Date.now(),
      name: task.value,
      done: false
    })

    task.value = ''

  }


  const toggleTask = (id) => {
    const task = tasks.value.find(task => task.id === id)

    if (!task) {
      return
    }

    if (task.done === true) {
      task.done = false
    } else {
      task.done = true
    }
    
  }


  const deleteTask = (id) => {
    const index = tasks.value.findIndex(task => task.id === id)

    if (index === -1) return

    tasks.value.splice(index, 1)

  }


  const deleteAllTasks = () => {

    if (tasks.value.length < 1) {
      alert("There is no tasks to delete!")
      return
    }

    tasks.value.splice(0, tasks.value.length)

  }
 

  const deleteAllDoneTasks = () => {

    if (tasks.value.length < 1) {
      alert("There is no tasks to delete!")
      return
    }

    const doneTasks = tasks.value.some(
      t => t.done
    )

    if (!doneTasks) {
      alert("There is no done tasks to delete!")
      return
    }
    
    tasks.value = tasks.value.filter(task => !task.done)
  }


</script>





<template>
  <div
    class="min-h-screen flex flex-col items-center justify-center
           bg-gradient-to-b from-emerald-500 via-emerald-600 to-slate-800"
  >
    <!-- Card -->
    <div class="w-[450px] bg-gray-100 rounded shadow-lg overflow-hidden">

      <!-- Header -->
      <div class="flex items-center gap-2 p-4 bg-gray-200">
        <div class="pill pill-blue">
          Tasks
          <span class="pill-badge">{{ count }}</span>
        </div>

        <div class="pill pill-blue">
          Tasks Done
          <span class="pill-badge">{{ countDone }}</span>
        </div>

        <div class="ml-auto pill pill-red">
         <button type="button" @click="deleteAllDoneTasks">
            🗑 Tasks Done
         </button> 
        </div>

        <div class="pill pill-red">
         <button type="button" @click="deleteAllTasks">
            🗑 Tasks
         </button> 
        </div>
      </div>

      <!-- Tasks -->
      <div class="p-4 space-y-4">


        <div v-for="task in tasks" :key="task.id" class="task-card">
            <button
              type="button"
              class="check"
              :class="{ done: task.done }"
              @click="toggleTask(task.id)"
            >
              ✔
            </button>

            <span class="flex-1" :class="{ 'line-through text-gray-400': task.done }">{{ task.name }}</span>

            <button type="button" @click="deleteTask(task.id)" class="tash">
              🗑
            </button>
        </div>


      </div>

      <!-- Input -->
      <div class="p-4 border-t bg-white">
        <div class="relative">
          <input
            v-model="task"
            placeholder="New task"
            class="w-full rounded-full border-2 border-blue-600
                   px-6 py-3 pr-14 text-sm outline-none"
          />
          <button
            @click="addNewTask"
            class="absolute right-1 top-1/2 -translate-y-1/2
                   w-10 h-10 rounded-full bg-blue-600
                   text-white text-2xl flex items-center justify-center"
          >
            +
          </button>
        </div>
      </div>

    </div>
  </div>
</template>




<style scoped>
.pill {
  @apply flex items-center gap-2
         px-4 py-2 rounded-full
         text-sm font-medium text-white;
}

.pill-blue {
  @apply bg-blue-600;
}

.pill-red {
  @apply bg-red-500 rounded-lg;
}

.pill-badge {
  @apply bg-white text-blue-600
         min-w-[20px] h-[20px] px-1
         rounded-full flex items-center justify-center
         text-xs font-bold;
}

.task-card {
  @apply flex items-center gap-4
         bg-white rounded border
         px-4 py-3 shadow-sm;
}

.check {
  @apply w-6 h-6 rounded-full
         border-2 border-emerald-500
         text-emerald-500
         flex items-center justify-center
         text-sm;
}

.check.done {
  @apply bg-emerald-500 text-white;
}

.trash {
  @apply text-gray-400 hover:text-red-500 cursor-pointer;
}
</style>
