<template>
  <div>
    <h2>Упражнения:</h2>
    <ul>
      <li v-for="ex in exercises" :key="ex.name">
        {{ ex.name }}
        <button @click="toggleExercise(ex)">
          {{ isSelected(ex.name) ? 'Убрать' : 'Выбрать' }}
        </button>
      </li>
    </ul>

    <h2>Выбранные ({{ selected.length }}):</h2>
    <ul>
      <li v-for="item in selected" :key="item.name">
        <strong>{{ item.name }}</strong>
        — Подходы: <input type="number" v-model.number="item.sets" min="1" style="width:50px" />
        — Вес (кг): <input type="number" v-model.number="item.weight" min="0" style="width:60px" />
      </li>
    </ul>

    <button v-if="selected.length > 0" @click="resetAll">Сбросить всё</button>

    <h2>Нагрузка на мышцы:</h2>

    <svg viewBox="0 0 360 280" width="550" style="border:1px solid #ccc; background:#fafafa">
      <text x="80" y="12" text-anchor="middle" font-size="11" font-weight="bold">Спереди</text>

      <circle cx="80" cy="32" r="14" fill="#ddd" stroke="#999" />
      <rect x="75" y="46" width="10" height="8" fill="#ddd" stroke="#999" />

      <ellipse cx="52" cy="62" rx="14" ry="9" :fill="muscleColor('shoulders')" stroke="#888" />
      <ellipse cx="108" cy="62" rx="14" ry="9" :fill="muscleColor('shoulders')" stroke="#888" />

      <ellipse cx="67" cy="80" rx="12" ry="10" :fill="muscleColor('chest')" stroke="#888" />
      <ellipse cx="93" cy="80" rx="12" ry="10" :fill="muscleColor('chest')" stroke="#888" />

      <ellipse cx="35" cy="95" rx="6" ry="17" :fill="muscleColor('biceps')" stroke="#888" />
      <ellipse cx="125" cy="95" rx="6" ry="17" :fill="muscleColor('biceps')" stroke="#888" />

      <rect x="68" y="92" width="24" height="35" rx="3" :fill="muscleColor('core')" stroke="#888" />

      <ellipse cx="71" cy="160" rx="11" ry="26" :fill="muscleColor('quads')" stroke="#888" />
      <ellipse cx="89" cy="160" rx="11" ry="26" :fill="muscleColor('quads')" stroke="#888" />

      <ellipse cx="70" cy="215" rx="7" ry="18" :fill="muscleColor('calves')" stroke="#888" />
      <ellipse cx="90" cy="215" rx="7" ry="18" :fill="muscleColor('calves')" stroke="#888" />

      <text x="270" y="12" text-anchor="middle" font-size="11" font-weight="bold">Сзади</text>

      <circle cx="270" cy="32" r="14" fill="#ddd" stroke="#999" />
      <rect x="265" y="46" width="10" height="8" fill="#ddd" stroke="#999" />

      <ellipse cx="242" cy="62" rx="14" ry="9" :fill="muscleColor('shoulders')" stroke="#888" />
      <ellipse cx="298" cy="62" rx="14" ry="9" :fill="muscleColor('shoulders')" stroke="#888" />

      <rect x="252" y="70" width="36" height="22" rx="3" :fill="muscleColor('back')" stroke="#888" />
      <rect x="256" y="94" width="28" height="16" rx="3" :fill="muscleColor('back')" stroke="#888" />

      <ellipse cx="225" cy="95" rx="6" ry="17" :fill="muscleColor('triceps')" stroke="#888" />
      <ellipse cx="315" cy="95" rx="6" ry="17" :fill="muscleColor('triceps')" stroke="#888" />

      <ellipse cx="270" cy="135" rx="16" ry="10" :fill="muscleColor('glutes')" stroke="#888" />

      <ellipse cx="261" cy="160" rx="11" ry="26" :fill="muscleColor('hamstrings')" stroke="#888" />
      <ellipse cx="279" cy="160" rx="11" ry="26" :fill="muscleColor('hamstrings')" stroke="#888" />

      <ellipse cx="260" cy="215" rx="7" ry="18" :fill="muscleColor('calves')" stroke="#888" />
      <ellipse cx="280" cy="215" rx="7" ry="18" :fill="muscleColor('calves')" stroke="#888" />
    </svg>

    <h3>Детали нагрузки:</h3>
    <ul>
      <li v-for="(name, key) in muscleNames" :key="key">
        <span
          :style="{ display:'inline-block', width:'16px', height:'16px', background: muscleColor(key), border:'1px solid #999', verticalAlign:'middle', marginRight:'6px' }"
        ></span>
        {{ name }}: <strong>{{ muscleLoads[key] || 0 }}</strong>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const exercises = ref([
  {
    name: 'Приседания со штангой',
    muscles: { quads: 1, glutes: 0.8, hamstrings: 0.4, core: 0.3, calves: 0.2 }
  },
  {
    name: 'Жим лежа',
    muscles: { chest: 1, triceps: 0.6, shoulders: 0.4 }
  },
  {
    name: 'Становая тяга',
    muscles: { back: 1, glutes: 0.8, hamstrings: 0.7, quads: 0.3, core: 0.4 }
  },
  {
    name: 'Армейский жим стоя',
    muscles: { shoulders: 1, triceps: 0.5, core: 0.3 }
  },
  {
    name: 'Подтягивания на турнике',
    muscles: { back: 1, biceps: 0.7, core: 0.2 }
  }
])

const muscleNames = {
  shoulders: 'Дельты',
  chest: 'Грудь',
  back: 'Спина',
  biceps: 'Бицепс',
  triceps: 'Трицепс',
  core: 'Пресс',
  glutes: 'Ягодицы',
  quads: 'Квадрицепсы',
  hamstrings: 'Задняя поверхность бедра',
  calves: 'Икры'
}

const selected = ref([])

const isSelected = (name) => selected.value.some(item => item.name === name)

const toggleExercise = (ex) => {
  if (isSelected(ex.name)) {
    selected.value = selected.value.filter(item => item.name !== ex.name)
  } else {
    selected.value.push({ name: ex.name, sets: 3, weight: 20 })
  }
}

const resetAll = () => {
  selected.value = []
}

const muscleLoads = computed(() => {
  const loads = {}
  for (const item of selected.value) {
    const ex = exercises.value.find(e => e.name === item.name)
    if (!ex) continue
    const load = item.sets * item.weight
    for (const [muscle, factor] of Object.entries(ex.muscles)) {
      loads[muscle] = (loads[muscle] || 0) + Math.round(load * factor)
    }
  }
  return loads
})

const muscleColor = (muscle) => {
  const load = muscleLoads.value[muscle] || 0
  if (load === 0) return '#e0e0e0'

  const allLoads = Object.values(muscleLoads.value)
  const maxLoad = Math.max(...allLoads, 1)
  const t = Math.min(load / maxLoad, 1)

  const hue = Math.round(120 * (1 - t))
  return `hsl(${hue}, 80%, 50%)`
}
</script>