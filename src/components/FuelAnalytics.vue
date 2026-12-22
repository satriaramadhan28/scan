<script setup>
import { computed } from 'vue';
import { Fuel, Users, Receipt } from 'lucide-vue-next';
import { formatRupiah, formatNumber } from '../services/pdfExportService.js';
import { FUEL_TYPES } from '../services/spbuParser.js';

const props = defineProps({
  receipts: {
    type: Array,
    default: () => []
  }
});

const AVATAR_PALETTE = ['#d94e2a', '#0f766e', '#1d4ed8', '#b45309', '#4338ca', '#374151'];

function getAvatarColor(name) {
  const hash = String(name || 'U').split('').reduce((acc, ch) => acc + ch.charCodeAt(0), 0);
  return AVATAR_PALETTE[hash % AVATAR_PALETTE.length];
}

const totalSpent = computed(() => {
  return props.receipts.reduce((acc, curr) => acc + (Number(curr.totalPrice) || 0), 0);
});

const totalLiters = computed(() => {
  return props.receipts.reduce((acc, curr) => acc + (Number(curr.volumeLiters) || 0), 0);
});

const avgPricePerLiter = computed(() => {
  if (totalLiters.value === 0) return 0;
  return Math.round(totalSpent.value / totalLiters.value);
});

const totalTransactions = computed(() => props.receipts.length);

const driverBreakdown = computed(() => {
  const map = {};
  for (const r of props.receipts) {
    const name = r.employeeName || 'Pengguna Umum';
    if (!map[name]) {
      map[name] = {
        name,
        department: r.department || 'Operasional',
        liters: 0,
        total: 0,
        count: 0,
        color: getAvatarColor(name)
      };
    }
    map[name].liters += Number(r.volumeLiters) || 0;
    map[name].total += Number(r.totalPrice) || 0;
    map[name].count += 1;
  }
  return Object.values(map).sort((a, b) => b.total - a.total);
});

const maxDriverTotal = computed(() => {
  return driverBreakdown.value.length ? driverBreakdown.value[0].total : 0;
});

const fuelTypeBreakdown = computed(() => {
  const map = {};
  for (const r of props.receipts) {
    const type = r.fuelType || 'Pertamax (RON 92)';
    if (!map[type]) {
      const match = FUEL_TYPES.find(f => f.name === type);
      map[type] = {
        name: type,
        liters: 0,
        total: 0,
        count: 0,
        color: match?.color || '#2563eb'
      };
    }
    map[type].liters += Number(r.volumeLiters) || 0;
    map[type].total += Number(r.totalPrice) || 0;
    map[type].count += 1;
  }
  return Object.values(map).sort((a, b) => b.total - a.total);
});

const donutStyle = computed(() => {
  if (!totalSpent.value || !fuelTypeBreakdown.value.length) {
    return { background: '#e5e1d8' };
  }
  let acc = 0;
  const stops = fuelTypeBreakdown.value.map((item) => {
    const pct = (item.total / totalSpent.value) * 100;
    const start = acc.toFixed(2);
    acc += pct;
    const end = acc.toFixed(2);
    return `${item.color} ${start}% ${end}%`;
  });
  return { background: `conic-gradient(${stops.join(', ')})` };
});
</script>

<template>
  <div class="analytics-container">
    <div class="analytics-intro">
      <div>
        <h2 class="analytics-heading">Rekap Pengeluaran BBM</h2>
        <p class="analytics-subheading">Total biaya, liter terpakai, dan pembagian per driver</p>
      </div>
      <span class="total-note-count font-mono">
        <Receipt :size="13" />
        <span>{{ totalTransactions }} nota</span>
      </span>
    </div>

    <div class="summary-strip glass-panel">
      <div class="summary-cell">
        <span class="summary-label">Total Biaya</span>
        <strong class="summary-value font-mono accent">{{ formatRupiah(totalSpent) }}</strong>
        <span class="summary-hint">{{ totalTransactions }} transaksi</span>
      </div>
      <div class="summary-cell">
        <span class="summary-label">Total Volume</span>
        <strong class="summary-value font-mono">{{ formatNumber(totalLiters) }} <small>L</small></strong>
        <span class="summary-hint">bensin terpakai</span>
      </div>
      <div class="summary-cell">
        <span class="summary-label">Rata-rata Harga</span>
        <strong class="summary-value font-mono">{{ formatRupiah(avgPricePerLiter) }} <small>/L</small></strong>
        <span class="summary-hint">per liter terisi</span>
      </div>
      <div class="summary-cell">
        <span class="summary-label">Jumlah Driver</span>
        <strong class="summary-value font-mono">{{ driverBreakdown.length }}</strong>
        <span class="summary-hint">aktif mencatat</span>
      </div>
    </div>

    <div class="breakdown-grid">
      <div class="glass-panel breakdown-card">
        <div class="card-header">
          <div>
            <h3>Per Driver</h3>
            <p class="card-sub">Urut dari pengeluaran paling besar</p>
          </div>
          <span class="badge">{{ driverBreakdown.length }} orang</span>
        </div>

        <div v-if="driverBreakdown.length === 0" class="empty-state">
          <Users :size="22" class="text-muted" />
          <p class="empty-title">Belum ada catatan driver</p>
          <p class="empty-sub">Data otomatis muncul setelah ada nota yang disimpan.</p>
        </div>

        <div v-else class="driver-list">
          <div
            v-for="(d, idx) in driverBreakdown"
            :key="d.name"
            class="driver-row"
          >
            <div class="driver-row-top">
              <div class="d-info">
                <span class="d-rank font-mono">{{ idx + 1 }}</span>
                <div class="d-avatar" :style="{ backgroundColor: d.color }">
                  {{ d.name.charAt(0).toUpperCase() }}
                </div>
                <div class="d-names">
                  <span class="d-name">{{ d.name }}</span>
                  <span class="d-dept">{{ d.department }} · {{ d.count }}× isi</span>
                </div>
              </div>

              <div class="d-values">
                <span class="d-total font-mono">{{ formatRupiah(d.total) }}</span>
                <span class="d-liters font-mono">{{ formatNumber(d.liters) }} L</span>
              </div>
            </div>

            <div class="progress-track">
              <div
                class="progress-fill"
                :style="{
                  width: `${maxDriverTotal > 0 ? Math.max(4, (d.total / maxDriverTotal) * 100) : 0}%`,
                  backgroundColor: d.color
                }"
              ></div>
            </div>
          </div>
        </div>
      </div>

      <div class="glass-panel breakdown-card">
        <div class="card-header">
          <div>
            <h3>Jenis BBM</h3>
            <p class="card-sub">Porsi biaya tiap jenis bahan bakar</p>
          </div>
          <span class="badge">{{ fuelTypeBreakdown.length }} jenis</span>
        </div>

        <div v-if="fuelTypeBreakdown.length === 0" class="empty-state">
          <Fuel :size="22" class="text-muted" />
          <p class="empty-title">Belum ada data BBM</p>
          <p class="empty-sub">Jenis bahan bakar akan terhitung otomatis dari nota.</p>
        </div>

        <div v-else class="fuel-body">
          <div class="donut-row">
            <div class="donut-ring" :style="donutStyle">
              <div class="donut-hole">
                <span class="donut-label">Total</span>
                <span class="donut-val font-mono">{{ formatNumber(totalLiters) }} L</span>
              </div>
            </div>
          </div>

          <div class="fuel-list">
            <div
              v-for="item in fuelTypeBreakdown"
              :key="item.name"
              class="fuel-item"
            >
              <div class="item-top">
                <div class="item-name-group">
                  <span class="color-dot" :style="{ backgroundColor: item.color }"></span>
                  <span class="item-name">{{ item.name }}</span>
                </div>
                <div class="item-right">
                  <span class="item-pct font-mono">
                    {{ totalSpent > 0 ? ((item.total / totalSpent) * 100).toFixed(0) : 0 }}%
                  </span>
                  <span class="item-total font-mono">{{ formatRupiah(item.total) }}</span>
                </div>
              </div>
              <div class="item-sub font-mono">
                {{ formatNumber(item.liters) }} L · {{ item.count }} nota
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.analytics-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.analytics-intro {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.analytics-heading {
  font-family: var(--font-display);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}

.analytics-subheading {
  font-size: 0.84rem;
  color: var(--text-muted);
  margin-top: 2px;
}

.total-note-count {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-secondary);
  background: #ffffff;
  border: 1px solid var(--border-color);
  padding: 5px 11px;
  border-radius: var(--radius-sm);
}

.summary-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  padding: 20px 24px;
  gap: 0;
}

.summary-cell {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 0 22px;
  border-right: 1px solid var(--border-light);
}

.summary-cell:first-child { padding-left: 0; }
.summary-cell:last-child { border-right: none; padding-right: 0; }

.summary-label {
  font-size: 0.74rem;
  font-weight: 600;
  color: var(--text-muted);
}

.summary-value {
  font-size: 1.52rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
  line-height: 1.2;
}

.summary-value.accent { color: var(--fuel-primary); }

.summary-value small {
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text-muted);
}

.summary-hint {
  font-size: 0.72rem;
  color: var(--text-light);
}

.breakdown-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
  gap: 20px;
  align-items: start;
}

.breakdown-card {
  padding: 22px 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.card-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border-light);
  gap: 12px;
}

.card-header h3 {
  font-family: var(--font-display);
  font-size: 1.04rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.015em;
}

.card-sub {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.empty-state {
  padding: 36px 20px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  background: var(--bg-paper);
  border: 1px dashed var(--border-color);
  border-radius: var(--radius-md);
}

.empty-title {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-primary);
}

.empty-sub {
  font-size: 0.76rem;
  color: var(--text-muted);
}

.driver-list {
  display: flex;
  flex-direction: column;
}

.driver-row {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px 0;
  border-bottom: 1px solid var(--border-light);
}

.driver-row:first-child { padding-top: 2px; }
.driver-row:last-child { border-bottom: none; padding-bottom: 0; }

.driver-row-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.d-info {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.d-rank {
  width: 16px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-light);
  text-align: center;
  flex-shrink: 0;
}

.d-avatar {
  width: 30px;
  height: 30px;
  border-radius: 6px;
  color: #ffffff;
  font-weight: 700;
  font-size: 0.78rem;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.d-names {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.d-name {
  font-size: 0.88rem;
  font-weight: 700;
  color: var(--text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.d-dept {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.d-values {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  flex-shrink: 0;
}

.d-total {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
}

.d-liters {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.progress-track {
  height: 5px;
  background: var(--bg-subtle);
  border-radius: 999px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.3s ease;
}

.fuel-body {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.donut-row {
  display: flex;
  justify-content: center;
  padding: 4px 0;
}

.donut-ring {
  width: 148px;
  height: 148px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.donut-hole {
  width: 104px;
  height: 104px;
  border-radius: 50%;
  background: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1px;
}

.donut-label {
  font-size: 0.68rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.donut-val {
  font-size: 0.96rem;
  font-weight: 700;
  color: var(--text-primary);
}

.fuel-list {
  display: flex;
  flex-direction: column;
}

.fuel-item {
  padding: 9px 0;
  border-bottom: 1px solid var(--border-light);
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.fuel-item:last-child { border-bottom: none; padding-bottom: 0; }

.item-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.item-name-group {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.color-dot {
  width: 9px;
  height: 9px;
  border-radius: 2px;
  flex-shrink: 0;
}

.item-name {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.item-right {
  display: flex;
  align-items: center;
  gap: 9px;
  flex-shrink: 0;
}

.item-pct {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--text-muted);
}

.item-total {
  font-size: 0.86rem;
  font-weight: 700;
  color: var(--text-primary);
}

.item-sub {
  font-size: 0.71rem;
  color: var(--text-light);
  padding-left: 17px;
}

@media (max-width: 960px) {
  .summary-strip {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
  .summary-cell { border-right: none; padding: 0; }
  .breakdown-grid { grid-template-columns: 1fr; }
}

@media (max-width: 560px) {
  .summary-strip { grid-template-columns: 1fr; }
}
</style>
