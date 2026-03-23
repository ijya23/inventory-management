<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Set your budget and get smart restocking recommendations based on demand forecasts</p>
    </div>

    <!-- Budget Slider -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
        <span class="budget-display">{{ formatCurrency(budget) }}</span>
      </div>
      <div class="slider-section">
        <div class="slider-labels">
          <span class="slider-min">$1,000</span>
          <span class="slider-max">$50,000</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="1000"
          :max="50000"
          :step="500"
          v-model.number="budget"
        />
      </div>
    </div>

    <!-- Recommendations Table -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Restocking Recommendations</h3>
        <span v-if="!loading && !error" class="item-count-badge">
          {{ recommendations.length }} items
        </span>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else>
        <div v-if="recommendations.length === 0" class="empty-state">
          No restocking recommendations found for the current budget.
        </div>
        <div v-else>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th class="col-select">Select</th>
                  <th>SKU</th>
                  <th>Item Name</th>
                  <th class="col-number">Current Demand</th>
                  <th class="col-number">Forecasted Demand</th>
                  <th class="col-number">Demand Gap</th>
                  <th class="col-number">Unit Cost</th>
                  <th class="col-number">Total Cost</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in recommendations"
                  :key="item.item_sku"
                  :class="{ 'row-selected': selectedSkus.has(item.item_sku) }"
                  @click="toggleSelection(item)"
                  class="table-row-clickable"
                >
                  <td class="col-select" @click.stop>
                    <input
                      type="checkbox"
                      :checked="selectedSkus.has(item.item_sku)"
                      @change="toggleSelection(item)"
                      class="row-checkbox"
                    />
                  </td>
                  <td><strong>{{ item.item_sku }}</strong></td>
                  <td>{{ item.item_name }}</td>
                  <td class="col-number">{{ item.current_demand }}</td>
                  <td class="col-number"><strong>{{ item.forecasted_demand }}</strong></td>
                  <td class="col-number">
                    <span class="demand-gap">+{{ item.demand_gap }}</span>
                  </td>
                  <td class="col-number">{{ formatCurrency(item.unit_cost) }}</td>
                  <td class="col-number">{{ formatCurrency(item.total_cost) }}</td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Selection Summary -->
          <div class="selection-summary">
            <div class="selection-info">
              <span class="selection-count">Selected: {{ selectedItems.length }} items</span>
              <span class="selection-separator">|</span>
              <span class="selection-total" :class="{ 'total-over-budget': isOverBudget }">
                Total: {{ formatCurrency(selectedTotal) }}
              </span>
              <span class="budget-remaining" :class="{ 'remaining-negative': isOverBudget }">
                ({{ isOverBudget ? formatCurrency(selectedTotal - budget) + ' over budget' : formatCurrency(budget - selectedTotal) + ' remaining' }})
              </span>
            </div>
            <div v-if="isOverBudget" class="budget-warning">
              Selected items exceed your budget of {{ formatCurrency(budget) }}. Deselect items to place the order.
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Place Order -->
    <div class="order-actions">
      <div v-if="orderSuccess" class="order-success">
        <div class="success-title">Order Placed Successfully</div>
        <div class="success-details">
          <span>Order #{{ orderResult.order.order_number }}</span>
          <span class="success-separator">|</span>
          <span>Expected Delivery: {{ orderResult.order.expected_delivery }}</span>
        </div>
        <div class="success-message">{{ orderResult.message }}</div>
      </div>

      <button
        class="btn-place-order"
        :disabled="!canPlaceOrder"
        @click="placeOrder"
      >
        {{ submitting ? 'Placing Order...' : 'Place Order' }}
      </button>
    </div>

    <div v-if="submitError" class="error">{{ submitError }}</div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(25000)
    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const selectedSkus = ref(new Set())
    const submitting = ref(false)
    const submitError = ref(null)
    const orderSuccess = ref(false)
    const orderResult = ref(null)

    const formatCurrency = (value) => {
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data
        autoSelectItems()
      } catch (err) {
        error.value = 'Failed to load restocking recommendations: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const autoSelectItems = () => {
      const newSelected = new Set()
      let running = 0
      for (const item of recommendations.value) {
        if (running + item.total_cost <= budget.value) {
          newSelected.add(item.item_sku)
          running += item.total_cost
        }
      }
      selectedSkus.value = newSelected
    }

    const toggleSelection = (item) => {
      const updated = new Set(selectedSkus.value)
      if (updated.has(item.item_sku)) {
        updated.delete(item.item_sku)
      } else {
        updated.add(item.item_sku)
      }
      selectedSkus.value = updated
    }

    const selectedItems = computed(() => {
      return recommendations.value.filter(item => selectedSkus.value.has(item.item_sku))
    })

    const selectedTotal = computed(() => {
      return selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const isOverBudget = computed(() => selectedTotal.value > budget.value)

    const canPlaceOrder = computed(() => {
      return selectedItems.value.length > 0 && !isOverBudget.value && !submitting.value
    })

    const placeOrder = async () => {
      if (!canPlaceOrder.value) return
      submitting.value = true
      submitError.value = null
      orderSuccess.value = false
      orderResult.value = null

      try {
        const orderData = {
          items: selectedItems.value.map(item => ({
            item_sku: item.item_sku,
            item_name: item.item_name,
            quantity: item.demand_gap,
            unit_cost: item.unit_cost
          })),
          total_cost: selectedTotal.value
        }

        const result = await api.submitRestockingOrder(orderData)
        orderResult.value = result
        orderSuccess.value = true
        selectedSkus.value = new Set()
      } catch (err) {
        submitError.value = 'Failed to submit order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    // Reload when budget changes, debounced via watch with flush timing
    let budgetTimer = null
    watch(budget, () => {
      clearTimeout(budgetTimer)
      budgetTimer = setTimeout(() => {
        loadRecommendations()
      }, 400)
    })

    onMounted(() => {
      loadRecommendations()
    })

    return {
      budget,
      recommendations,
      loading,
      error,
      selectedSkus,
      selectedItems,
      selectedTotal,
      isOverBudget,
      canPlaceOrder,
      submitting,
      submitError,
      orderSuccess,
      orderResult,
      formatCurrency,
      toggleSelection,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* Budget slider */
.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.slider-section {
  padding: 0.5rem 0 0.25rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: background 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  background: #1d4ed8;
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

/* Item count badge */
.item-count-badge {
  font-size: 0.813rem;
  font-weight: 600;
  color: #64748b;
  background: #f1f5f9;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
}

/* Table enhancements */
.col-select {
  width: 56px;
  text-align: center;
}

.col-number {
  text-align: right;
}

.row-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.table-row-clickable {
  cursor: pointer;
}

.row-selected {
  background: #eff6ff !important;
}

.row-selected td {
  color: #1e40af;
}

.demand-gap {
  color: #059669;
  font-weight: 600;
}

/* Selection summary */
.selection-summary {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.selection-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.selection-count {
  font-size: 0.938rem;
  font-weight: 600;
  color: #0f172a;
}

.selection-separator {
  color: #cbd5e1;
}

.selection-total {
  font-size: 0.938rem;
  font-weight: 700;
  color: #0f172a;
}

.selection-total.total-over-budget {
  color: #dc2626;
}

.budget-remaining {
  font-size: 0.875rem;
  color: #64748b;
}

.budget-remaining.remaining-negative {
  color: #dc2626;
}

.budget-warning {
  margin-top: 0.625rem;
  padding: 0.625rem 0.875rem;
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #991b1b;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 2.5rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Order actions */
.order-actions {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
  margin-top: 0.25rem;
}

.btn-place-order {
  padding: 0.75rem 2rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
  white-space: nowrap;
  flex-shrink: 0;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

/* Order success */
.order-success {
  flex: 1;
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  padding: 0.875rem 1rem;
}

.success-title {
  font-size: 0.938rem;
  font-weight: 700;
  color: #065f46;
  margin-bottom: 0.375rem;
}

.success-details {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  font-size: 0.875rem;
  color: #047857;
  font-weight: 500;
}

.success-separator {
  color: #a7f3d0;
}

.success-message {
  margin-top: 0.375rem;
  font-size: 0.813rem;
  color: #064e3b;
}
</style>
