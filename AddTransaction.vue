<template>
  <div class="box">
    <input v-model="amount" placeholder="Enter amount" />
    <select v-model="type">
      <option>Income</option>
      <option>Expense</option>
      <select v-model="category">
  <option disabled value="">Select Category</option>
  <option>Food</option>
  <option>Transport</option>
  <option>Shopping</option>
  <option>Rent</option>
  <option>Salary</option>
  <option>Other</option>
</select>

    </select>
    <input type="date" v-model="date" />

    <button @click="add">Add</button>
  </div>
</template>

<script>
export default {
  data() {
  return {
    amount: '',
    type: 'Income',
    date: '',
    category: ''
  }
},
methods: {
  add() {
    if (!this.amount || !this.date) return;

    this.$emit('add', {
      amount: Number(this.amount),
      type: this.type,
      date: new Date(this.date)
    });

    this.amount = '';
    this.date = '';
    this.category = '';
  }
    }
  }
</script>

<style>
.box input, select, button {
  margin: 5px;
  padding: 6px;
}
</style>
