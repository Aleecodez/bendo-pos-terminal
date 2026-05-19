<template>
  <div class="pos-container">
    <main class="products-section">
      <header class="pos-header">
        <div class="brand-container">
          <img src="./assets/bendo-logo.jpg" alt="Bendo POS Logo" class="brand-logo" />
          <div class="brand-text">
            <h1>Bendo POS</h1>
            <p>Built for African Businesses • Retail Sales Terminal</p>
          </div>
        </div>
      </header>

      <div class="search-bar-container">
        <div class="search-input-wrapper">
          <img src="./assets/icon-search.svg" alt="Search" class="search-icon-asset" />
          <input 
            type="text" 
            v-model="searchQuery" 
            placeholder="Search products by name or category..." 
            class="search-input"
          />
        </div>
      </div>

      <div class="products-grid" v-if="filteredProducts.length > 0">
        <product-card 
          v-for="product in filteredProducts" 
          :key="product.id" 
          :product="product"
          @add-to-cart="addToCart"
        />
      </div>

      <div v-else class="no-results">
        <p>No products found matching "{{ searchQuery }}"</p>
      </div>
    </main>

    <aside class="cart-sidebar">
      <h2>Current Order</h2>
      
      <div v-if="cart.length === 0" class="empty-cart">
        <p>Cart is empty. Select items to start.</p>
      </div>

      <div v-else class="cart-items-list">
        <cart-item 
          v-for="item in cart" 
          :key="item.id" 
          :item="item"
          @update-quantity="updateQuantity"
          @remove-item="removeFromCart"
        />
      </div>

      <div class="cart-summary">
        <div class="summary-row">
          <span>Subtotal</span>
          <span>₦{{ subtotal.toLocaleString() }}</span>
        </div>
        <div class="summary-row total-row">
          <span>Total</span>
          <span>₦{{ total.toLocaleString() }}</span>
        </div>
        <button 
          class="checkout-btn" 
          :disabled="cart.length === 0"
          @click="processCheckout"
        >
          Pay ₦{{ total.toLocaleString() }}
        </button>
      </div>
    </aside>
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue';
import CartItem from './components/CartItem.vue';

export default {
  name: 'App',
  components: {
    ProductCard,
    CartItem
  },
  data() {
    return {
      searchQuery: '',
      products: [
        { id: 1, name: 'Premium Loaf Bread', price: 1200, category: 'Bakery', stock: 15 },
        { id: 2, name: 'Chilled Soda 50cl', price: 400, category: 'Beverages', stock: 40 },
        { id: 3, name: 'Granulated Sugar 1kg', price: 2500, category: 'Groceries', stock: 8 },
        { id: 4, name: 'Full Cream Milk 1L', price: 1800, category: 'Dairy', stock: 12 },
        { id: 5, name: 'Instant Noodles Pack', price: 700, category: 'Groceries', stock: 25 },
        { id: 6, name: 'Bottled Water 75cl', price: 250, category: 'Beverages', stock: 50 },
      ],
      cart: []
    };
  },
  computed: {
    filteredProducts() {
      return this.products.filter(product => {
        return product.name.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
               product.category.toLowerCase().includes(this.searchQuery.toLowerCase());
      });
    },
    subtotal() {
      return this.cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    },
    total() {
      return this.subtotal;
    }
  },
  methods: {
    addToCart(product) {
      const targetProduct = this.products.find(p => p.id === product.id);
      if (!targetProduct || targetProduct.stock <= 0) {
        alert('Out of stock!');
        return;
      }

      const existingItem = this.cart.find(item => item.id === product.id);
      if (existingItem) {
        existingItem.quantity++;
      } else {
        this.cart.push({
          ...product,
          quantity: 1
        });
      }
      
     
      targetProduct.stock--;
    },
    updateQuantity({ id, action }) {
      const item = this.cart.find(item => item.id === id);
      const targetProduct = this.products.find(p => p.id === id);
      if (!item || !targetProduct) return;

      if (action === 'increase') {
        if (targetProduct.stock > 0) {
          item.quantity++;
          targetProduct.stock--; 
        } else {
          alert('No more stock available!');
        }
      } else if (action === 'decrease') {
        item.quantity--;
        targetProduct.stock++; 
        if (item.quantity === 0) {
          this.cart = this.cart.filter(item => item.id !== id);
        }
      }
    },
    removeFromCart(id) {
      const item = this.cart.find(item => item.id === id);
      const targetProduct = this.products.find(p => p.id === id);
      
      
      if (item && targetProduct) {
        targetProduct.stock += item.quantity;
      }
      this.cart = this.cart.filter(item => item.id !== id);
    },
    processCheckout() {
      alert(`Receipt Generated! Order processed successfully.\nTotal Collected: ₦${this.total.toLocaleString()}`);
      this.cart = []; 
    }
  }
};
</script>

<style>

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

body {
  background-color: #f8fafc;
  color: #334155;
}

.pos-container {
  display: grid;
  grid-template-columns: 1fr;
  height: 100vh;
}


@media (min-width: 1024px) {
  .pos-container {
    grid-template-columns: 7fr 3fr;
  }
}


.products-section {
  padding: 24px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
}

.pos-header {
  margin-bottom: 24px;
}


.brand-container {
  display: flex;
  align-items: center;
  gap: 16px;
}

.brand-logo {
  height: 55px;
  width: auto;
  object-fit: contain;
  border-radius: 6px;
}

.brand-text h1 {
  font-size: 24px;
  color: #0f172a;
  font-weight: 700;
}

.brand-text p {
  font-size: 14px;
  color: #64748b;
  margin-top: 2px;
}


.search-bar-container {
  margin-bottom: 20px;
}

.search-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
}

.search-icon-asset {
  position: absolute;
  left: 16px;
  width: 18px;
  height: 18px;
  pointer-events: none; 
  opacity: 0.5;
}

.search-input {
  width: 100%;
  padding: 12px 16px 12px 46px; 
  font-size: 14px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  outline: none;
  background-color: #ffffff;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-input:focus {
  border-color: #0b6623;
  box-shadow: 0 0 0 3px rgba(11, 102, 35, 0.1);
}

.search-input:focus + .search-icon-asset {
  opacity: 0.9; 
}

.no-results {
  text-align: center;
  padding: 48px;
  color: #94a3b8;
  font-size: 15px;
  background: #ffffff;
  border: 1px dashed #e2e8f0;
  border-radius: 12px;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 16px;
}


.product-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: transform 0.2s, box-shadow 0.2s;
}

.product-card:hover:not(.out-of-stock) {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
}

.product-card.out-of-stock {
  opacity: 0.6;
  background: #f1f5f9;
}


.category-badge {
  font-size: 11px;
  background: #e6f4ea;
  color: #0b6623;
  padding: 4px 8px;
  border-radius: 20px;
  font-weight: 600;
  display: inline-block;
  margin-bottom: 8px;
}

.product-card h3 {
  font-size: 16px;
  color: #1e293b;
  margin-bottom: 4px;
}

.product-price {
  font-size: 18px;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 16px;
}

.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.stock-count {
  font-size: 12px;
  color: #64748b;
}

.stock-count.low-stock {
  color: #dc2626;
  font-weight: 600;
}

.add-btn {
  background: #0b6623;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  font-weight: 600;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.2s;
}

.add-btn:hover:not(:disabled) {
  background: #084d1a;
}

.add-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}


.cart-sidebar {
  background: #ffffff;
  border-top: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  height: 100%;
}

@media (min-width: 1024px) {
  .cart-sidebar {
    border-top: none;
    border-left: 1px solid #e2e8f0;
    position: sticky;
    top: 0;
  }
}

.cart-sidebar h2 {
  padding: 24px 24px 16px 24px;
  font-size: 18px;
  color: #0f172a;
  border-bottom: 1px solid #f1f5f9;
}

.cart-items-list {
  flex: 1;
  overflow-y: auto;
  padding: 16px 24px;
}

.empty-cart {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #94a3b8;
  font-size: 14px;
  padding: 32px;
  text-align: center;
}


.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f1f5f9;
}

.item-details h4 {
  font-size: 14px;
  color: #334155;
  font-weight: 600;
}

.item-price-calc {
  font-size: 12px;
  color: #64748b;
  margin-top: 2px;
}

.item-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.quantity-controls {
  display: flex;
  align-items: center;
  background: #f1f5f9;
  border-radius: 6px;
  padding: 2px;
}

.qty-btn {
  background: transparent;
  border: none;
  width: 28px;
  height: 28px;
  font-size: 16px;
  font-weight: 600;
  color: #475569;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
}

.qty-btn:hover:not(:disabled) {
  background: #ffffff;
}

.qty-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.qty-display {
  font-size: 14px;
  font-weight: 600;
  min-width: 24px;
  text-align: center;
  color: #0f172a;
}

.delete-btn {
  background: transparent;
  border: none;
  color: #94a3b8;
  cursor: pointer;
  font-size: 14px;
  padding: 4px;
  transition: color 0.2s;
}

.delete-btn:hover {
  color: #ef4444;
}


.cart-summary {
  background: #f8fafc;
  padding: 24px;
  border-top: 1px solid #e2e8f0;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 14px;
  color: #64748b;
}

.total-row {
  margin-bottom: 20px;
  font-size: 18px;
  font-weight: 700;
  color: #0f172a;
}

.checkout-btn {
  width: 100%;
  background: #128c3e;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.checkout-btn:hover:not(:disabled) {
  background: #0b6623;
}

.checkout-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}
</style>