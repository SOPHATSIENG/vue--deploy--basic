<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://127.0.0.1:8000/api/products';
const products = ref([]);
const form = ref({ name: '', description: '', price: '', stock: '' });

// Fetch all products
const fetchProducts = async () => {
  try {
    const response = await axios.get(API_URL);
    products.value = response.data;
  } catch (error) {
    console.error("Error fetching products:", error);
  }
};

// Add a new product
const addProduct = async () => {
  try {
    const response = await axios.post(API_URL, form.value);
    products.value.push(response.data);
    // Reset form
    form.value = { name: '', description: '', price: '', stock: '' };
  } catch (error) {
    console.error("Error adding product:", error);
  }
};

// Delete a product
const deleteProduct = async (id) => {
  try {
    await axios.delete(`${API_URL}/${id}`);
    products.value = products.value.filter(product => product.id !== id);
  } catch (error) {
    console.error("Error deleting product:", error);
  }
};

onMounted(fetchProducts);
</script>

<template>
  <div class="app">
    <div class="container">
      <div class="header">
        <div class="header-text">
          <h1>Product Management</h1>
          <p>Manage your Laravel + Vue product catalog</p>
        </div>
      </div>

      <form class="add-form" @submit.prevent="addProduct">
        <h3 class="form-title">Add New Product</h3>
        <div class="form-grid">
          <div class="field">
            <label class="field-label">Product Name</label>
            <input v-model="form.name" type="text" placeholder="e.g. Wireless Headphones" required />
          </div>
          <div class="field">
            <label class="field-label">Description</label>
            <textarea v-model="form.description" placeholder="Short product description" rows="2"></textarea>
          </div>
          <div class="field">
            <label class="field-label">Price</label>
            <input v-model="form.price" type="number" step="0.01" placeholder="0.00" required />
          </div>
          <div class="field">
            <label class="field-label">Stock</label>
            <input v-model="form.stock" type="number" placeholder="0" required />
          </div>
        </div>
        <div class="form-actions">
          <button type="submit" class="btn-primary">Add Product</button>
        </div>
      </form>

      <div class="table-container">
        <div class="table-header">
          <div>
            <h2 class="table-title">Product Inventory</h2>
            <p class="table-subtitle">A list of all items currently tracked in your catalog.</p>
          </div>
          <span class="table-badge">
            {{ products.length }} {{ products.length === 1 ? 'Item' : 'Items' }}
          </span>
        </div>

        <div class="table-wrapper">
          <table class="product-table">
            <thead>
              <tr>
                <th scope="col" class="col-details">Product Details</th>
                <th scope="col" class="col-price">Price</th>
                <th scope="col" class="col-stock">Stock</th>
                <th scope="col" class="col-actions">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="product in products" :key="product.id" class="table-row">
                <td class="cell-details">
                  <div class="product-name">{{ product.name }}</div>
                  <div class="product-description">{{ product.description || '—' }}</div>
                </td>
                <td class="cell-price font-semibold whitespace-nowrap">
                  ${{ product.price }}
                </td>
                <td class="cell-stock whitespace-nowrap">
                  <span class="stock-badge">
                    {{ product.stock }} units
                  </span>
                </td>
                <td class="cell-actions whitespace-nowrap">
                  <button @click="deleteProduct(product.id)" class="btn-delete">
                    <span class="btn-delete-icon">&#x2715;</span>
                    Delete
                  </button>
                </td>
              </tr>
              <tr v-if="products.length === 0">
                <td colspan="4" class="empty-state">
                  No products yet. Add one above.
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: #f3f4f6;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 32px 20px 60px;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
}

.header-text h1 {
  margin: 0;
  font-size: 24px;
  font-weight: 700;
  color: #111827;
}

.header-text p {
  margin: 4px 0 0;
  font-size: 14px;
  color: #6b7280;
}

.add-form {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 28px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.form-title {
  margin: 0 0 18px;
  font-size: 16px;
  font-weight: 600;
  color: #111827;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

@media (max-width: 640px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field-label {
  font-size: 13px;
  font-weight: 500;
  color: #374151;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-primary {
  background: #111827;
  color: #ffffff;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover {
  background: #1f2937;
}

.table-container {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  overflow: hidden;
  font-size: 14px;
  color: #4b5563;
}

.table-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px;
  background: #f9fafb;
  border-bottom: 1px solid #e5e7eb;
}

.table-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #111827;
}

.table-subtitle {
  display: block;
  margin: 4px 0 0;
  font-size: 13px;
  color: #6b7280;
}

.table-badge {
  display: inline-flex;
  align-items: center;
  font-size: 12px;
  font-weight: 600;
  color: #4f46e5;
  background: #eef2ff;
  padding: 4px 12px;
  border-radius: 9999px;
  border: 1px solid #e0e7ff;
}

.table-wrapper {
  overflow-x: auto;
}

.product-table {
  width: 100%;
  border-collapse: collapse;
}

.product-table thead tr {
  background: #f3f4f6;
}

.product-table th {
  padding: 12px 16px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #6b7280;
  text-align: left;
  border-bottom: 1px solid #e5e7eb;
}

.col-price,
.cell-price,
.cell-stock {
  width: 120px;
}

.col-price,
.col-stock,
.col-actions {
  width: 130px;
}

.cell-price,
.cell-stock,
.cell-actions {
  text-align: right;
  padding-left: 8px;
}

.product-table td {
  padding: 16px;
  vertical-align: middle;
  border-bottom: 1px solid #f3f4f6;
}

.table-row:last-child td {
  border-bottom: none;
}

.table-row:hover td {
  background: #f9fafb;
}

.product-name {
  font-weight: 500;
  color: #111827;
}

.product-description {
  font-size: 12px;
  color: #9ca3af;
  margin-top: 2px;
  max-width: 360px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.cell-price {
  font-weight: 600;
  color: #111827;
  white-space: nowrap;
}

.cell-stock {
  white-space: nowrap;
}

.stock-badge {
  display: inline-flex;
  align-items: center;
  padding: 3px 10px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 500;
  color: #047857;
  background: #d1fae5;
  border: 1px solid #a7f3d0;
}

.btn-delete {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  font-weight: 600;
  color: #e11d48;
  background: transparent;
  border: none;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s ease, color 0.2s ease;
}

.btn-delete:hover {
  color: #be123c;
  background: #fff1f2;
}

.btn-delete-icon {
  line-height: 1;
  font-size: 12px;
}

.empty-state {
  padding: 32px 16px;
  text-align: center;
  color: #9ca3af;
  font-size: 13px;
}

input, textarea {
  box-sizing: border-box;
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-family: inherit;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
  background: #ffffff;
}

input:focus, textarea:focus {
  border-color: #4f46e5;
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.15);
}
</style>