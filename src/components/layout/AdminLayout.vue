<template>
  <div class="min-h-screen xl:flex">
    <app-sidebar />
    <Backdrop />
    <div
      class="flex-1 transition-all duration-300 ease-in-out"
      :class="[isExpanded || isHovered ? 'lg:ml-[290px]' : 'lg:ml-[90px]']"
    >
      <app-header />
      <div class="p-4 mx-auto max-w-(--breakpoint-2xl) md:p-6">
        <slot></slot>
      </div>
    </div>
  </div>
</template>

<script setup>
import AppSidebar from './AppSidebar.vue'
import AppHeader from './AppHeader.vue'
import { useSidebar } from '@/composables/useSidebar'
import Backdrop from './Backdrop.vue'
const { isExpanded, isHovered } = useSidebar()

const currentUser = localStorage.getItem('currentUser')
let seriesData = JSON.parse(localStorage.getItem('expensesData'))
if (seriesData == null) {
  seriesData = {
    'ivan@example.ru': [
      50180, 40190, 45170, 56160, 43175, 49165, 40170, 43205, 46230, 30210, 44011, 40359,
    ],
  }
  localStorage.setItem('expensesData', JSON.stringify(seriesData))
}

if (seriesData[currentUser] == null) {
  seriesData[currentUser] = new Array(12).fill(0)
  localStorage.setItem('expensesData', JSON.stringify(seriesData))
}

console.log(seriesData)

let necessaryExpensesData = JSON.parse(localStorage.getItem('necessaryExpensesData'))
if (necessaryExpensesData == null) {
  necessaryExpensesData = {
    'ivan@example.ru': [
      20180, 20190, 25170, 26160, 23175, 29165, 20170, 23205, 26230, 20210, 20226, 20359,
    ],
  }
  localStorage.setItem('necessaryExpensesData', JSON.stringify(necessaryExpensesData))
}

if (necessaryExpensesData[currentUser] == null) {
  necessaryExpensesData[currentUser] = new Array(12).fill(0)
  localStorage.setItem('necessaryExpensesData', JSON.stringify(necessaryExpensesData))
}

console.log(necessaryExpensesData)

let income = JSON.parse(localStorage.getItem('incomeData'))
if (income == null) {
  income = {
    'ivan@example.ru': new Array(12).fill(70000),
  }
  localStorage.setItem('incomeData', JSON.stringify(income))
}
if (income[currentUser] == null) {
  income[currentUser] = new Array(12).fill(70000)
  localStorage.setItem('incomeData', JSON.stringify(income))
}

if (localStorage.getItem('calendarEvents') == null) {
  const calendarEvents = {
    'ivan@example.ru': [
      {
        id: '1',
        title: 'Аренда, 32000',
        start: new Date().toISOString().split('T')[0],
        extendedProps: { calendar: 'Danger' },
      },
      {
        id: '2',
        title: 'Зарплата',
        start: new Date(Date.now() + 86400000).toISOString().split('T')[0],
        extendedProps: { calendar: 'Success' },
      },
      {
        id: '3',
        title: 'Купить продукты',
        start: new Date(Date.now() + 172800000).toISOString().split('T')[0],
        end: new Date(Date.now() + 259200000).toISOString().split('T')[0],
        extendedProps: { calendar: 'Primary' },
      },
    ],
  }
  localStorage.setItem('calendarEvents', JSON.stringify(calendarEvents))
}
</script>
