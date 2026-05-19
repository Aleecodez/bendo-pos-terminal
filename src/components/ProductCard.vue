<template>
  <div class="product-card" :class="{ 'out-of-stock': product.stock === 0 }">
    <div class="product-info">
      <span class="category-badge">{{ product.category }}</span>
      <h3>{{ product.name }}</h3>
      <p class="product-price">₦{{ product.price.toLocaleString() }}</p>
    </div>
    
    <div class="product-footer">
      <span class="stock-count" :class="{ 'low-stock': product.stock <= 5 && product.stock > 0 }">
        {{ product.stock === 0 ? 'Out of Stock' : `${product.stock} available` }}
      </span>
      
      <button 
        @click="$emit('add-to-cart', product)" 
        :disabled="product.stock === 0"
        class="add-btn"
      >
        Add to Order
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  props: {
    product: {
      type: Object,
      required: true
    }
  }
};
</script>