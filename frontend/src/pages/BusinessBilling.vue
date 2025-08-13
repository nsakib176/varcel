<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

// Hardcoded state management (will be connected to backend later)
const userState = ref({
  isSubscribed: true, // false = free user, true = paid user
  isExpired: false, // true = subscription expired
  isCanceled: false, // true = subscription canceled
})

// Mock billing data
const mockBillingData = ref({
  currentPlan: {
    name: 'Professional Plan',
    price: '$29.99',
    period: 'monthly',
    features: ['Unlimited bookings', 'Priority support', 'Advanced analytics'],
    nextBillingDate: '2024-02-15',
    status: 'active'
  },
  purchaseHistory: [
    {
      id: 1,
      date: '2024-01-15',
      description: 'Professional Plan - Monthly',
      amount: '$29.99',
      status: 'Paid',
      invoice: 'INV-2024-001'
    },
    {
      id: 2,
      date: '2023-12-15',
      description: 'Professional Plan - Monthly',
      amount: '$29.99',
      status: 'Paid',
      invoice: 'INV-2023-012'
    },
    {
      id: 3,
      date: '2023-11-15',
      description: 'Professional Plan - Monthly',
      amount: '$29.99',
      status: 'Paid',
      invoice: 'INV-2023-011'
    },
    {
      id: 4,
      date: '2023-10-15',
      description: 'Professional Plan - Monthly',
      amount: '$29.99',
      status: 'Failed',
      invoice: 'INV-2023-010'
    }
  ]
})

// Modal states
const showCancelDialog = ref(false)
const showSuccessDialog = ref(false)

// Computed properties for different states
const isFreeUser = computed(() => !userState.value.isSubscribed)
const isPaidUser = computed(() => userState.value.isSubscribed && !userState.value.isExpired && !userState.value.isCanceled)
const isExpiredUser = computed(() => userState.value.isSubscribed && userState.value.isExpired)
const isCanceledUser = computed(() => userState.value.isCanceled)

// Methods
const handleUpgradePlan = () => {
  // Will be implemented with actual routing/API calls
  console.log('Upgrade plan clicked')
}

const handleCancelSubscription = () => {
  showCancelDialog.value = true
}

const confirmCancellation = () => {
  showCancelDialog.value = false
  userState.value.isCanceled = true
  showSuccessDialog.value = true
}

const handleDownloadInvoice = (invoice) => {
  // Will be implemented with actual download functionality
  console.log('Download invoice:', invoice)
}

// Status chip colors
const getStatusColor = (status) => {
  switch (status) {
    case 'Paid': return 'success'
    case 'Failed': return 'error'
    case 'Pending': return 'warning'
    default: return 'default'
  }
}

// Format date
const formatDate = (dateString) => {
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}
</script>

<template>
  <VContainer class="py-6">
    <!-- Page Header -->
    <div class="mb-6">
      <h1 class="text-h4 font-weight-medium mb-2">Billing</h1>
      <p class="text-body-1 text-medium-emphasis">Manage your billing and payment details</p>
    </div>

    <!-- Free User State -->
    <template v-if="isFreeUser">
      <VCard
        class="text-center py-16"
        style="border: 1px solid #E1E4EA"
      >
        <div class="d-flex flex-column align-center">
          <!-- Empty state illustration -->
          <img
            src="/images/svg/billing-empty.svg"
            alt="No billing information"
            style="width: 148px; height: 128px; margin-bottom: 30px"
          >
          
          <!-- Text content -->
          <div class="mb-8" style="width: 309px">
            <h3 class="text-h6 font-weight-medium mb-1">No billing information</h3>
            <p class="text-body-2 text-medium-emphasis">
              You're currently on the free plan. Upgrade to unlock premium features and boost your business.
            </p>
          </div>

          <!-- Upgrade button -->
          <VBtn
            color="#335CFF"
            size="large"
            class="px-8"
            @click="handleUpgradePlan"
          >
            Upgrade Plan
          </VBtn>
        </div>
      </VCard>
    </template>

    <!-- Paid User States (Active, Expired, Canceled) -->
    <template v-else>
      <!-- Active Plan Card -->
      <VCard class="mb-5" title="Active Plan">
        <VCardText>
          <VRow align="center">
            <VCol cols="12" md="8">
              <div class="d-flex align-center mb-2">
                <h4 class="text-h6 font-weight-medium me-3">{{ mockBillingData.currentPlan.name }}</h4>
                <VChip
                  v-if="isPaidUser"
                  color="success"
                  size="small"
                  variant="tonal"
                >
                  Active
                </VChip>
                <VChip
                  v-else-if="isExpiredUser"
                  color="error"
                  size="small"
                  variant="tonal"
                >
                  Expired
                </VChip>
                <VChip
                  v-else-if="isCanceledUser"
                  color="default"
                  size="small"
                  variant="tonal"
                  style="background-color: #99A0AE; color: white"
                >
                  Canceled
                </VChip>
              </div>
              <p class="text-h5 font-weight-bold text-primary mb-2">
                {{ mockBillingData.currentPlan.price }}<span class="text-body-2 font-weight-regular text-medium-emphasis">/{{ mockBillingData.currentPlan.period }}</span>
              </p>
              <ul class="text-body-2 text-medium-emphasis">
                <li v-for="feature in mockBillingData.currentPlan.features" :key="feature">
                  {{ feature }}
                </li>
              </ul>
            </VCol>
            <VCol cols="12" md="4" class="text-end">
              <VBtn
                v-if="isPaidUser"
                variant="outlined"
                color="primary"
                class="mb-2"
              >
                Change Plan
              </VBtn>
              <VBtn
                v-else-if="isExpiredUser || isCanceledUser"
                color="primary"
                class="mb-2"
                @click="handleUpgradePlan"
              >
                Reactivate Plan
              </VBtn>
            </VCol>
          </VRow>
        </VCardText>
      </VCard>

      <!-- Purchase History Card -->
      <VCard class="mb-5" title="Purchase History">
        <VCardText>
          <VTable density="comfortable">
            <thead>
              <tr>
                <th class="text-left font-weight-medium" style="font-size: 16px; line-height: 24px; letter-spacing: -1.1%">Date</th>
                <th class="text-left font-weight-medium" style="font-size: 16px; line-height: 24px; letter-spacing: -1.1%">Description</th>
                <th class="text-left font-weight-medium" style="font-size: 16px; line-height: 24px; letter-spacing: -1.1%">Amount</th>
                <th class="text-left font-weight-medium" style="font-size: 16px; line-height: 24px; letter-spacing: -1.1%">Status</th>
                <th class="text-left font-weight-medium" style="font-size: 16px; line-height: 24px; letter-spacing: -1.1%">Invoice</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="transaction in mockBillingData.purchaseHistory" :key="transaction.id">
                <td class="text-body-2">{{ formatDate(transaction.date) }}</td>
                <td class="text-body-2">{{ transaction.description }}</td>
                <td class="text-body-2 font-weight-medium">{{ transaction.amount }}</td>
                <td>
                  <VChip
                    :color="getStatusColor(transaction.status)"
                    size="small"
                    variant="tonal"
                  >
                    {{ transaction.status }}
                  </VChip>
                </td>
                <td>
                  <VBtn
                    variant="text"
                    size="small"
                    color="primary"
                    @click="handleDownloadInvoice(transaction.invoice)"
                  >
                    Download
                  </VBtn>
                </td>
              </tr>
            </tbody>
          </VTable>
        </VCardText>
      </VCard>

      <!-- Next Billing Section -->
      <div v-if="isPaidUser" class="d-flex justify-space-between align-center">
        <div class="d-flex align-center">
          <img
            src="/images/svg/invoice.svg"
            alt="Invoice"
            style="width: 28px; height: 28px; margin-right: 12px"
          >
          <div>
            <p class="text-body-1 mb-0">
              Next billing on <strong>{{ formatDate(mockBillingData.currentPlan.nextBillingDate) }}</strong>
            </p>
          </div>
        </div>
        <VBtn
          variant="text"
          color="error"
          @click="handleCancelSubscription"
        >
          Cancel subscription
        </VBtn>
      </div>

      <!-- Expired State Message -->
      <div v-if="isExpiredUser" class="d-flex justify-space-between align-center">
        <div class="d-flex align-center">
          <img
            src="/images/svg/invoice.svg"
            alt="Invoice"
            style="width: 28px; height: 28px; margin-right: 12px"
          >
          <div>
            <p class="text-body-1 mb-0 text-error">
              Your subscription expired on <strong>{{ formatDate(mockBillingData.currentPlan.nextBillingDate) }}</strong>
            </p>
          </div>
        </div>
        <VBtn
          color="primary"
          @click="handleUpgradePlan"
        >
          Renew subscription
        </VBtn>
      </div>

      <!-- Canceled State Message -->
      <div v-if="isCanceledUser" class="d-flex justify-space-between align-center">
        <div class="d-flex align-center">
          <img
            src="/images/svg/invoice.svg"
            alt="Invoice"
            style="width: 28px; height: 28px; margin-right: 12px"
          >
          <div>
            <p class="text-body-1 mb-0 text-medium-emphasis">
              Subscription canceled. Access ends on <strong>{{ formatDate(mockBillingData.currentPlan.nextBillingDate) }}</strong>
            </p>
          </div>
        </div>
        <VBtn
          color="primary"
          @click="handleUpgradePlan"
        >
          Reactivate subscription
        </VBtn>
      </div>
    </template>

    <!-- Cancellation Confirmation Dialog -->
    <VDialog
      v-model="showCancelDialog"
      max-width="440"
      persistent
    >
      <VCard
        style="border-radius: 20px; border: 1px solid #E1E4EA"
        class="pa-6"
      >
        <div class="text-center">
          <!-- Warning Icon -->
          <div class="mb-4">
            <img
              src="/images/svg/icon-warning.svg"
              alt="Warning"
              style="width: 40px; height: 40px"
            >
          </div>

          <!-- Content -->
          <h3 class="text-h6 font-weight-medium mb-2">Cancel Subscription</h3>
          <p class="text-body-2 text-medium-emphasis mb-6">
            Are you sure you want to cancel your subscription? You will lose access to all premium features at the end of your current billing period.
          </p>

          <!-- Actions -->
          <div class="d-flex gap-3 justify-center">
            <VBtn
              variant="outlined"
              color="default"
              @click="showCancelDialog = false"
            >
              Keep Subscription
            </VBtn>
            <VBtn
              color="error"
              @click="confirmCancellation"
            >
              Yes, Cancel
            </VBtn>
          </div>
        </div>
      </VCard>
    </VDialog>

    <!-- Success Dialog -->
    <VDialog
      v-model="showSuccessDialog"
      max-width="440"
      persistent
    >
      <VCard
        style="border-radius: 20px; border: 1px solid #E1E4EA"
        class="pa-6"
      >
        <div class="text-center">
          <!-- Success Icon -->
          <div class="mb-4">
            <img
              src="/images/svg/icon-success.svg"
              alt="Success"
              style="width: 40px; height: 40px"
            >
          </div>

          <!-- Content -->
          <h3 class="text-h6 font-weight-medium mb-2">Subscription Canceled</h3>
          <p class="text-body-2 text-medium-emphasis mb-6">
            Your subscription has been successfully canceled. You will continue to have access to premium features until the end of your current billing period.
          </p>

          <!-- Actions -->
          <VBtn
            color="primary"
            @click="showSuccessDialog = false"
          >
            Got it
          </VBtn>
        </div>
      </VCard>
    </VDialog>
  </VContainer>
</template>

<style lang="scss" scoped>
// Custom styles for the billing page
.text-h4 {
  font-family: 'Inter', sans-serif;
  font-weight: 600;
}

.text-h6 {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 16px;
  line-height: 24px;
  letter-spacing: -1.1%;
}

// Ensure responsive layout
@media (max-width: 768px) {
  .d-flex.justify-space-between {
    flex-direction: column;
    gap: 16px;
    align-items: flex-start !important;
  }
}
</style>
