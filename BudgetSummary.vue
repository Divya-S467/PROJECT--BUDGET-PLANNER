<template>
  <div>
    <h3>Income: ₹{{ income }}</h3>
    <h3>Expense: ₹{{ expense }}</h3>
    <h2>Balance: ₹{{ income - expense }}</h2>
  </div>
</template>

<script>
export default {
  name: 'BudgetSummary',
  props: ['income','expense']
}
</script>

