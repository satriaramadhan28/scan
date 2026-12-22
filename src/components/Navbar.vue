<script setup>
import { computed } from 'vue';
import { Fuel, RefreshCw, BookOpen, Settings, ChevronDown } from 'lucide-vue-next';

const props = defineProps({
  activeTab: { type: String, default: 'scanner' },
  savedCount: { type: Number, default: 0 },
  hasApiKey: { type: Boolean, default: false },
  currentEngine: { type: String, default: 'paddleocr' },
  activeUser: { type: Object, default: () => null },
  fuelPriceStatus: { type: Object, default: () => ({ mode: 'bawaan', label: 'Harga bawaan', updatedAt: '' }) },
  isUpdatingPrices: { type: Boolean, default: false }
});

defineEmits(['change-tab', 'open-api-modal', 'open-samples-modal', 'open-users-modal', 'refresh-fuel-price']);

const priceDateLabel = computed(() => {
  const raw = props.fuelPriceStatus?.updatedAt;
  if (!raw) return 'acuan';
  const d = new Date(raw);
  if (Number.isNaN(d.getTime())) return raw;
  return d.toLocaleDateString('id-ID', { day: 'numeric', month: 'short' });
});
</script>

<template>
  <header class="navbar-wrapper">
    <div class="navbar-container">
      <!-- Left: Brand -->
      <div class="brand-group" @click="$emit('change-tab', 'scanner')">
        <span class="brand-mark">
          <Fuel :size="16" />
        </span>
        <span class="brand-name">FuelScan</span>
      </div>

      <!-- Center: Underline Tabs -->
      <nav class="nav-tabs" aria-label="Navigasi">
        <button
          class="nav-tab"
          :class="{ active: activeTab === 'scanner' }"
          @click="$emit('change-tab', 'scanner')"
        >
          <span>Scan Nota</span>
        </button>

        <button
          class="nav-tab"
          :class="{ active: activeTab === 'history' }"
          @click="$emit('change-tab', 'history')"
        >
          <span>Catatan</span>
          <span v-if="savedCount > 0" class="nav-count">{{ savedCount }}</span>
        </button>

        <button
          class="nav-tab"
          :class="{ active: activeTab === 'analytics' }"
          @click="$emit('change-tab', 'analytics')"
        >
          <span>Rekap</span>
        </button>
      </nav>

      <!-- Right: Actions -->
      <div class="header-actions">
        <button
          class="price-sync-btn"
          :title="`Harga BBM: ${fuelPriceStatus?.label || 'Harga bawaan'}. Klik untuk cek pembaruan.`"
          :disabled="isUpdatingPrices"
          @click="$emit('refresh-fuel-price')"
        >
          <RefreshCw :size="13" :class="{ 'spin-icon': isUpdatingPrices }" />
          <span>Harga {{ priceDateLabel }}</span>
        </button>

        <button
          class="nav-icon-btn"
          title="Coba contoh struk SPBU"
          aria-label="Lihat contoh nota"
          @click="$emit('open-samples-modal')"
        >
          <BookOpen :size="15" />
        </button>

        <button
          class="engine-btn"
          title="Pengaturan OCR & harga BBM"
          @click="$emit('open-api-modal')"
        >
          <Settings :size="14" />
          <span>Pengaturan</span>
        </button>

        <button
          class="driver-btn"
          title="Ganti pengguna / driver"
          @click="$emit('open-users-modal')"
        >
          <span class="driver-dot" :style="{ backgroundColor: activeUser?.avatarColor || '#d94e2a' }">
            {{ (activeUser?.name?.charAt(0) || '?').toUpperCase() }}
          </span>
          <span class="driver-label">{{ activeUser?.name || 'Pilih driver' }}</span>
          <ChevronDown :size="13" class="driver-chev" />
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.navbar-wrapper {
  background: #ffffff;
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar-container {
  max-width: 1260px;
  margin: 0 auto;
  padding: 0 24px;
  height: 58px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.brand-group {
  display: flex;
  align-items: center;
  gap: 9px;
  cursor: pointer;
  user-select: none;
  flex-shrink: 0;
}

.brand-mark {
  width: 28px;
  height: 28px;
  border-radius: 6px;
  background: var(--fuel-primary);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
}

.brand-name {
  font-family: var(--font-display);
  font-size: 1.12rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  color: var(--text-primary);
}

.nav-tabs {
  display: flex;
  align-items: stretch;
  gap: 6px;
  height: 100%;
  margin-right: auto;
  margin-left: 16px;
}

.nav-tab {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 0 12px;
  font-family: var(--font-sans);
  font-size: 0.86rem;
  font-weight: 500;
  color: var(--text-muted);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: color 140ms ease;
  white-space: nowrap;
}

.nav-tab:hover {
  color: var(--text-primary);
}

.nav-tab.active {
  color: var(--text-primary);
  font-weight: 700;
}

.nav-tab.active::after {
  content: '';
  position: absolute;
  left: 12px;
  right: 12px;
  bottom: -1px;
  height: 2px;
  background: var(--fuel-primary);
}

.nav-count {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--text-muted);
  background: var(--bg-subtle);
  padding: 1px 6px;
  border-radius: var(--radius-xs);
}

.nav-tab.active .nav-count {
  background: var(--fuel-subtle);
  color: var(--fuel-text);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.price-sync-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 9px;
  border: none;
  background: transparent;
  color: var(--text-muted);
  font-size: 0.76rem;
  font-weight: 500;
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: background-color 140ms ease, color 140ms ease;
  white-space: nowrap;
}

.price-sync-btn:hover:not(:disabled) {
  background: var(--bg-subtle);
  color: var(--text-primary);
}

.nav-icon-btn {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: #ffffff;
  color: var(--text-secondary);
  cursor: pointer;
  transition: background-color 140ms ease, border-color 140ms ease;
}

.nav-icon-btn:hover {
  background: var(--bg-secondary);
  border-color: var(--border-hover);
}

.engine-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 6px 10px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: #ffffff;
  color: var(--text-secondary);
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 140ms ease, border-color 140ms ease;
  white-space: nowrap;
}

.engine-btn:hover {
  background: var(--bg-secondary);
  border-color: var(--border-hover);
  color: var(--text-primary);
}

.driver-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 4px 9px 4px 5px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  color: var(--text-primary);
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 140ms ease, border-color 140ms ease;
}

.driver-btn:hover {
  background: var(--bg-subtle);
  border-color: var(--border-hover);
}

.driver-dot {
  width: 22px;
  height: 22px;
  border-radius: 5px;
  color: #ffffff;
  font-size: 0.7rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
}

.driver-label {
  max-width: 100px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.driver-chev {
  color: var(--text-muted);
}

.spin-icon {
  animation: nav-spin 0.9s linear infinite;
}

@keyframes nav-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@media (max-width: 980px) {
  .price-sync-btn {
    display: none;
  }
}

@media (max-width: 720px) {
  .navbar-container {
    padding: 0 12px;
    gap: 8px;
  }
  .nav-tabs {
    margin-left: 6px;
    gap: 0;
  }
  .nav-tab {
    padding: 0 9px;
    font-size: 0.8rem;
  }
  .driver-label, .driver-chev, .engine-btn span {
    display: none;
  }
  .driver-btn {
    padding: 4px;
  }
}
</style>
