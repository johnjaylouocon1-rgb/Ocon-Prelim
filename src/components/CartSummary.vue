<template>
  <div>
    <h2>Cart Summary</h2>
    <p v-if="itemCount > 0">Items in Cart: {{ itemCount }}</p>
    <p v-else>Cart is empty</p>
  </div>
</template>

<script>
export default {
  name: 'CartSummary',
  props: {
    itemCount: {
      type: Number,
      default: 0
    }
  }
}
</script>