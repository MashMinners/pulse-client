<template>
  <div class="w-full">
    <prime-tabs v-model:value="period" lazy>
      <prime-tab-list>
        <prime-tab value="week">Неделя</prime-tab>
        <prime-tab value="month">Месяц</prime-tab>
        <prime-tab value="all">За все время</prime-tab>
      </prime-tab-list>

      <prime-tab-panels>
        <div v-if="!ratingLoaded" class="flex justify-content-center p-5">
          <prime-progress-spinner />
        </div>
        <div v-else>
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
                        <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>
                        <prime-avatar
                            :image="`/avatars/${emp.employeePhoto}`"
                            shape="circle"
                            style="width: 48px; height: 48px;"
                            class="shadow-1 border-1 surface-border"
                        />
                        <div class="flex flex-column">
                          <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                          <span class="text-xs text-color-secondary">Отличная работа</span>
                        </div>
                      </div>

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
                        <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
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
          <!-- Вкладка: Месяц -->
          <prime-tab-panel value="month">
            <div class="grid w-full m-0 mt-2">
              <!-- Карточка 1: Лидеры -->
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
                        <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>
                        <prime-avatar
                            :image="`/avatars/${emp.employeePhoto}`"
                            shape="circle"
                            style="width: 48px; height: 48px;"
                            class="shadow-1 border-1 surface-border"
                        />
                        <div class="flex flex-column">
                          <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                          <span class="text-xs text-color-secondary">Отличная работа</span>
                        </div>
                      </div>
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

              <!-- Карточка 2: Зона риска -->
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
                        <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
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
          <!-- Вкладка: За все время -->
          <prime-tab-panel value="all">
            <div class="grid w-full m-0 mt-2">
              <!-- Карточка 1: Лидеры -->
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
                        <span class="font-bold text-lg text-green-600 w-2rem text-center">{{ index + 1 }}</span>
                        <prime-avatar
                            :image="`/avatars/${emp.employeePhoto}`"
                            shape="circle"
                            style="width: 48px; height: 48px;"
                            class="shadow-1 border-1 surface-border"
                        />
                        <div class="flex flex-column">
                          <span class="font-bold text-900">{{ emp.employeeFullName }}</span>
                          <span class="text-xs text-color-secondary">Отличная работа</span>
                        </div>
                      </div>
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

              <!-- Карточка 2: Зона риска -->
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
                        <span class="font-bold text-lg text-red-600 w-2rem text-center">{{ index + 1 }}</span>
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
        </div>
      </prime-tab-panels>
    </prime-tabs>
  </div>
</template>

<script>
import { mapGetters, mapActions } from "vuex";
import DashboardMainEmployeesChart from "@/components/Dashboard/Main/DashboardMainEmployeesChart.vue";

export default {
  name: "DashboardMainRatingTable",
  components: { DashboardMainEmployeesChart },
  data() {
    return {
      period: "week",
    };
  },
  computed: {
    ...mapGetters({
      getTopLikedGetter: "dashboard/getTopLiked",
      getTopDislikedGetter: "dashboard/getTopDisliked",
      ratingLoaded: "dashboard/getRatingLoaded",
    }),
    topLiked() {
      return this.getTopLikedGetter(this.period);
    },
    topDisliked() {
      return this.getTopDislikedGetter(this.period);
    },
  },
  created() {
    this.loadAllRatingPeriodsAction();
  },
  methods: {
    ...mapActions({
      loadAllRatingPeriodsAction: "dashboard/loadAllRatingPeriodsAction",
    }),
    goToEmployeeReviews(id) {
      this.$router.push("/dashboard/reviews/" + id);
    },
  },
};
</script>

<style scoped></style>