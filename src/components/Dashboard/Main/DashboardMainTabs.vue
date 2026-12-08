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

        <!-- ВЕРХНЯЯ ЧАСТЬ: Табы с виджетами и диаграммой -->
        <div class="mb-4">
          <prime-tabs v-model:value="period" lazy>
            <prime-tab-list>
              <prime-tab value="week">Неделя</prime-tab>
              <prime-tab value="month">Месяц</prime-tab>
              <prime-tab value="all">За все время</prime-tab>
            </prime-tab-list>
            <prime-tab-panels>
              <!-- Вкладка: Неделя -->
              <prime-tab-panel value="week">
                <div class="grid w-full m-0 mt-2">
                  <!-- Карточка 1: Лидеры (Зеленая) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-green-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-green-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-up text-green-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-green-700">Лидеры по отзывам</span>
                        </div>
                      </div>

                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topLiked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>

                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />

                            <div class="flex flex-column">
                              <!-- Вернул стандартный размер шрифта -->
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Отличная работа</span>
                            </div>
                          </div>

                          <!-- Кнопка -->
                          <prime-button
                              severity="success"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Положительные отзывы'"
                          >
                            <i class="pi pi-thumbs-up mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>

                        <div v-if="topLiked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>
                  <!-- Карточка 2: Зона риска (Красная) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-red-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-red-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-down text-red-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-red-700">Зона риска</span>
                        </div>
                      </div>
                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topDisliked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />
                            <div class="flex flex-column">
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Есть замечания</span>
                            </div>
                          </div>
                          <!-- Кнопка -->
                          <prime-button
                              severity="danger"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Отрицательные отзывы'"
                          >
                            <i class="pi pi-thumbs-down mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>
                        <div v-if="topDisliked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <!-- Диаграмма под виджетами -->
                <div class="border-round surface-0 border-1 surface-border p-3 flex flex-column mt-3">
                  <div class="flex align-items-center gap-2 mb-3 px-1">
                    <i class="pi pi-chart-pie text-primary"></i>
                    <span class="font-bold text-lg">Графики и диаграммы</span>
                  </div>

                  <div class="flex align-items-center justify-content-center flex-wrap gap-3">
                    <dashboard-main-employees-chart class="w-full"></dashboard-main-employees-chart>
                  </div>
                </div>
              </prime-tab-panel>

              <!-- Вкладка: Месяц (копия для примера) -->
              <prime-tab-panel value="month">
                <div class="grid w-full m-0 mt-2">

                  <!-- Карточка 1: Лидеры (Зеленая) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-green-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-green-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-up text-green-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-green-700">Лидеры по отзывам</span>
                        </div>
                      </div>

                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topLiked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>

                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />

                            <div class="flex flex-column">
                              <!-- Вернул стандартный размер шрифта -->
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Отличная работа</span>
                            </div>
                          </div>

                          <!-- Кнопка -->
                          <prime-button
                              severity="success"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Положительные отзывы'"
                          >
                            <i class="pi pi-thumbs-up mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>

                        <div v-if="topLiked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- Карточка 2: Зона риска (Красная) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-red-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-red-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-down text-red-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-red-700">Зона риска</span>
                        </div>
                      </div>
                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topDisliked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />
                            <div class="flex flex-column">
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Есть замечания</span>
                            </div>
                          </div>
                          <!-- Кнопка -->
                          <prime-button
                              severity="danger"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Отрицательные отзывы'"
                          >
                            <i class="pi pi-thumbs-down mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>
                        <div v-if="topDisliked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="text-center p-4 text-color-secondary border-round border-1 surface-border">
                  Данные за месяц (виджеты и диаграмма)
                </div>
              </prime-tab-panel>

              <!-- Вкладка: За все время (копия для примера) -->
              <prime-tab-panel value="all">
                <div class="grid w-full m-0 mt-2">

                  <!-- Карточка 1: Лидеры (Зеленая) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-green-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-green-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-up text-green-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-green-700">Лидеры по отзывам</span>
                        </div>
                      </div>

                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topLiked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>

                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />

                            <div class="flex flex-column">
                              <!-- Вернул стандартный размер шрифта -->
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Отличная работа</span>
                            </div>
                          </div>

                          <!-- Кнопка -->
                          <prime-button
                              severity="success"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Положительные отзывы'"
                          >
                            <i class="pi pi-thumbs-up mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>

                        <div v-if="topLiked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- Карточка 2: Зона риска (Красная) -->
                  <div class="col-12 lg:col-6 p-2">
                    <div class="surface-card border-round shadow-1 p-4 h-full border-left-3 border-red-500">
                      <div class="flex align-items-center gap-2 mb-4">
                        <div class="flex align-items-center justify-content-center bg-red-100 border-circle" style="width: 3rem; height: 3rem;">
                          <i class="pi pi-thumbs-down text-red-600 text-xl"></i>
                        </div>
                        <div class="flex flex-column">
                          <span class="font-bold text-xl text-red-700">Зона риска</span>
                        </div>
                      </div>
                      <div class="flex flex-column gap-3">
                        <div
                            v-for="(emp, index) in topDisliked"
                            :key="emp.employeeId"
                            class="flex align-items-center justify-content-between p-2 border-round surface-50 hover:surface-100 transition-colors transition-duration-150 border-1 surface-border"
                        >
                          <div class="flex align-items-center gap-3">
                            <!-- Номер места -->
                            <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
                            <!-- СРЕДНЯЯ АВАТАРКА (36px) -->
                            <prime-avatar
                                :image="`/avatars/${emp.employeePhoto}`"
                                shape="circle"
                                style="width: 48px; height: 48px;"
                                class="shadow-1 border-1 surface-border"
                            />
                            <div class="flex flex-column">
                              <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                              <span class="text-xs text-color-secondary">Есть замечания</span>
                            </div>
                          </div>
                          <!-- Кнопка -->
                          <prime-button
                              severity="danger"
                              outlined
                              rounded
                              class="p-button-sm px-3"
                              @click="goToEmployeeReviews(emp.employeeId)"
                              v-tooltip.top="'Отрицательные отзывы'"
                          >
                            <i class="pi pi-thumbs-down mr-1"></i>
                            <span class="font-bold">{{ emp.employeeRatingCount }}</span>
                          </prime-button>
                        </div>
                        <div v-if="topDisliked.length === 0" class="text-center text-color-secondary p-3">
                          Нет данных
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="text-center p-4 text-color-secondary border-round border-1 surface-border">
                  Данные за все время (виджеты и диаграмма)
                </div>
              </prime-tab-panel>
            </prime-tab-panels>
          </prime-tabs>
        </div>
      </template>
    </prime-card>

    <prime-card class="w-full shadow-2 border-round mt-3">
      <template #title>
        <div class="flex align-items-center justify-content-between w-full px-2">
          <div class="flex align-items-center gap-2">
            <i class="pi pi-users text-primary text-2xl"></i>
            <span class="text-xl font-bold">Все сотрудники учреждения</span>
          </div>
          <span class="text-sm text-color-secondary">Актуально на сегодня</span>
        </div>
      </template>

      <template #content>
        <div class="grid w-full m-0 align-items-start">
          <div class="col-12 p-2">
            <div class="border-round surface-50 border-1 surface-border p-3 flex flex-column">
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
        </div>
      </template>
    </prime-card>

  </div>
</template>

<script>
import { mapGetters, mapActions } from "vuex";
import DashboardMainEmployeesTable from "@/components/Dashboard/Main/DashboardMainEmployeesTable";
import DashboardMainEmployeesChart from "@/components/Dashboard/Main/DashboardMainEmployeesChart.vue";

export default {
  name: "DashboardMainTabs",
  components: { DashboardMainEmployeesChart, DashboardMainEmployeesTable },
  methods: {
    ...mapActions({
      getEmployeesWithRatingAction: "dashboard/getEmployeesWithRatingAction",
      getTopDislikedEmployeesAction: "dashboard/getTopDislikedEmployeesAction",
      getTopLikedEmployeesAction: "dashboard/getTopLikedEmployeesAction"
    }),
    getEmployees() {
      this.getEmployeesWithRatingAction();
    },
    getTopLiked(){
      this.getTopLikedEmployeesAction(this.period);
    },
    getTopDisliked(){
      this.getTopDislikedEmployeesAction(this.period);
    },
    goToEmployeeReviews(id){
      this.$router.push('/dashboard/reviews/' + id);
    }
  },
  data() {
    return {
      period: 'week'
    };
  },
  watch: {
    // Следим за изменением period
    period(newPeriod) {
      console.log('Период изменен на:', newPeriod);
      this.getTopLiked();
      this.getTopDisliked();
    }
  },
  created() {
    this.getEmployees();
    this.getTopLiked();
    this.getTopDisliked();
  },
  computed: {
    ...mapGetters({
      getEmployeesWithRating: "dashboard/getEmployeesWithRating",
      getTopLikedGetter: "dashboard/getTopLiked",
      getTopDislikedGetter: "dashboard/getTopDisliked"
    }),
    topLiked() {
      return this.getTopLikedGetter
    },
    topDisliked() {
      return this.getTopDislikedGetter
    }
  }
}
</script>

<style scoped>

</style>