<template>
  <div>
    <h3>Savings Goal (₹10,000)</h3>
    <progress :value="saved" max="10000"></progress>
    <p>Saved: ₹{{ saved }}</p>
  </div>
</template>

<script>
export default {
  name: 'BudgetGoals',
  props: ['saved']
}
</script>
