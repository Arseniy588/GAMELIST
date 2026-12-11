<script setup>
import { ref, computed, watch } from 'vue'

// Список игр
const defaultGames = [
  {
    id: 1,
    name: 'The Witcher 3: Wild Hunt',
    studio: 'CD Projekt Red',
    genre: 'RPG',
    year: 2015,
    description: 'Большая ролевая игра о ведьмаке Геральте, который ищет Цири.',
    completed: true,
    favorite: true
  },
  {
    id: 2,
    name: 'Minecraft',
    studio: 'Mojang Studios',
    genre: 'Песочница',
    year: 2011,
    description: 'Игра с открытым миром, где можно строить и исследовать.',
    completed: false,
    favorite: false
  },
  {
    id: 3,
    name: 'Red Dead Redemption 2',
    studio: 'Rockstar Games',
    genre: 'Приключения',
    year: 2018,
    description: 'История банды Ван дер Линде на Диком Западе.',
    completed: false,
    favorite: true
  },
  {
    id: 4,
    name: 'Portal 2',
    studio: 'Valve',
    genre: 'Головоломка',
    year: 2011,
    description: 'Головоломки с порталами и необычным юмором.',
    completed: true,
    favorite: false
  }
]

const genres = ['RPG', 'Песочница', 'Приключения', 'Головоломка', 'Экшен', 'Стратегия']

function loadGames() {
  try {
    const saved = localStorage.getItem('myGames')
    return saved ? JSON.parse(saved) : defaultGames
  } catch {
    return defaultGames
  }
}

const games = ref(loadGames())
const search = ref('')
const selectedMenu = ref('all')
const selectedGenre = ref('all')

const showForm = ref(false)
const editingId = ref(null)
const deleteId = ref(null)

const newName = ref('')
const newStudio = ref('')
const newGenre = ref('RPG')
const newYear = ref(new Date().getFullYear())
const newDescription = ref('')

// Статистика
const completedCount = computed(() =>
  games.value.filter(game => game.completed).length
)

const progress = computed(() => {
  if (games.value.length === 0) return 0
  return Math.round(completedCount.value / games.value.length * 100)
})

// Поиск и фильтрация
const filteredGames = computed(() => {
  let result = [...games.value]
  const query = search.value.toLowerCase().trim()

  if (query) {
    result = result.filter(game =>
      (game.name + ' ' + game.studio).toLowerCase().includes(query)
    )
  }

  if (selectedGenre.value !== 'all') {
    result = result.filter(game => game.genre === selectedGenre.value)
  }

  if (selectedMenu.value === 'completed') {
    result = result.filter(game => game.completed)
  } else if (selectedMenu.value === 'planned') {
    result = result.filter(game => !game.completed)
  } else if (selectedMenu.value === 'favorite') {
    result = result.filter(game => game.favorite)
  }

  return result
})

// Открытие формы для новой игры
function openForm() {
  editingId.value = null
  newName.value = ''
  newStudio.value = ''
  newGenre.value = 'RPG'
  newYear.value = new Date().getFullYear()
  newDescription.value = ''
  showForm.value = true
}

// Редактирование игры
function editGame(game) {
  editingId.value = game.id
  newName.value = game.name
  newStudio.value = game.studio
  newGenre.value = game.genre
  newYear.value = game.year
  newDescription.value = game.description
  showForm.value = true
}

// Добавление или сохранение игры
function saveGame() {
  const gameData = {
    name: newName.value.trim(),
    studio: newStudio.value.trim(),
    genre: newGenre.value,
    year: newYear.value,
    description: newDescription.value.trim()
  }

  if (!gameData.name) return

  if (editingId.value !== null) {
    const game = games.value.find(item => item.id === editingId.value)
    if (game) Object.assign(game, gameData)
  } else {
    games.value.push({
      id: Date.now(),
      ...gameData,
      completed: false,
      favorite: false
    })
  }

  showForm.value = false
}

// Изменение статуса и избранного
function toggleCompleted(game) {
  game.completed = !game.completed
}

function toggleFavorite(game) {
  game.favorite = !game.favorite
}

// Удаление игры
function removeGame() {
  games.value = games.value.filter(game => game.id !== deleteId.value)
  deleteId.value = null
}

// Сохранение списка в браузере
watch(games, value => {
  localStorage.setItem('myGames', JSON.stringify(value))
}, { deep: true })
</script>

<template>
  <header class="header">
    <div class="logo">GAME<span>LIST</span></div>
    <button class="add-button" @click="openForm">+ Добавить игру</button>
  </header>

  <main class="container">
    <section class="welcome">
      <h1>Моя игровая библиотека</h1>
      <p>Список игр, в которые я играю или планирую сыграть.</p>
    </section>

    <section class="statistics">
      <div class="stat-card">
        <span>Всего игр</span>
        <strong>{{ games.length }}</strong>
      </div>
      <div class="stat-card">
        <span>Пройдено</span>
        <strong>{{ completedCount }}</strong>
      </div>
      <div class="stat-card">
        <span>В избранном</span>
        <strong>{{ games.filter(game => game.favorite).length }}</strong>
      </div>
      <div class="stat-card">
        <span>Прохождение</span>
        <strong>{{ progress }}%</strong>
      </div>
    </section>

    <section class="progress-card">
      <div class="progress-title">
        <h2>Общий прогресс</h2>
        <span>{{ completedCount }} из {{ games.length }} игр</span>
      </div>
      <div class="progress-line">
        <div class="progress-value" :style="{ width: progress + '%' }"></div>
      </div>
    </section>

    <div class="content">
      <aside class="sidebar">
        <h2>МЕНЮ</h2>
        <button :class="{ active: selectedMenu === 'all' }" @click="selectedMenu = 'all'">
          Все игры
        </button>
        <button :class="{ active: selectedMenu === 'completed' }" @click="selectedMenu = 'completed'">
          Пройденные
        </button>
        <button :class="{ active: selectedMenu === 'planned' }" @click="selectedMenu = 'planned'">
          В планах
        </button>
        <button :class="{ active: selectedMenu === 'favorite' }" @click="selectedMenu = 'favorite'">
          Избранное
        </button>
      </aside>

      <section class="game-section">
        <div class="section-heading">
          <h2>Список игр</h2>
          <span>Найдено: {{ filteredGames.length }}</span>
        </div>

        <div class="filters">
          <input v-model="search" placeholder="Поиск по названию или студии">
          <select v-model="selectedGenre">
            <option value="all">Все жанры</option>
            <option v-for="genre in genres" :key="genre" :value="genre">
              {{ genre }}
            </option>
          </select>
        </div>

        <div v-if="filteredGames.length > 0" class="game-list">
          <article v-for="game in filteredGames" :key="game.id" class="game-card">
            <div class="game-cover">
              <span>GAME</span>
              <h3>{{ game.name }}</h3>
              <small>{{ game.year }}</small>
            </div>

            <div class="game-info">
              <div class="game-top">
                <span class="genre">{{ game.genre }}</span>
                <button class="favorite" @click="toggleFavorite(game)">
                  {{ game.favorite ? '♥' : '♡' }}
                </button>
              </div>

              <h3>{{ game.name }}</h3>
              <p class="studio">{{ game.studio }}</p>
              <p class="description">{{ game.description }}</p>

              <span class="status" :class="{ done: game.completed }">
                {{ game.completed ? 'Пройдена' : 'В планах' }}
              </span>

              <div class="game-actions">
                <button @click="toggleCompleted(game)">
                  {{ game.completed ? 'Вернуть в планы' : 'Отметить пройденной' }}
                </button>
                <button @click="editGame(game)">Изменить</button>
                <button class="delete-button" @click="deleteId = game.id">Удалить</button>
              </div>
            </div>
          </article>
        </div>

        <div v-else class="empty">
          Игры не найдены. Измени поиск или фильтр.
        </div>
      </section>
    </div>
  </main>

  <footer class="footer">
    GAME LIST — моя коллекция игр
  </footer>

  <!-- Форма добавления и редактирования -->
  <div v-if="showForm" class="modal-background" @click.self="showForm = false">
    <section class="modal">
      <button class="close-button" @click="showForm = false">×</button>
      <h2>{{ editingId !== null ? 'Изменить игру' : 'Добавить игру' }}</h2>

      <form @submit.prevent="saveGame">
        <label>
          Название игры
          <input v-model="newName" required placeholder="Название">
        </label>

        <label>
          Студия-разработчик
          <input v-model="newStudio" placeholder="Название студии">
        </label>

        <div class="form-row">
          <label>
            Жанр
            <select v-model="newGenre">
              <option v-for="genre in genres" :key="genre" :value="genre">
                {{ genre }}
              </option>
            </select>
          </label>

          <label>
            Год
            <input v-model.number="newYear" type="number" min="1970" required>
          </label>
        </div>

        <label>
          Описание
          <textarea v-model="newDescription" rows="3" placeholder="Краткое описание игры"></textarea>
        </label>

        <button class="save-button" type="submit">Сохранить</button>
      </form>
    </section>
  </div>

  <!-- Подтверждение удаления -->
  <div v-if="deleteId !== null" class="modal-background" @click.self="deleteId = null">
    <section class="modal">
      <h2>Удалить игру?</h2>
      <p>Ты действительно хочешь удалить эту игру из списка?</p>
      <div class="confirm-buttons">
        <button @click="deleteId = null">Отмена</button>
        <button class="delete-button" @click="removeGame">Удалить</button>
      </div>
    </section>
  </div>
</template>
