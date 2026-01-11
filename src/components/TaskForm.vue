<template>
  <div class="task-form-container">
    <div class="card">
      <h1 class="title">Добавить новую задачу</h1>

      <form @submit.prevent="handleSubmit" class="form">
        <!-- Поле: Название задачи -->
        <div class="form-group">
          <label for="title" class="label">Название задачи *</label>
          <input
              v-model="formData.title"
              type="text"
              id="title"
              class="input"
              :class="{ 'input-error': errors.title }"
              placeholder="Введите название задачи"
          />
          <span v-if="errors.title" class="error-message">{{ errors.title }}</span>
        </div>

        <!-- Поле: Дата выполнения -->
        <div class="form-group">
          <label for="comp_date" class="label">Дата выполнения *</label>
          <input
              v-model="formData.comp_date"
              type="date"
              id="comp_date"
              class="input"
              :class="{ 'input-error': errors.comp_date }"
          />
          <span v-if="errors.comp_date" class="error-message">{{ errors.comp_date }}</span>
        </div>

        <!-- Поле: Автор -->
        <div class="form-group">
          <label for="author" class="label">Автор *</label>
          <input
              v-model="formData.author"
              type="text"
              id="author"
              class="input"
              :class="{ 'input-error': errors.author }"
              placeholder="Имя автора"
          />
          <span v-if="errors.author" class="error-message">{{ errors.author }}</span>
        </div>

        <!-- Кнопка отправки -->
        <button
            type="submit"
            class="submit-btn"
            :disabled="isSubmitting"
        >
          <span v-if="isSubmitting">Отправка...</span>
          <span v-else>Добавить задачу</span>
        </button>
      </form>

      <!-- Сообщение об успехе -->
      <div v-if="successMessage" class="message success">
        {{ successMessage }}
      </div>

      <!-- Общее сообщение об ошибке -->
      <div v-if="errorMessage" class="message error">
        {{ errorMessage }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

// API конфигурация
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000'

// Реактивные данные формы
const formData = reactive({
  title: '',
  comp_date: '',
  author: ''
})

// Ошибки от сервера
const errors = reactive({
  title: '',
  comp_date: '',
  author: ''
})

// Сообщения
const successMessage = ref('')
const errorMessage = ref('')

// Состояние отправки
const isSubmitting = ref(false)

// Форматирование даты в DD.MM.YYYY
const formatDate = (dateString) => {
  if (!dateString) return ''
  const date = new Date(dateString)
  const day = String(date.getDate()).padStart(2, '0')
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const year = date.getFullYear()
  return `${day}.${month}.${year}`
}

// Очистка всех сообщений и ошибок
const clearMessages = () => {
  successMessage.value = ''
  errorMessage.value = ''
  errors.title = ''
  errors.comp_date = ''
  errors.author = ''
}

// Обработка отправки формы
const handleSubmit = async () => {
  // Очищаем предыдущие сообщения
  clearMessages()

  isSubmitting.value = true

  try {
    // Подготовка данных (без всякой валидации!)
    const payload = {
      title: formData.title,
      comp_date: formatDate(formData.comp_date),
      author: formData.author
    }

    // Отправляем как есть, полагаясь на серверную валидацию
    const response = await axios.post(`${API_BASE_URL}/tasks`, payload, {
      headers: {
        'Content-Type': 'application/json'
      }
    })

    // Успешный ответ
    if (response.status === 201) {
      successMessage.value = 'Данные успешно добавлены в базу данных!'

      // Сброс формы
      formData.title = ''
      formData.comp_date = ''
      formData.author = ''

      // Автоскрытие сообщения через 5 секунд
      setTimeout(() => {
        successMessage.value = ''
      }, 5000)
    }

  } catch (error) {
    // Обработка ошибок от сервера
    if (error.response) {
      const { status, data } = error.response

      if (status === 400 && data.error && data.error.message) {
        // Сервер вернул ошибки валидации для полей
        const serverErrors = data.error.message

        // Отображаем ошибки под соответствующими полями
        if (serverErrors.title) errors.title = serverErrors.title
        if (serverErrors.comp_date) errors.comp_date = serverErrors.comp_date
        if (serverErrors.author) errors.author = serverErrors.author

        // Общее сообщение об ошибке
        errorMessage.value = 'Пожалуйста, исправьте ошибки в форме'
      } else {
        // Другие ошибки сервера
        errorMessage.value = `Ошибка сервера: ${status}`
      }
    } else if (error.request) {
      // Нет ответа от сервера
      errorMessage.value = 'Сетевая ошибка. Проверьте подключение к серверу.'
    } else {
      // Ошибка в настройке запроса
      errorMessage.value = 'Ошибка при отправке запроса'
    }

    // Автоскрытие ошибки через 7 секунд
    setTimeout(() => {
      errorMessage.value = ''
    }, 7000)
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.task-form-container {
  width: 100%;
  max-width: 500px;
  margin: 0 auto;
}

.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  padding: 40px;
  width: 100%;
}

.title {
  color: #333;
  text-align: center;
  margin-bottom: 30px;
  font-size: 28px;
  font-weight: 600;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  position: relative;
}

.label {
  font-weight: 500;
  margin-bottom: 8px;
  color: #444;
  font-size: 14px;
}

.input {
  padding: 12px 16px;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 16px;
  transition: all 0.3s;
  background-color: #f9fafb;
}

.input:focus {
  outline: none;
  border-color: #3b82f6;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.input-error {
  border-color: #dc2626 !important;
  background-color: #fef2f2;
}

.input-error:focus {
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1);
}

.error-message {
  color: #dc2626;
  font-size: 14px;
  margin-top: 4px;
  position: absolute;
  bottom: -20px;
}

.submit-btn {
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 14px 24px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 30px;
}

.submit-btn:hover:not(:disabled) {
  background-color: #2563eb;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
}

.submit-btn:active:not(:disabled) {
  transform: translateY(0);
}

.submit-btn:disabled {
  background-color: #9ca3af;
  cursor: not-allowed;
  opacity: 0.7;
}

.message {
  margin-top: 24px;
  padding: 16px;
  border-radius: 8px;
  font-weight: 500;
  text-align: center;
  animation: slideIn 0.3s ease;
}

.message.success {
  background-color: #d1fae5;
  color: #065f46;
  border: 1px solid #a7f3d0;
}

.message.error {
  background-color: #fee2e2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Адаптивность */
@media (max-width: 640px) {
  .card {
    padding: 24px;
  }

  .title {
    font-size: 24px;
  }
}
</style>