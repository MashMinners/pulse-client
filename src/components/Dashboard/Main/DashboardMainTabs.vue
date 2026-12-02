<template>
  <div class="p-3 md:p-4 w-full">
    <prime-card class="w-full shadow-2 border-round">
      <template #title>
        <div class="flex align-items-center justify-content-between w-full px-2">
          <div class="flex align-items-center gap-2">
            <i class="pi pi-chart-bar text-primary text-2xl"></i>
            <span class="text-xl font-bold">Рейтинг сотрудников</span>
          </div>
          <span class="text-sm text-color-secondary">Актуально на сегодня</span>
        </div>
      </template>

      <template #content>
        <!-- Добавляем align-items-start, чтобы колонки не растягивались друг под друга -->
        <div class="grid w-full m-0 align-items-start">

          <!-- Левая колонка: Таблица -->
          <div class="col-12 lg:col-6 p-2">
            <!-- Убрали h-full. Контент растягивает колонку сам -->
            <div class="border-round surface-50 border-1 surface-border p-3 flex flex-column">
              <div class="flex align-items-center gap-2 mb-3 px-1">
                <i class="pi pi-users text-primary"></i>
                <span class="font-bold text-lg">Сотрудники</span>
              </div>

              <div class="flex-1">
                <div v-if="getEmployeesWithRating.length !== 0">
                  <dashboard-main-employees-table :records="getEmployeesWithRating"></dashboard-main-employees-table>
                </div>
                <div v-else class="flex align-items-center justify-content-center h-full min-h-20rem">
                  <prime-message severity="info" :closable="false">Рейтинг пока не сформирован</prime-message>
                </div>
              </div>
            </div>
          </div>

          <!-- Правая колонка: График -->
          <div class="col-12 lg:col-6 p-2">
            <!-- Убрали h-full. Блок графика теперь по своему контенту -->
            <div class="border-round surface-50 border-1 surface-border p-3 flex flex-column">
              <div class="flex align-items-center gap-2 mb-3 px-1">
                <i class="pi pi-chart-pie text-primary"></i>
                <span class="font-bold text-lg">Соотношение отзывов</span>
              </div>

              <!-- Убрали flex-1, чтобы график не пытался занять всю высоту -->
              <div class="flex align-items-center justify-content-center">
                <dashboard-main-employees-chart class="w-full"></dashboard-main-employees-chart>
                <dashboard-main-employees-chart class="w-full"></dashboard-main-employees-chart>
              </div>
            </div>

            <!-- Сюда можно добавить новый модуль, он будет прямо под графиком -->
            <!-- Блок «Топ отзывов за месяц» -->
            <div class="mt-3 border-round surface-50 border-1 surface-border p-3 flex flex-column">
              <div class="flex align-items-center gap-2 mb-3 px-1">
                <i class="pi pi-star-fill text-primary"></i>
                <span class="font-bold text-lg">Топ отзывов за месяц</span>
              </div>

              <div class="flex align-items-center justify-content-center">
                <!-- Здесь будет ваш контент -->
                <span>Новый модуль</span>
              </div>
            </div>
          </div>

        </div>
      </template>
    </prime-card>
  </div>
</template>

<script>
import {mapGetters} from "vuex";
import DashboardMainEmployeesTable from "@/components/Dashboard/Main/DashboardMainEmployeesTable";
import DashboardMainEmployeesChart from "@/components/Dashboard/Main/DashboardMainEmployeesChart.vue";
import {mapActions} from "vuex";

export default {
  name: "DashboardMainTabs",
  components: {DashboardMainEmployeesChart, DashboardMainEmployeesTable},
  methods: {
    ...mapActions({
      getEmployeesWithRatingAction: "dashboard/getEmployeesWithRatingAction"
    }),
    getEmployees(){
      this.getEmployeesWithRatingAction()
    }
  },
  created() {
    this.getEmployees();
  },
  computed: {
    ...mapGetters({
      getEmployeesWithRating: "dashboard/getEmployeesWithRating"
    })
  }
}
</script>

<style scoped>

</style>