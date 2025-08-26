<template>
  <div>
    <h2>Products List</h2>
    <button @click="togglePrices">
      {{ showPrices ? "Hide Prices" : "Show Prices" }}
    </button>

    <ul>
      <li v-for="(product, index) in products" :key="index"
          :class="product.price >= 1000 ? 'expensive' : 'affordable'">
        {{ product.name }}
        <span v-if="showPrices"> - {{ formatCurrency(product.price) }}</span>
      </li>
    </ul>

    <p><strong>Total Price: {{ totalCost }}</strong></p>
  </div>
</template>

<script>
import { formatCurrency } from '../helpers.js'

export default {
  name: 'Products',
  data() {
    return {
      products: [
        { name: "Laptop", price: 1500 },
        { name: "Headphones", price: 200 },
        { name: "Phone", price: 900 },
        { name: "Tablet", price: 1200 }
      ],
      showPrices: true
    }
  },
  methods: {
    togglePrices() {
      this.showPrices = !this.showPrices
    },
    formatCurrency
  },
  computed: {
    totalCost() {
      return this.formatCurrency(
        this.products.reduce((sum, p) => sum + p.price, 0)
      )
    }
  }
}
</script>

<style>
expensive {
  color: red;
  font-weight: bold;
}
.affordable {
  color: green;
}
</style>