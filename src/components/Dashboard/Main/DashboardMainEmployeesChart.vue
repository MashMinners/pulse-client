<template>
  <div class="card flex justify-center">
    <prime-chart type="pie" :data="chartData" :options="chartOptions"  />
  </div>
</template>

<script>
export default {
  name: "DashboardMainEmployeesChart",
  data() {
    return {
      chartData: null,
      chartOptions: null
    };
  },
  mounted() {
    this.chartData = this.setChartData();
    this.chartOptions = this.setChartOptions();
  },
  methods: {
    setChartData() {
      //const documentStyle = getComputedStyle(document.body);

      return {
        labels: ['Положительные', 'Отрицательные'],
        datasets: [
          {
            data: [54, 46],
            backgroundColor: [
              '#4ade80', // мягкий зелёный (green-400)
              '#fb7185'  // коралловый/розовый (rose-400) — выглядит благороднее чистого красного
            ],
            hoverBackgroundColor: [
              '#22c55e', // green-500 при наведении
              '#f43f5e'  // rose-500 при наведении
            ],
          }
        ]
      };
    },
    setChartOptions() {
      const documentStyle = getComputedStyle(document.documentElement);
      const textColor = documentStyle.getPropertyValue('--p-text-color');
      return {
        plugins: {
          legend: {
            labels: {
              usePointStyle: true,
              color: textColor
            }
          }
        }
      };
    }
  }
};
</script>

<style scoped>

</style>