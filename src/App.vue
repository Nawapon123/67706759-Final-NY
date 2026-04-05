<template>
  <div class="app-wrapper">
    <!-- Header -->
    <header class="app-header">
      <div class="header-bg"></div>
      <div class="header-content">
        <div class="header-icon">
          <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect width="48" height="48" rx="14" fill="white" fill-opacity="0.2"/>
            <path d="M12 16h24M12 24h24M12 32h16" stroke="white" stroke-width="3" stroke-linecap="round"/>
            <circle cx="38" cy="32" r="7" fill="#34a853"/>
            <path d="M35 32l2 2 4-4" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <div class="header-text">
          <h1 class="header-title">ระบบเบิกอุปกรณ์</h1>
          <p class="header-subtitle">Equipment Requisition Management System</p>
        </div>
        <div class="header-badge">
          <span class="badge-label">n8n API</span>
        </div>
      </div>
      <div class="header-info-bar">
        <div class="info-chip">
          <span class="chip-icon">👤</span>
          <span>นวพล ก๋งเอี่ยม</span>
        </div>
        <div class="info-chip">
          <span class="chip-icon">🎓</span>
          <span>รหัส 67706759</span>
        </div>
        <div class="info-chip" :class="statusClass">
          <span class="chip-icon">{{ statusIcon }}</span>
          <span>{{ statusText }}</span>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <!-- Stats Cards -->
      <div class="stats-grid" v-if="!loading && !error">
        <div class="stat-card stat-blue">
          <div class="stat-icon">📋</div>
          <div class="stat-info">
            <div class="stat-value">{{ items.length }}</div>
            <div class="stat-label">รายการทั้งหมด</div>
          </div>
        </div>
        <div class="stat-card stat-green">
          <div class="stat-icon">✅</div>
          <div class="stat-info">
            <div class="stat-value">{{ totalQty }}</div>
            <div class="stat-label">จำนวนรวม (ชิ้น)</div>
          </div>
        </div>
        <div class="stat-card stat-orange">
          <div class="stat-icon">🏢</div>
          <div class="stat-info">
            <div class="stat-value">{{ uniqueDepts }}</div>
            <div class="stat-label">แผนกที่เบิก</div>
          </div>
        </div>
        <div class="stat-card stat-purple">
          <div class="stat-icon">🔧</div>
          <div class="stat-info">
            <div class="stat-value">{{ uniqueItems }}</div>
            <div class="stat-label">ประเภทอุปกรณ์</div>
          </div>
        </div>
      </div>

      <!-- Table Card -->
      <div class="table-card">
        <div class="table-header">
          <div class="table-title-row">
            <h2 class="table-title">
              <span class="title-icon">📊</span>
              ข้อมูลการเบิกอุปกรณ์
            </h2>
            <button class="refresh-btn" @click="fetchData" :disabled="loading" id="btn-refresh">
              <span class="refresh-icon" :class="{ spinning: loading }">🔄</span>
              {{ loading ? 'กำลังโหลด...' : 'รีเฟรช' }}
            </button>
          </div>
          <!-- Search -->
          <div class="search-bar" v-if="!loading && !error && items.length > 0">
            <span class="search-icon">🔍</span>
            <input
              type="text"
              v-model="searchQuery"
              placeholder="ค้นหา ชื่อ, อุปกรณ์, แผนก..."
              class="search-input"
              id="input-search"
            />
          </div>
        </div>

        <!-- Loading State -->
        <div v-if="loading" class="state-container">
          <div class="loader-wrapper">
            <div class="loader-ring"></div>
            <div class="loader-ring ring-2"></div>
            <div class="loader-ring ring-3"></div>
          </div>
          <p class="state-text">กำลังดึงข้อมูลจาก Google Sheets...</p>
          <p class="state-subtext">ผ่าน n8n Webhook API</p>
        </div>

        <!-- Error State -->
        <div v-else-if="error" class="state-container error-state">
          <div class="error-icon">⚠️</div>
          <p class="state-text">{{ error }}</p>
          <p class="state-subtext">กรุณาตรวจสอบ n8n Webhook URL และลองใหม่อีกครั้ง</p>
          <button class="retry-btn" @click="fetchData" id="btn-retry">ลองอีกครั้ง</button>
          <div class="demo-note">
            <p>💡 <strong>หมายเหตุ:</strong> กำลังแสดงข้อมูลตัวอย่าง (Demo Data)</p>
          </div>
        </div>

        <!-- Table -->
        <div v-else-if="filteredItems.length > 0" class="table-wrapper">
          <table class="data-table" id="equipment-table">
            <thead>
              <tr>
                <th class="th-no">ลำดับ</th>
                <th @click="sortBy('name')" class="th-sortable" id="th-name">
                  ชื่อ-นามสกุล (ผู้เบิก)
                  <span class="sort-arrow">{{ getSortIcon('name') }}</span>
                </th>
                <th @click="sortBy('department')" class="th-sortable" id="th-dept">
                  แผนก
                  <span class="sort-arrow">{{ getSortIcon('department') }}</span>
                </th>
                <th @click="sortBy('equipment')" class="th-sortable" id="th-equip">
                  รายการอุปกรณ์
                  <span class="sort-arrow">{{ getSortIcon('equipment') }}</span>
                </th>
                <th @click="sortBy('quantity')" class="th-sortable th-center" id="th-qty">
                  จำนวน
                  <span class="sort-arrow">{{ getSortIcon('quantity') }}</span>
                </th>
                <th @click="sortBy('date')" class="th-sortable" id="th-date">
                  วันที่เบิก
                  <span class="sort-arrow">{{ getSortIcon('date') }}</span>
                </th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(item, index) in filteredItems"
                :key="index"
                class="table-row"
                :class="{ 'row-even': index % 2 === 0 }"
              >
                <td class="td-no">
                  <span class="row-number">{{ index + 1 }}</span>
                </td>
                <td class="td-name">
                  <div class="name-cell">
                    <div class="avatar">{{ getInitial(item.name) }}</div>
                    <span>{{ item.name }}</span>
                  </div>
                </td>
                <td class="td-dept">
                  <span class="dept-badge" :class="getDeptClass(item.department)">
                    {{ item.department }}
                  </span>
                </td>
                <td class="td-equip">
                  <div class="equip-cell">
                    <span class="equip-icon">{{ getEquipIcon(item.equipment) }}</span>
                    <span>{{ item.equipment }}</span>
                  </div>
                </td>
                <td class="td-qty">
                  <span class="qty-badge">{{ item.quantity }}</span>
                </td>
                <td class="td-date">
                  <div class="date-cell">
                    <span class="date-icon">📅</span>
                    <span>{{ formatDate(item.date) }}</span>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- No Results -->
        <div v-else-if="!loading && searchQuery" class="state-container">
          <div class="empty-icon">🔍</div>
          <p class="state-text">ไม่พบข้อมูลที่ค้นหา</p>
          <p class="state-subtext">ลองค้นหาด้วยคำอื่น</p>
        </div>
      </div>

      <!-- API Info Card -->
      <div class="info-card">
        <div class="info-card-header">
          <span class="info-icon">⚙️</span>
          <h3>การตั้งค่า n8n API</h3>
        </div>
        <div class="api-url-box">
          <span class="api-label">Webhook URL:</span>
          <code class="api-url" id="api-url-display">{{ apiUrl }}</code>
        </div>
        <p class="info-note">
          🛠️ แก้ไข <code>N8N_WEBHOOK_URL</code> ใน <code>src/App.vue</code> ให้ตรงกับ Webhook URL ของ n8n ของคุณ
        </p>
      </div>
    </main>

    <!-- Footer -->
    <footer class="app-footer">
      <p>ข้อ 2 | Vue.js 3 + n8n API | <strong>นวพล ก๋งเอี่ยม</strong> รหัส 67706759 | ICT49467</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// ======================================================
// ⚙️ ตั้งค่า n8n Webhook URL ของคุณที่นี่
// ======================================================
const N8N_WEBHOOK_URL = 'http://localhost:5678/webhook/equipment-data'
// ======================================================

const apiUrl = ref(N8N_WEBHOOK_URL)
const items = ref([])
const loading = ref(false)
const error = ref(null)
const searchQuery = ref('')
const sortKey = ref('date')
const sortOrder = ref('desc')

// Demo data (แสดงเมื่อ API ไม่ตอบสนอง)
const demoData = [
  { name: 'นวพล ก๋งเอี่ยม', department: 'ไอที', equipment: 'ปากกา', quantity: '5', date: '2026-04-01T07:00:00.000Z' },
  { name: 'สมหญิง ใจดี', department: 'บัญชี', equipment: 'กรรไกร', quantity: '2', date: '2026-04-01T08:30:00.000Z' },
  { name: 'วิชัย สุขสันต์', department: 'การตลาด', equipment: 'เทปกาว', quantity: '3', date: '2026-04-02T09:00:00.000Z' },
  { name: 'มาลี รักเรียน', department: 'บุคคล', equipment: 'แฟ้มเอกสาร', quantity: '10', date: '2026-04-02T10:15:00.000Z' },
  { name: 'ประเสริฐ มั่นคง', department: 'ประชาสัมพันธ์', equipment: 'คัตเตอร์', quantity: '1', date: '2026-04-03T13:00:00.000Z' },
]

// Computed
const totalQty = computed(() =>
  items.value.reduce((sum, i) => sum + parseInt(i.quantity || 0), 0)
)
const uniqueDepts = computed(() =>
  new Set(items.value.map(i => i.department)).size
)
const uniqueItems = computed(() =>
  new Set(items.value.map(i => i.equipment)).size
)

const filteredItems = computed(() => {
  let data = [...items.value]
  if (searchQuery.value) {
    const q = searchQuery.value.toLowerCase()
    data = data.filter(i =>
      (i.name || '').toLowerCase().includes(q) ||
      (i.equipment || '').toLowerCase().includes(q) ||
      (i.department || '').toLowerCase().includes(q)
    )
  }
  data.sort((a, b) => {
    let valA = a[sortKey.value] || ''
    let valB = b[sortKey.value] || ''
    if (sortKey.value === 'quantity') {
      valA = parseInt(valA) || 0
      valB = parseInt(valB) || 0
    }
    if (valA < valB) return sortOrder.value === 'asc' ? -1 : 1
    if (valA > valB) return sortOrder.value === 'asc' ? 1 : -1
    return 0
  })
  return data
})

const statusText = computed(() => {
  if (loading.value) return 'กำลังโหลด...'
  if (error.value) return 'Demo Mode'
  return `โหลดแล้ว ${items.value.length} รายการ`
})
const statusIcon = computed(() => {
  if (loading.value) return '⏳'
  if (error.value) return '🟡'
  return '🟢'
})
const statusClass = computed(() => ({
  'chip-success': !loading.value && !error.value,
  'chip-warning': !!error.value,
  'chip-loading': loading.value
}))

// Methods
async function fetchData() {
  loading.value = true
  error.value = null
  try {
    const response = await fetch(N8N_WEBHOOK_URL)
    if (!response.ok) throw new Error(`HTTP ${response.status}`)
    const data = await response.json()
    // รองรับทั้ง array โดยตรงและ object ที่มี key data
    items.value = Array.isArray(data) ? data : (data.data || data.items || [])
  } catch (err) {
    console.warn('API Error:', err.message, '→ ใช้ข้อมูล Demo แทน')
    error.value = `ไม่สามารถเชื่อมต่อกับ n8n API ได้: ${err.message}`
    items.value = demoData
  } finally {
    loading.value = false
  }
}

function sortBy(key) {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'asc'
  }
}

function getSortIcon(key) {
  if (sortKey.value !== key) return '↕'
  return sortOrder.value === 'asc' ? '↑' : '↓'
}

function getInitial(name) {
  return name ? name.charAt(0) : '?'
}

function formatDate(dateStr) {
  if (!dateStr) return '-'
  try {
    const d = new Date(dateStr)
    return d.toLocaleDateString('th-TH', {
      year: 'numeric', month: 'long', day: 'numeric'
    })
  } catch {
    return dateStr
  }
}

function getDeptClass(dept) {
  const classes = {
    'ไอที': 'dept-it',
    'บัญชี': 'dept-acc',
    'บุคคล': 'dept-hr',
    'การตลาด': 'dept-mkt',
    'ประชาสัมพันธ์': 'dept-pr',
  }
  return classes[dept] || 'dept-default'
}

function getEquipIcon(equip) {
  const icons = {
    'กรรไกร': '✂️',
    'เทปกาว': '🧲',
    'ปากกา': '🖊️',
    'แฟ้มเอกสาร': '📁',
    'คัตเตอร์': '🔪',
  }
  return icons[equip] || '📦'
}

onMounted(() => {
  fetchData()
})
</script>

<style scoped>
/* ===== Layout ===== */
.app-wrapper {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* ===== Header ===== */
.app-header {
  position: relative;
  background: linear-gradient(135deg, #1a73e8 0%, #0d47a1 50%, #1557b0 100%);
  padding: 0;
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(26,115,232,0.35);
}

.header-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 10% 50%, rgba(255,255,255,0.1) 0%, transparent 60%),
    radial-gradient(circle at 90% 20%, rgba(52,168,83,0.2) 0%, transparent 40%);
}

.header-content {
  position: relative;
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 28px 40px 20px;
}

.header-icon svg {
  width: 54px;
  height: 54px;
  filter: drop-shadow(0 4px 8px rgba(0,0,0,0.2));
}

.header-text {
  flex: 1;
}

.header-title {
  font-size: 2rem;
  font-weight: 700;
  color: white;
  line-height: 1.2;
  letter-spacing: -0.5px;
}

.header-subtitle {
  font-size: 0.95rem;
  color: rgba(255,255,255,0.75);
  margin-top: 4px;
  font-weight: 300;
}

.header-badge {
  background: rgba(255,255,255,0.15);
  border: 1px solid rgba(255,255,255,0.3);
  border-radius: 50px;
  padding: 8px 18px;
  backdrop-filter: blur(10px);
}

.badge-label {
  color: white;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 1px;
}

.header-info-bar {
  position: relative;
  display: flex;
  gap: 12px;
  padding: 14px 40px;
  background: rgba(0,0,0,0.15);
  border-top: 1px solid rgba(255,255,255,0.1);
}

.info-chip {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(255,255,255,0.12);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 50px;
  padding: 5px 14px;
  font-size: 0.82rem;
  color: white;
  font-weight: 500;
  transition: background 0.2s;
}

.chip-success { border-color: rgba(52,168,83,0.6); background: rgba(52,168,83,0.2); }
.chip-warning { border-color: rgba(251,188,4,0.6); background: rgba(251,188,4,0.15); }
.chip-loading { border-color: rgba(255,255,255,0.4); }
.chip-icon { font-size: 0.9rem; }

/* ===== Main ===== */
.main-content {
  flex: 1;
  max-width: 1300px;
  margin: 0 auto;
  width: 100%;
  padding: 32px 24px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* ===== Stats Grid ===== */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.stat-card {
  background: var(--surface);
  border-radius: var(--radius-md);
  padding: 20px 24px;
  display: flex;
  align-items: center;
  gap: 16px;
  box-shadow: var(--shadow-sm);
  border: 1px solid var(--border);
  transition: transform 0.2s, box-shadow 0.2s;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 4px;
}

.stat-blue::before { background: linear-gradient(90deg, #1a73e8, #4fc3f7); }
.stat-green::before { background: linear-gradient(90deg, #34a853, #69f0ae); }
.stat-orange::before { background: linear-gradient(90deg, #fbbc04, #ff9800); }
.stat-purple::before { background: linear-gradient(90deg, #9c27b0, #e040fb); }

.stat-card:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }

.stat-icon {
  font-size: 2rem;
  width: 52px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--surface-alt);
  border-radius: var(--radius-sm);
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1;
}

.stat-label {
  font-size: 0.8rem;
  color: var(--text-secondary);
  margin-top: 4px;
  font-weight: 500;
}

/* ===== Table Card ===== */
.table-card {
  background: var(--surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--border);
  overflow: hidden;
}

.table-header {
  padding: 24px 28px 20px;
  border-bottom: 1px solid var(--border);
  background: var(--surface-alt);
}

.table-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.table-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-primary);
  display: flex;
  align-items: center;
  gap: 10px;
}

.title-icon { font-size: 1.3rem; }

.refresh-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  padding: 10px 20px;
  font-size: 0.9rem;
  font-family: 'Sarabun', sans-serif;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 2px 8px rgba(26,115,232,0.3);
}

.refresh-btn:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(26,115,232,0.4);
}

.refresh-btn:disabled { opacity: 0.6; cursor: not-allowed; }

@keyframes spin { to { transform: rotate(360deg); } }
.spinning { display: inline-block; animation: spin 1s linear infinite; }

/* ===== Search ===== */
.search-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  background: white;
  border: 1.5px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 10px 16px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-bar:focus-within {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(26,115,232,0.12);
}

.search-icon { font-size: 1rem; color: var(--text-muted); }

.search-input {
  border: none;
  outline: none;
  width: 100%;
  font-family: 'Sarabun', sans-serif;
  font-size: 0.95rem;
  color: var(--text-primary);
  background: transparent;
}

.search-input::placeholder { color: var(--text-muted); }

/* ===== States ===== */
.state-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 70px 24px;
  gap: 12px;
}

.state-text {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-primary);
}

.state-subtext { font-size: 0.9rem; color: var(--text-secondary); }
.error-icon, .empty-icon { font-size: 3rem; }

/* Loader */
.loader-wrapper {
  position: relative;
  width: 64px;
  height: 64px;
  margin-bottom: 8px;
}

.loader-ring {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 3px solid transparent;
  border-top-color: var(--primary);
  animation: spin 1s linear infinite;
}
.ring-2 {
  inset: 8px;
  border-top-color: var(--secondary);
  animation-duration: 0.8s;
  animation-direction: reverse;
}
.ring-3 {
  inset: 16px;
  border-top-color: var(--accent);
  animation-duration: 0.6s;
}

.error-state .state-text { color: var(--danger); }

.retry-btn {
  margin-top: 8px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  padding: 10px 24px;
  font-size: 0.95rem;
  font-family: 'Sarabun', sans-serif;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}
.retry-btn:hover { background: var(--primary-dark); transform: translateY(-1px); }

.demo-note {
  margin-top: 12px;
  padding: 12px 20px;
  background: rgba(251,188,4,0.1);
  border: 1px solid rgba(251,188,4,0.4);
  border-radius: var(--radius-sm);
  font-size: 0.88rem;
  color: var(--text-secondary);
}

/* ===== Table ===== */
.table-wrapper { overflow-x: auto; }

.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.92rem;
}

.data-table thead tr {
  background: linear-gradient(135deg, #1a73e8 0%, #1557b0 100%);
}

.data-table th {
  color: white;
  font-weight: 600;
  padding: 16px 18px;
  text-align: left;
  font-size: 0.88rem;
  letter-spacing: 0.3px;
  white-space: nowrap;
}

.th-no { width: 60px; text-align: center; }
.th-center { text-align: center; }

.th-sortable {
  cursor: pointer;
  user-select: none;
  transition: background 0.2s;
}
.th-sortable:hover { background: rgba(255,255,255,0.1); }

.sort-arrow { margin-left: 6px; opacity: 0.8; font-size: 0.8rem; }

.table-row {
  border-bottom: 1px solid var(--border);
  transition: background 0.15s, transform 0.1s;
}

.table-row:hover { background: var(--primary-light); }
.row-even { background: var(--surface-alt); }
.row-even:hover { background: var(--primary-light); }

.data-table td { padding: 14px 18px; color: var(--text-primary); }

/* Cells */
.td-no { text-align: center; }
.row-number {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  background: var(--primary-light);
  color: var(--primary);
  border-radius: 50%;
  font-weight: 700;
  font-size: 0.82rem;
}

.name-cell {
  display: flex;
  align-items: center;
  gap: 10px;
}

.avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.9rem;
  flex-shrink: 0;
  box-shadow: 0 2px 6px rgba(26,115,232,0.3);
}

/* Dept badges */
.dept-badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 50px;
  font-size: 0.82rem;
  font-weight: 600;
}
.dept-it { background: #e8f0fe; color: #1a73e8; border: 1px solid #c5d9fb; }
.dept-acc { background: #e6f4ea; color: #137333; border: 1px solid #b7dfbc; }
.dept-hr { background: #fce8e6; color: #c5221f; border: 1px solid #f5b8b5; }
.dept-mkt { background: #fef7e0; color: #b06000; border: 1px solid #fad27e; }
.dept-pr { background: #f3e8fd; color: #6a0dad; border: 1px solid #d8a9fb; }
.dept-default { background: var(--surface-alt); color: var(--text-secondary); border: 1px solid var(--border); }

.equip-cell {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
}

.td-qty { text-align: center; }
.qty-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 36px;
  padding: 4px 10px;
  background: linear-gradient(135deg, var(--primary), #4a90e2);
  color: white;
  border-radius: 50px;
  font-weight: 700;
  font-size: 0.9rem;
  box-shadow: 0 2px 6px rgba(26,115,232,0.25);
}

.date-cell {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-secondary);
  font-size: 0.88rem;
}

/* ===== Info Card ===== */
.info-card {
  background: var(--surface);
  border-radius: var(--radius-md);
  padding: 20px 24px;
  border: 1px solid var(--border);
  box-shadow: var(--shadow-sm);
}

.info-card-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}

.info-icon { font-size: 1.2rem; }

.info-card-header h3 {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text-primary);
}

.api-url-box {
  display: flex;
  align-items: center;
  gap: 12px;
  background: #1e293b;
  border-radius: var(--radius-sm);
  padding: 12px 18px;
  margin-bottom: 12px;
}

.api-label { color: #64748b; font-size: 0.82rem; font-weight: 600; white-space: nowrap; }
.api-url { color: #7dd3fc; font-size: 0.88rem; word-break: break-all; }

.info-note {
  font-size: 0.85rem;
  color: var(--text-secondary);
  line-height: 1.6;
}
.info-note code { background: var(--surface-alt); padding: 2px 6px; border-radius: 4px; font-size: 0.82rem; color: var(--primary); }

/* ===== Footer ===== */
.app-footer {
  background: #1e293b;
  color: #94a3b8;
  text-align: center;
  padding: 16px;
  font-size: 0.85rem;
}
.app-footer strong { color: white; }

/* ===== Responsive ===== */
@media (max-width: 1024px) {
  .stats-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 640px) {
  .header-content { padding: 20px 20px 16px; }
  .header-info-bar { padding: 12px 20px; flex-wrap: wrap; }
  .main-content { padding: 20px 16px; }
  .stats-grid { grid-template-columns: repeat(2, 1fr); }
  .header-badge { display: none; }
  .header-title { font-size: 1.5rem; }
}
</style>
