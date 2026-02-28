<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { usePaymentStore, formatRupiahBigNumber } from '@/stores/payment'
import type { Payment, PaymentMethod } from '@/stores/payment'
import { useOrderStore } from '@/stores/order'
import type { OrderBase } from '@/stores/order'
import { IonButton, IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue'

const paymentStore = usePaymentStore()
const orderStore = useOrderStore()

const methodOptions: PaymentMethod[] = ['cash', 'qris', 'debit', 'kredit']
const methodLabel: Record<string, string> = {
  cash: 'Cash',
  qris: 'QRIS',
  debit: 'Debit',
  kredit: 'Kredit',
}

const showModal = ref(false)
const isEditing = ref(false)
const editingPayment = ref<Payment | null>(null)
const showDeleteConfirm = ref(false)
const deletingPayment = ref<Payment | null>(null)
const errorMsg = ref('')
const isSubmitting = ref(false)
const isDeleting = ref(false)

const form = reactive({
  order_id: 0,
  amount: '',
  method: 'cash' as PaymentMethod,
  paid_at: '',
})

onMounted(async () => {
  await Promise.all([paymentStore.fetchPayments(), orderStore.fetchOrders()])
})

const orderById = computed(() => {
  const map = new Map<number, OrderBase>()
  for (const order of orderStore.orderList) map.set(order.id, order)
  return map
})

const unpaidOrders = computed(() => {
  const paidOrderIds = new Set(paymentStore.paymentsList.map((payment) => payment.order_id))
  return orderStore.orderList.filter((order) => !paidOrderIds.has(order.id) && order.status !== 'dibatalkan')
})

const selectableOrders = computed(() => {
  if (!isEditing.value || !editingPayment.value) return unpaidOrders.value
  const currentOrder = orderById.value.get(editingPayment.value.order_id)
  if (!currentOrder) return unpaidOrders.value
  const exists = unpaidOrders.value.some((order) => order.id === currentOrder.id)
  return exists ? unpaidOrders.value : [currentOrder, ...unpaidOrders.value]
})

function orderLabel(order: OrderBase) {
  const meja = order.meja?.nomor_meja ?? '-'
  return `${order.order_number} - Meja ${meja}`
}

function openTambah() {
  isEditing.value = false
  editingPayment.value = null
  form.order_id = selectableOrders.value[0]?.id ?? 0
  form.amount = ''
  form.method = 'cash'
  form.paid_at = ''
  errorMsg.value = ''
  showModal.value = true
}

function toInputDateTime(dateValue: string) {
  if (!dateValue) return ''
  const date = new Date(dateValue)
  if (Number.isNaN(date.getTime())) return ''
  const offset = date.getTimezoneOffset()
  const local = new Date(date.getTime() - offset * 60 * 1000)
  return local.toISOString().slice(0, 16)
}

function openEdit(payment: Payment) {
  isEditing.value = true
  editingPayment.value = payment
  form.order_id = payment.order_id
  form.amount = payment.amount
  form.method = (payment.method as PaymentMethod) ?? 'cash'
  form.paid_at = toInputDateTime(payment.paid_at)
  errorMsg.value = ''
  showModal.value = true
}

function confirmDelete(payment: Payment) {
  deletingPayment.value = payment
  showDeleteConfirm.value = true
}

function toIsoDateTime(value: string) {
  if (!value) return new Date().toISOString()
  const parsed = new Date(value)
  if (Number.isNaN(parsed.getTime())) return new Date().toISOString()
  return parsed.toISOString()
}

async function handleSubmit() {
  if (!form.order_id || !form.amount || !form.method) {
    errorMsg.value = 'Order, amount, dan metode wajib diisi.'
    return
  }

  isSubmitting.value = true
  errorMsg.value = ''

  const payload = {
    order_id: form.order_id,
    amount: form.amount,
    method: form.method,
    paid_at: toIsoDateTime(form.paid_at),
  }

  try {
    if (isEditing.value && editingPayment.value) {
      await paymentStore.editPayments(editingPayment.value.id, payload)
    } else {
      await paymentStore.tambahPayments(payload)
    }
    showModal.value = false
  } catch (error: any) {
    errorMsg.value = error?.message ?? 'Gagal menyimpan pembayaran.'
  } finally {
    isSubmitting.value = false
  }
}

async function handleDelete() {
  if (!deletingPayment.value) return
  isDeleting.value = true
  try {
    await paymentStore.deletePayments(deletingPayment.value.id)
    showDeleteConfirm.value = false
    deletingPayment.value = null
  } finally {
    isDeleting.value = false
  }
}
</script>

<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Payments</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="ion-padding">
      <div class="header-row">
        <ion-button @click="openTambah">Tambah Payment</ion-button>
      </div>

      <div v-if="paymentStore.isLoading" class="state-box">Memuat data pembayaran...</div>
      <div v-else-if="paymentStore.paymentsList.length === 0" class="state-box">Belum ada pembayaran.</div>
      <div v-else class="card-grid">
        <article v-for="payment in paymentStore.paymentsList" :key="payment.id" class="card">
          <h3>{{ orderById.get(payment.order_id)?.order_number ?? `Order #${payment.order_id}` }}</h3>
          <p>Metode: {{ methodLabel[payment.method] ?? payment.method }}</p>
          <p>Jumlah: {{ formatRupiahBigNumber(payment.amount) }}</p>
          <p>Paid At: {{ new Date(payment.paid_at).toLocaleString('id-ID') }}</p>
          <div class="actions">
            <button class="btn-edit" @click="openEdit(payment)">Edit</button>
            <button class="btn-delete" @click="confirmDelete(payment)">Hapus</button>
          </div>
        </article>
      </div>

      <div v-if="showModal" class="modal-overlay">
        <div class="modal">
          <h3>{{ isEditing ? 'Edit Payment' : 'Tambah Payment' }}</h3>
          <p v-if="errorMsg" class="error">{{ errorMsg }}</p>
          <select v-model.number="form.order_id">
            <option disabled :value="0">Pilih order</option>
            <option v-for="order in selectableOrders" :key="order.id" :value="order.id">
              {{ orderLabel(order) }}
            </option>
          </select>
          <input v-model="form.amount" type="number" min="0" placeholder="Amount" />
          <select v-model="form.method">
            <option v-for="method in methodOptions" :key="method" :value="method">
              {{ methodLabel[method] }}
            </option>
          </select>
          <input v-model="form.paid_at" type="datetime-local" />
          <div class="modal-actions">
            <button @click="showModal = false">Batal</button>
            <button @click="handleSubmit">{{ isSubmitting ? 'Menyimpan...' : 'Simpan' }}</button>
          </div>
        </div>
      </div>

      <div v-if="showDeleteConfirm" class="modal-overlay">
        <div class="modal">
          <h3>Hapus Payment</h3>
          <p>Yakin hapus payment untuk order <strong>#{{ deletingPayment?.order_id }}</strong>?</p>
          <div class="modal-actions">
            <button @click="showDeleteConfirm = false">Batal</button>
            <button class="btn-delete" @click="handleDelete">
              {{ isDeleting ? 'Menghapus...' : 'Ya, Hapus' }}
            </button>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<style scoped>
.header-row {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 1rem;
}
.state-box {
  padding: 0.9rem;
  border-radius: 10px;
  border: 1px dashed #3b3f63;
}
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 0.75rem;
}
.card {
  border: 1px solid #2a2a4a;
  border-radius: 12px;
  padding: 0.85rem;
}
.card h3 {
  margin: 0 0 0.45rem;
}
.actions {
  display: flex;
  gap: 0.4rem;
}
.btn-edit,
.btn-delete {
  border: none;
  border-radius: 8px;
  padding: 0.35rem 0.6rem;
  color: #fff;
}
.btn-edit {
  background: #2f7bc4;
}
.btn-delete {
  background: #c04a4a;
}
.modal-overlay {
  position: fixed;
  inset: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(0, 0, 0, 0.45);
}
.modal {
  width: min(430px, 92vw);
  background: #1f1f36;
  border-radius: 12px;
  padding: 1rem;
  display: grid;
  gap: 0.55rem;
}
.modal input,
.modal select {
  width: 100%;
  padding: 0.55rem 0.65rem;
  border-radius: 8px;
  border: 1px solid #3b3f63;
  background: #151528;
  color: #fff;
}
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.5rem;
}
.error {
  color: #ff8080;
}
</style>
