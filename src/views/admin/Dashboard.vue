<!-- eslint-disable vue/multi-word-component-names -->
<script setup>
import { onMounted, watch } from 'vue'
import { Chart } from 'chart.js/auto'
import { useDashboardStore } from '@/stores/dashboard'
import { useTicketStore } from '@/stores/ticket'
import { storeToRefs } from 'pinia'
import { DateTime } from 'luxon'
import { capitalize } from 'lodash'
import feather from 'feather-icons'

const dashboardStore = useDashboardStore()
const { statistic } = storeToRefs(dashboardStore)
const { fetchStatistics } = dashboardStore

const ticketStore = useTicketStore()
const { tickets } = storeToRefs(ticketStore)
const { fetchTickets } = ticketStore

// const toggleTicketMenu = (ticket) => {
//   ticket.showMenu = !ticket.showMenu
// }

let chart = null
watch(
  statistic,
  () => {
    if (statistic.value && chart) {
      chart.data.datasets[0].data = [
        statistic.value.status_distribution?.open,
        statistic.value.status_distribution?.on_progress,
        statistic.value.status_distribution?.resolved,
        statistic.value.status_distribution?.rejected,
      ]
      chart.update()
    }
  },
  { deep: true },
)

onMounted(async () => {
  await fetchTickets()
  await fetchStatistics()

  const statusCtx = document.getElementById('statusChart')?.getContext('2d')

  if (statusCtx && statistic.value) {
    chart = new Chart(statusCtx, {
      type: 'doughnut',
      data: {
        labels: ['Open', 'On Progress', 'Resolved', 'Rejected'],
        datasets: [
          {
            data: [
              statistic.value.status_distribution?.open,
              statistic.value.status_distribution?.on_progress,
              statistic.value.status_distribution?.resolved,
              statistic.value.status_distribution?.rejected,
            ],
            backgroundColor: ['#3B82F6', '#F59E0B', '#10B981', '#EF4444'],
          },
        ],
      },
      options: {
        responsive: true,
        plugins: {
          legend: {
            position: 'bottom',
          },
        },
        cutout: '70%',
      },
    })
  }

  feather.replace()
})
</script>

<template>
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
    <!-- box 1 -->
    <div class="stat-card bg-white rounded-xl shadow-sm p-6 border border-gray-100">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600">Total Tiket</p>
          <h3 class="text-2xl font-bold text-gray-800 mt-1">
            {{ statistic?.total_tickets }}
          </h3>
        </div>
        <div class="p-3 bg-blue-50 rounded-lg">
          <i data-feather="tag" class="w-6 h-6 text-blue-600"></i>
        </div>
      </div>
      <div class="mt-4 flex items-center text-sm">
        <span class="text-green-500 flex items-center">
          <i data-feather="trending-up" class="w-4 h-4 mr-1"></i>
          %12
        </span>
        <span class="text-gray-500 ml-2">vs bulan lalu</span>
      </div>
    </div>

    <!-- box 2 -->
    <div class="stat-card bg-white rounded-xl shadow-sm p-6 border border-gray-100">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600">Tiket Aktif</p>
          <h3 class="text-2xl font-bold text-gray-800 mt-1">
            {{ statistic?.active_tickets }}
          </h3>
        </div>
        <div class="p-3 bg-yellow-50 rounded-lg">
          <i data-feather="clock" class="w-6 h-6 text-yellow-600"></i>
        </div>
      </div>
      <div class="mt-4 flex items-center text-sm">
        <span class="text-red-500 flex items-center">
          <i data-feather="trending-down" class="w-4 h-4 mr-1"></i>
          %12
        </span>
        <span class="text-gray-500 ml-2">vs bulan lalu</span>
      </div>
    </div>

    <!-- box 3 -->
    <div class="stat-card bg-white rounded-xl shadow-sm p-6 border border-gray-100">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600">Selesai</p>
          <h3 class="text-2xl font-bold text-gray-800 mt-1">
            {{ statistic?.resolved_tickets }}
          </h3>
        </div>
        <div class="p-3 bg-green-50 rounded-lg">
          <i data-feather="check-circle" class="w-6 h-6 text-green-600"></i>
        </div>
      </div>
      <div class="mt-4 flex items-center text-sm">
        <span class="text-green-500 flex items-center">
          <i data-feather="trending-up" class="w-4 h-4 mr-1"></i>
          %12
        </span>
        <span class="text-gray-500 ml-2">vs bulan lalu</span>
      </div>
    </div>

    <!-- box 4 -->
    <div class="stat-card bg-white rounded-xl shadow-sm p-6 border border-gray-100">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600">Rata-rata Waktu</p>
          <h3 class="text-2xl font-bold text-gray-800 mt-1">
            {{ statistic?.avg_resolution_time }} jam
          </h3>
        </div>
        <div class="p-3 bg-purple-50 rounded-lg">
          <i data-feather="clock" class="w-6 h-6 text-purple-600"></i>
        </div>
      </div>
      <div class="mt-4 flex items-center text-sm">
        <span class="text-green-500 flex items-center">
          <i data-feather="trending-up" class="w-4 h-4 mr-1"></i>
          %12
        </span>
        <span class="text-gray-500 ml-2">vs bulan lalu</span>
      </div>
    </div>
  </div>

  <!-- Charts and Recent Tickets -->
  <div class="grid grid-cols-12 gap-6">
    <!-- Recent Tickets -->
    <div class="col-span-8 bg-white rounded-xl shadow-sm border border-gray-100">
      <div class="p-6 border-b border-gray-100">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-semibold text-gray-800">Tiket Terbaru</h3>
          <RouterLink
            :to="{ name: 'admin.ticket' }"
            class="text-sm text-blue-600 hover:text-blue-800 font-medium"
            >Lihat Semua
          </RouterLink>
        </div>
      </div>
      <div class="divide-y divide-gray-100">
        <!-- Ticket Item 1 -->
        <div v-for="ticket in tickets" :key="ticket.code" class="p-4 hover:bg-gray-50">
          <div class="flex items-center justify-between">
            <div>
              <h4 class="text-sm font-medium text-gray-800">
                <p :loading="loading">
                  <RouterLink
                    :to="{
                      name: 'admin.ticket.detail',
                      params: { code: ticket.code },
                    }"
                    class="text-lg ps-2"
                  >
                    {{ ticket.title }}
                  </RouterLink>
                </p>
              </h4>
              <p class="text-xs text-gray-500 mt-1">
                <Skeleton :loading="loading"> #{{ ticket.code }} </Skeleton>
              </p>
              <div class="flex items-center mt-2 space-x-2">
                <Skeleton width="60px" height="16px" v-if="loading" />

                <span
                  v-else
                  class="px-2 py-1 text-xs font-medium text-blue-700 bg-blue-100 rounded-full"
                  :class="{
                    'text-blue-700 bg-blue-100': ticket.status === 'open',
                    'text-yellow-700 bg-yellow-100': ticket.status === 'on_progress',
                    'text-green-700 bg-green-100': ticket.status === 'resolved',
                    'text-red-700 bg-red-100': ticket.status === 'rejected',
                  }"
                >
                  {{
                    ticket.status
                      .split('_')
                      .map((word) => capitalize(word))
                      .join(' ')
                  }}
                </span>
                <Skeleton width="40px" height="16px" v-if="loading" />
                <span class="text-xs text-gray-500" v-else>
                  {{ DateTime.fromISO(ticket.created_at).toRelative() }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Status Distribution Chart -->
    <div class="col-span-4 bg-white rounded-xl shadow-sm p-6 border border-gray-100">
      <h3 class="text-lg font-semibold text-gray-800 mb-4">Distribusi Status</h3>
      <canvas id="statusChart" ref="statusChart" height="300"></canvas>
    </div>
  </div>
</template>
