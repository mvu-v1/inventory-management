<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Recommend items to restock based on demand forecasts and your available budget.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div
        v-if="successMessage"
        class="success-banner"
      >
        {{ successMessage }}
      </div>

      <div v-if="submitError" class="error">{{ submitError }}</div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
        </div>
        <div class="budget-section">
          <div class="budget-display">
            <span class="budget-value">{{ formatCurrency(budget) }}</span>
          </div>
          <input
            type="range"
            class="budget-slider"
            :min="0"
            :max="totalBudgetMax"
            :step="1000"
            v-model.number="budget"
          />
          <div class="budget-coverage">
            Budget covers {{ selectedItems.length }} of {{ recommendations.length }} items
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="card-subtitle">
            Selected: {{ formatCurrency(totalSelectedCost) }} of {{ formatCurrency(budget) }} budget
          </span>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Forecasted Demand</th>
                <th>Unit Cost</th>
                <th>Qty</th>
                <th>Est. Cost</th>
                <th>Include</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :class="{ excluded: !isSelected(item) }"
              >
                <td>{{ item.item_name }}</td>
                <td><code>{{ item.item_sku }}</code></td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td>{{ item.recommended_quantity.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.total_cost) }}</td>
                <td>
                  <span v-if="isSelected(item)" class="include-mark">&#10003;</span>
                  <span v-else class="exclude-mark" title="Over budget">&#8212;</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="card-footer">
          <span>{{ selectedItems.length }} items selected &mdash; Total: {{ formatCurrency(totalSelectedCost) }}</span>
        </div>
      </div>

      <div class="order-actions">
        <button
          class="place-order-btn"
          :disabled="selectedItems.length === 0 || submitting || submitted"
          @click="placeOrder"
        >
          <span v-if="submitting">Placing order...</span>
          <span v-else>Place Order ({{ formatCurrency(totalSelectedCost) }} total)</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const recommendations = ref([])
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(0)
    const submitting = ref(false)
    const submitted = ref(false)
    const successMessage = ref('')
    const submitError = ref(null)

    const totalBudgetMax = computed(() => {
      const total = recommendations.value.reduce((sum, item) => sum + item.total_cost, 0)
      return Math.ceil(total / 10000) * 10000
    })

    const selectedItems = computed(() => {
      let running = 0
      const result = []
      for (const item of recommendations.value) {
        if (running + item.total_cost <= budget.value) {
          running += item.total_cost
          result.push(item)
        }
      }
      return result
    })

    const totalSelectedCost = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    )

    const isSelected = (item) => {
      return selectedItems.value.some(s => s.item_sku === item.item_sku)
    }

    const formatCurrency = (value) => {
      return '$' + Math.round(value).toLocaleString()
    }

    const formatDateNice = (dateString) => {
      const d = new Date(dateString)
      if (isNaN(d.getTime())) return dateString
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations()
        recommendations.value = data
        budget.value = totalBudgetMax.value
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      try {
        const items = selectedItems.value.map(item => ({
          item_sku: item.item_sku,
          item_name: item.item_name,
          quantity: item.recommended_quantity,
          unit_cost: item.unit_cost
        }))
        const order = await api.submitRestockingOrder(items, totalSelectedCost.value)
        successMessage.value = `Order ${order.order_number} placed successfully. Expected delivery: ${formatDateNice(order.expected_delivery)}.`
        submitted.value = true
        await loadRecommendations()
        submitted.value = false
      } catch (err) {
        submitError.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      recommendations,
      loading,
      error,
      budget,
      submitting,
      submitted,
      successMessage,
      submitError,
      totalBudgetMax,
      selectedItems,
      totalSelectedCost,
      isSelected,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.budget-section {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.5rem 0;
}

.budget-display {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  max-width: 480px;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-coverage {
  font-size: 0.875rem;
  color: #64748b;
}

.card-subtitle {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 400;
}

.excluded {
  opacity: 0.4;
}

.include-mark {
  color: #059669;
  font-size: 1rem;
  font-weight: 700;
}

.exclude-mark {
  color: #94a3b8;
  font-size: 1rem;
}

code {
  font-family: 'Menlo', 'Monaco', 'Consolas', monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #334155;
}

.card-footer {
  padding: 0.75rem 0.75rem 0;
  border-top: 1px solid #e2e8f0;
  margin-top: 0.5rem;
  font-size: 0.875rem;
  color: #475569;
  font-weight: 500;
}

.order-actions {
  display: flex;
  justify-content: flex-start;
  margin-bottom: 1.5rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  border: none;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
