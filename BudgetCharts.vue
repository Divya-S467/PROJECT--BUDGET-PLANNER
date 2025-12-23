<template>
  <div class="chart-box">
    <h3>Expense Distribution</h3>
    <canvas ref="chart"></canvas>
  </div>
</template>

<script>
import Chart from "chart.js/auto";

export default {
  name: "BudgetCharts",

  props: {
    categoryData: {
      type: Object,
      default: () => ({})
    }
  },

  data() {
    return {
      chart: null
    };
  },

  watch: {
    categoryData: {
      immediate: true,
      deep: true,
      handler() {
        this.drawChart();
      }
    }
  },

  methods: {
    drawChart() {
      if (!this.categoryData || Object.keys(this.categoryData).length === 0) {
        return;
      }

      if (this.chart) {
        this.chart.destroy();
      }

      this.chart = new Chart(this.$refs.chart, {
        type: "pie",
        data: {
          labels: Object.keys(this.categoryData),
          datasets: [
            {
              data: Object.values(this.categoryData),
              backgroundColor: [
                "#ff6384",
                "#36a2eb",
                "#ffce56",
                "#4caf50",
                "#9c27b0"
              ]
            }
          ]
        }
      });
    }
  }
};
</script>

<style scoped>
.chart-box {
  width: 350px;
  margin: 20px auto;
}
</style>
