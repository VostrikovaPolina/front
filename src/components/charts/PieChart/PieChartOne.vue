<template>
  <div class="max-w-full overflow-x-auto custom-scrollbar">
    <div id="chartPie" class="-ml-4 min-w-[1000px] xl:min-w-full pl-2">
      <VueApexCharts
        type="donut"
        height="600"
        :options="chartOptions"
        :series="chartOptions.series"
      />
    </div>
  </div>
</template>



<script setup lang="ts">
import { ref } from 'vue'

import VueApexCharts from 'vue3-apexcharts'

// const series = ref([
//   {
//     name: 'Sales',
//     data: [180, 190, 170, 160, 175, 165, 170, 205, 230, 210, 240, 235],
//   },
//   {
//     name: 'Revenue',
//     data: [40, 30, 50, 40, 55, 40, 70, 100, 110, 120, 150, 140],
//   },
// ])

const chartOptions = ref({
  series: [20000, 11341, 1100, 5000, 2918],
  labels: [
    'Аренда',
    'Продукты',
    'Транспорт',
    'Медицина',
    'Прочее'
  ],
  chartOptions: {
    chart: {
      type: 'donut',
    },
    responsive: [
      {
        breakpoint: 480,
        options: {
          chart: {
            width: 200,
          },
          legend: {
            position: 'bottom',
          },
        },
      },
    ],
  },
})
</script>

<style scoped>
.area-chart {
  width: 100%;
}
</style>
