<template>
  <div class="cart-item">
    <div class="item-details">
      <h4>{{ item.name }}</h4>
      <p class="item-price-calc">
        {{ item.quantity }} x ₦{{ item.price.toLocaleString() }}
      </p>
    </div>

    <div class="item-actions">
      <div class="quantity-controls">
        <button 
          @click="$emit('update-quantity', { id: item.id, action: 'decrease' })"
          class="qty-btn"
        >
          -
        </button>
        <span class="qty-display">{{ item.quantity }}</span>
        <button 
          @click="$emit('update-quantity', { id: item.id, action: 'increase' })"
          class="qty-btn"
          :disabled="item.quantity >= item.stock"
        >
          +
        </button>
      </div>
      
      <button 
        @click="$emit('remove-item', item.id)" 
        class="delete-btn"
        title="Remove item"
      >
        ✕
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CartItem',
  props: {
    item: {
      type: Object,
      required: true
    }
  }
};
</script>