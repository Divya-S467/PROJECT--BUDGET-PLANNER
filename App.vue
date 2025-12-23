<template>
  <div class="page-center">
    <div class="app-card">
      <h1>💰Budget Planner</h1>

      <select v-model="selectedMonth" @change="calculateTotals">
        <option v-for="(m,i) in 12" :key="i" :value="i">
          {{ new Date(0, i).toLocaleString('en', { month: 'long' }) }}
        </option>
      </select>

      <AddTransaction @add="addTransaction" />

      <BudgetSummary :income="income" :expense="expense" />

      <!-- 👇 Only Pie Chart -->
      <BudgetCharts :categoryData="categoryTotals" />

      <BudgetGoals :saved="income - expense" />
    </div>
  </div>
</template>

<script>
import AddTransaction from "./components/AddTransaction.vue";
import BudgetSummary from "./components/BudgetSummary.vue";
import BudgetCharts from "./components/BudgetCharts.vue";
import BudgetGoals from "./components/BudgetGoals.vue";

export default {
  name: 'App',
  components: { AddTransaction, BudgetSummary, BudgetCharts, BudgetGoals },
  data() {
  return {
    income: 0,
    expense: 0,
    selectedMonth: new Date().getMonth(),
    selectedCategory: 'All',
    transactions: []
  };
},


  methods: {
  addTransaction(txn) {
  this.transactions.push(txn);
  this.calculateTotals();
  this.calculateCategoryTotals();
},


  calculateTotals() {
  this.income = 0;
  this.expense = 0;

  this.transactions.forEach(t => {
    const sameMonth = t.date.getMonth() === this.selectedMonth;
    const sameCategory =
      this.selectedCategory === 'All' ||
      t.category === this.selectedCategory;

    if (sameMonth && sameCategory) {
      if (t.type === "Income") {
        this.income += t.amount;
      } else {
        this.expense += t.amount;
      }
    }
  });
  },

  calculateCategoryTotals() {
  this.categoryTotals = {};

  this.transactions.forEach(t => {
    if (t.type === "Expense") {
      const cat = t.category || "Other";

      if (!this.categoryTotals[cat]) {
        this.categoryTotals[cat] = 0;
      }

      this.categoryTotals[cat] += t.amount;
    }
  });
}
}
  }

</script>
<style>
.page-center {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  background: #f5f5f5;
}

#app {
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  font-family: 'Segoe UI', sans-serif;
}

h1 {
  color: #2c3e50;
}


.app-card {
  background: white;
  padding: 30px;
  margin-top: 40px;
  width: 420px;
  border-radius: 10px;
  box-shadow: 0 0 15px rgba(0,0,0,0.1);
  text-align: center;
}
</style>
