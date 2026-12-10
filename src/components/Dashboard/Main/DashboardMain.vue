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
        <!-- Вместо всех табов — один компонент -->
        <dashboard-main-rating-table></dashboard-main-rating-table>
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
import DashboardMainRatingTable from "@/components/Dashboard/Main/DashboardMainRatingTable.vue";

export default {
  name: "DashboardMainTabs",
  components: { DashboardMainEmployeesTable, DashboardMainRatingTable },
  methods: {
    ...mapActions({
      getEmployeesWithRatingAction: "dashboard/getEmployeesWithRatingAction",
    }),
    getEmployees() {
      this.getEmployeesWithRatingAction();
    },
  },
  created() {
    this.getEmployees();
  },
  computed: {
    ...mapGetters({
      getEmployeesWithRating: "dashboard/getEmployeesWithRating",
    }),
  },
};
</script>

<style scoped></style>