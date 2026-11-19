<script setup>
import { ref } from 'vue'
import { useStorage } from '@vueuse/core'

const data_list = useStorage('data_list', [])
const title = ref('')
const amount = ref('')
const errorMessage = ref('')

// แก้ไขรายการ
const editingIndex = ref(null)
const editTitle = ref('')
const editAmount = ref('')
const editType = ref('income')
const editError = ref('')

function validateInput(itemTitle, itemAmount) {
  if (!itemTitle.trim()) {
    return 'กรุณากรอกชื่อรายการ'
  }
  const num = Number(itemAmount)
  if (itemAmount === '' || itemAmount === null || Number.isNaN(num) || num <= 0) {
    return 'กรุณากรอกจำนวนเงินให้มากกว่า 0'
  }
  return ''
}

function add(type) {
  const err = validateInput(title.value, amount.value)
  if (err) {
    errorMessage.value = err
    return
  }

  errorMessage.value = ''
  data_list.value.push({
    title: title.value.trim(),
    amount: Number(amount.value),
    type
  })
  title.value = ''
  amount.value = ''
}

function startEdit(index) {
  const item = data_list.value[index]
  editingIndex.value = index
  editTitle.value = item.title
  editAmount.value = item.amount
  editType.value = item.type
  editError.value = ''
}

function saveEdit(index) {
  const err = validateInput(editTitle.value, editAmount.value)
  if (err) {
    editError.value = err
    return
  }

  data_list.value[index] = {
    title: editTitle.value.trim(),
    amount: Number(editAmount.value),
    type: editType.value
  }
  cancelEdit()
}

function cancelEdit() {
  editingIndex.value = null
  editTitle.value = ''
  editAmount.value = ''
  editType.value = 'income'
  editError.value = ''
}

function remove(index) {
  if (editingIndex.value === index) {
    cancelEdit()
  }
  data_list.value.splice(index, 1)
}

function getBalance() {
  let total = 0
  for (const item of data_list.value) {
    if (item.type == 'income') {
      total += item.amount
    } else {
      total -= item.amount
    }
  }
  return total
}
</script>

<template>
  <v-container style="max-width: 600px;" class="text-center">
    <h1>รายรับ-รายจ่าย</h1>
    <h2>คงเหลือ {{ getBalance() }} บาท</h2>

    <v-text-field
      v-model="title"
      label="รายการ"
      :error-messages="errorMessage ? [errorMessage] : []"
      @input="errorMessage = ''"
    prepend-icon="mdi-clipboard-list"/>
    <v-text-field
      v-model="amount"
      label="จำนวนเงิน"
      type="number"
      min="1"
      :error-messages="errorMessage ? [errorMessage] : []"
      @input="errorMessage = ''"
    prepend-icon="mdi-cash-multiple"/>

    <v-alert
      v-if="errorMessage"
      type="error"
      variant="tonal"
      density="compact"
      class="mb-3 text-start"
    >
      {{ errorMessage }}
    </v-alert>

    <v-btn color="primary" class="mr-2" @click="add('income')">+ รายรับ</v-btn>
    <v-btn color="red" @click="add('expense')">- รายจ่าย</v-btn>

    <br><br>

    <v-list>
      <v-list-item v-for="(item, index) in data_list" :key="index">
        <!-- ตอนกำลังแก้ไขรายการ -->
        <div v-if="editingIndex === index" class="w-100 py-2">
          <div class="d-flex ga-2 align-center">
            <v-text-field
              v-model="editTitle"
              label="รายการ"
              density="compact"
              hide-details
            />
            <v-text-field
              v-model="editAmount"
              label="จำนวนเงิน"
              type="number"
              min="1"
              style="max-width: 140px;"
              density="compact"
              hide-details
            />
            <v-select
              v-model="editType"
              :items="[
                { title: 'รายรับ', value: 'income' },
                { title: 'รายจ่าย', value: 'expense' }
              ]"
              item-title="title"
              item-value="value"
              style="max-width: 120px;"
              density="compact"
              hide-details
            />
          </div>

          <div v-if="editError" class="text-red text-caption text-start mt-1">
            {{ editError }}
          </div>

          <div class="d-flex justify-end ga-2 mt-2">
            <v-btn size="small" color="primary" @click="saveEdit(index)">บันทึก</v-btn>
            <v-btn size="small" variant="tonal" @click="cancelEdit">ยกเลิก</v-btn>
          </div>
        </div>

        <!-- ตอนแสดงผลปกติ -->
        <div v-else class="d-flex align-center w-100">
          <span>{{ item.title }}</span>
          <v-spacer />
          <span :class="item.type == 'income' ? 'text-green' : 'text-red'" class="mr-3">
            {{ item.type == 'income' ? '+' : '-' }}{{ item.amount }}
          </span>
          <v-btn size="small" color="green" class="mr-1" prepend-icon="mdi-draw-pen" @click="startEdit(index) ">แก้ไข</v-btn>
          <v-btn size="small" color="red" prepend-icon="mdi-delete" @click="remove(index)">ลบ</v-btn>
        </div>
      </v-list-item>
    </v-list>
  </v-container>
</template>