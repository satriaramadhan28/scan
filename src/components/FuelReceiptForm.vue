<script setup>
import { ref, computed, watch } from 'vue';
import { 
  Fuel, 
  Building2, 
  Calendar, 
  Clock, 
  CreditCard, 
  Copy, 
  Save, 
  RotateCcw, 
  Check, 
  User, 
  Users, 
  UserPlus,
  AlertTriangle,
  CheckCircle2
} from 'lucide-vue-next';
import { getFuelPriceList, compareToOfficialPrice, verifyReceiptTotal, FUEL_PRICE_UPDATED_AT, FUEL_PRICE_REGION } from '../services/fuelPrices.js';
import { formatRupiah, formatNumber } from '../services/pdfExportService.js';

const props = defineProps({
  formData: {
    type: Object,
    required: true
  },
  isSaved: {
    type: Boolean,
    default: false
  },
  users: {
    type: Array,
    default: () => []
  },
  batchReceipts: {
    type: Array,
    default: () => []
  },
  activeBatchIndex: {
    type: Number,
    default: 0
  }
});

const emit = defineEmits([
  'update-data', 
  'save-receipt', 
  'reset-form', 
  'open-users-modal', 
  'open-api-modal',
  'select-user',
  'select-batch-item',
  'save-all-batch'
]);

const form = ref({ ...props.formData });
const copied = ref(false);
const saveFeedback = ref(false);

const fuelList = ref(getFuelPriceList());

// Batch Summary Computed
const batchTotalAmount = computed(() => {
  if (!props.batchReceipts?.length) return 0;
  return props.batchReceipts.reduce((sum, item) => sum + (Number(item.data?.totalPrice) || 0), 0);
});

const batchTotalVolume = computed(() => {
  if (!props.batchReceipts?.length) return 0;
  return props.batchReceipts.reduce((sum, item) => sum + (Number(item.data?.volumeLiters) || 0), 0);
});

// Tanggal berlaku harga (format ramah baca, mis. "2 Sep 2026")
const priceUpdatedLabel = computed(() => {
  const d = new Date(FUEL_PRICE_UPDATED_AT);
  if (Number.isNaN(d.getTime())) return FUEL_PRICE_UPDATED_AT;
  return d.toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' });
});

const activeFuel = computed(() => fuelList.value.find(f => f.name === form.value.fuelType) || null);

// Harga nota vs harga resmi
const priceCheck = computed(() => compareToOfficialPrice(form.value.fuelType, form.value.pricePerLiter));

// volume x harga harus sama dengan total
const totalCheck = computed(() => verifyReceiptTotal({
  volumeLiters: form.value.volumeLiters,
  pricePerLiter: form.value.pricePerLiter,
  totalPrice: form.value.totalPrice
}));

const isSubsidizedFuel = computed(() => !!activeFuel.value?.subsidized);
const isUnavailableFuel = computed(() => !!activeFuel.value?.unavailable);
const showReviewBanner = computed(() => form.value.needsReview || priceCheck.value.status === 'warn' || totalCheck.value.status === 'warn');

// --- Format angka gaya Indonesia (4,60 bukan 4.6) ---
// Input HTML type="number" selalu memaksa titik desimal, jadi volume ditampilkan
// lewat input teks agar nota kembali tampil persis seperti yang tercetak: 4,60.
const volumeText = ref(formatVolumeInput(form.value.volumeLiters));

function formatVolumeInput(value) {
  const num = Number(value);
  if (!num) return '';
  return num.toFixed(2).replace('.', ',');
}

/** Ubah "4,60" -> 4.6 lalu sinkronkan ke total & induk */
function commitVolume() {
  const num = parseFloat(String(volumeText.value).replace(/[^0-9,.]/g, '').replace(',', '.')) || 0;
  form.value.volumeLiters = parseFloat(num.toFixed(2));
  volumeText.value = num ? formatVolumeInput(num) : '';
  onVolumeChange();
}

/** Tampilkan angka rupiah dengan pemisah ribuan gaya Indonesia */
function formatRupiahInput(value) {
  const num = Number(value);
  return num ? num.toLocaleString('id-ID') : '';
}

function parseRupiahInput(text) {
  return parseInt(String(text).replace(/[^0-9]/g, ''), 10) || 0;
}

// Harga per liter & total ditampilkan pakai pemisah ribuan Indonesia (15.950 / 46.000)
const priceText = ref(formatRupiahInput(form.value.pricePerLiter));
const totalText = ref(formatRupiahInput(form.value.totalPrice));

function commitPrice() {
  const num = parseRupiahInput(priceText.value);
  form.value.pricePerLiter = num;
  priceText.value = formatRupiahInput(num);
  onPricePerLiterChange();
}

function commitTotal() {
  const num = parseRupiahInput(totalText.value);
  form.value.totalPrice = num;
  totalText.value = formatRupiahInput(num);
  onTotalChange();
}

/** Selaraskan seluruh isian teks setelah nilai form berubah (hasil scan / hitungan) */
function syncTextInputs() {
  volumeText.value = formatVolumeInput(form.value.volumeLiters);
  priceText.value = formatRupiahInput(form.value.pricePerLiter);
  totalText.value = formatRupiahInput(form.value.totalPrice);
}

// Salinan lokal form. Saat ada hasil pemindaian nota baru dari induk, isian form
// WAJIB ikut berubah (termasuk volume & harga/liter), jadi penanda hasil scan
// dibandingkan dulu sebelum menimpa — supaya ketikan pengguna tidak tertimpa
// tanpa sengaja saat nilainya sama.
let lastSyncedSignature = '';

function scanSignature(data) {
  return [
    data?.employeeName, data?.department,
    data?.fuelType, data?.volumeLiters, data?.pricePerLiter,
    data?.totalPrice, data?.receiptNo, data?.date, data?.time
  ].join('|');
}

watch(() => props.formData, (newVal) => {
  if (!newVal) return;
  const signature = scanSignature(newVal);
  // Kalau induk mengirim hasil scan yang baru, salin apa adanya (timpa form).
  // Kalau hanya pantulan dari perubahan yang kita kirim sendiri, jangan timpa
  // supaya pengguna tetap bisa mengetik bebas.
  if (signature !== lastSyncedSignature) {
    lastSyncedSignature = signature;
    form.value = { ...newVal };
    // Mathematical auto-fill if 2 are present and 1 is missing
    if (!Number(form.value.volumeLiters) && Number(form.value.totalPrice) && Number(form.value.pricePerLiter)) {
      form.value.volumeLiters = parseFloat((form.value.totalPrice / form.value.pricePerLiter).toFixed(2));
    } else if (!Number(form.value.pricePerLiter) && Number(form.value.totalPrice) && Number(form.value.volumeLiters)) {
      form.value.pricePerLiter = Math.round(form.value.totalPrice / form.value.volumeLiters);
    } else if (!Number(form.value.totalPrice) && Number(form.value.volumeLiters) && Number(form.value.pricePerLiter)) {
      form.value.totalPrice = Math.round(form.value.volumeLiters * form.value.pricePerLiter);
    }
    volumeText.value = formatVolumeInput(form.value.volumeLiters);
    priceText.value = formatRupiahInput(form.value.pricePerLiter);
    totalText.value = formatRupiahInput(form.value.totalPrice);
  }
}, { deep: true });

// Auto-sync Total = Volume x HargaPerLiter (dua arah dinamis)
function onVolumeChange() {
  const vol = Number(form.value.volumeLiters) || 0;
  const price = Number(form.value.pricePerLiter) || 0;
  const tot = Number(form.value.totalPrice) || 0;
  if (vol > 0 && price > 0) {
    form.value.totalPrice = Math.round(vol * price);
    totalText.value = formatRupiahInput(form.value.totalPrice);
  } else if (vol > 0 && tot > 0 && !price) {
    form.value.pricePerLiter = Math.round(tot / vol);
    priceText.value = formatRupiahInput(form.value.pricePerLiter);
  }
  clearReviewedFlag();
  emitChange();
}

function onPricePerLiterChange() {
  const vol = Number(form.value.volumeLiters) || 0;
  const price = Number(form.value.pricePerLiter) || 0;
  const tot = Number(form.value.totalPrice) || 0;
  if (vol > 0 && price > 0) {
    form.value.totalPrice = Math.round(vol * price);
    totalText.value = formatRupiahInput(form.value.totalPrice);
  } else if (tot > 0 && price > 0 && !vol) {
    form.value.volumeLiters = parseFloat((tot / price).toFixed(2));
    volumeText.value = formatVolumeInput(form.value.volumeLiters);
  }
  clearReviewedFlag();
  emitChange();
}

function onTotalChange() {
  const tot = Number(form.value.totalPrice) || 0;
  const price = Number(form.value.pricePerLiter) || 0;
  const vol = Number(form.value.volumeLiters) || 0;
  if (tot > 0 && price > 0) {
    form.value.volumeLiters = parseFloat((tot / price).toFixed(2));
    volumeText.value = formatVolumeInput(form.value.volumeLiters);
  } else if (tot > 0 && vol > 0 && !price) {
    form.value.pricePerLiter = Math.round(tot / vol);
    priceText.value = formatRupiahInput(form.value.pricePerLiter);
  }
  clearReviewedFlag();
  emitChange();
}

/** Hilangkan tanda "perlu diperiksa" begitu pengguna sudah merapikan form sendiri */
function clearReviewedFlag() {
  if (form.value.needsReview && form.value.totalPrice && form.value.volumeLiters && form.value.pricePerLiter) {
    form.value.needsReview = false;
    form.value.reviewFields = [];
  }
}

// Brand selection for quick fuel chips
const BRANDS = ['Semua', 'Pertamina', 'Shell', 'BP', 'Vivo'];
const selectedBrandTab = ref('Semua');

const displayedFuels = computed(() => {
  if (selectedBrandTab.value === 'Semua') return fuelList.value;
  return fuelList.value.filter(f => f.brand === selectedBrandTab.value);
});

// Watch fuel selection to automatically activate the matching brand tab
watch(() => form.value.fuelBrand, (newBrand) => {
  if (newBrand && BRANDS.includes(newBrand)) {
    selectedBrandTab.value = newBrand;
  }
});

function selectUser(user) {
  form.value.employeeName = user.name;
  form.value.department = user.department || 'Operasional';
  form.value.user_id = user.db_id || parseInt(String(user.id).replace(/[^0-9]/g, '')) || 1;
  form.value.id_pengisi_bbm = form.value.user_id;
  emit('select-user', user);
  emitChange();
}


function selectFuelType(fuel) {
  form.value.fuelType = fuel.name;
  form.value.fuelBrand = fuel.brand;
  // Prefill harga dari daftar harga resmi; hasil pembacaan nota tetap jadi acuan
  // selama pengguna belum mengganti jenis BBM secara manual.
  form.value.pricePerLiter = fuel.price;
  priceText.value = formatRupiahInput(fuel.price);
  onPricePerLiterChange();
}

/** Saat jenis BBM diganti lewat dropdown, harga per liter ikut disesuaikan */
function onFuelTypeSelectChange() {
  const found = fuelList.value.find(f => f.name === form.value.fuelType);
  if (found) {
    form.value.fuelBrand = found.brand;
    form.value.pricePerLiter = found.price;
    priceText.value = formatRupiahInput(found.price);
    onPricePerLiterChange();
  } else {
    emitChange();
  }
}

function emitChange() {
  lastSyncedSignature = scanSignature(form.value);
  emit('update-data', form.value);
}

function handleSave() {
  emit('save-receipt', form.value);
  saveFeedback.value = true;
  setTimeout(() => {
    saveFeedback.value = false;
  }, 2000);
}

function copyReceiptSummary() {
  const text = `📋 REKAP NOTA BENSIN SPBU
━━━━━━━━━━━━━━━━━━━━━━
👤 Pengguna : ${form.value.employeeName || 'Umum'} (${form.value.department || 'Operasional'})
🏪 SPBU     : ${form.value.spbuName || 'SPBU'} (${form.value.spbuCode || '-'})
⛽ BBM      : ${form.value.fuelType || 'BBM'}
📊 Volume   : ${formatNumber(form.value.volumeLiters)} Liter
💰 Harga/L  : ${formatRupiah(form.value.pricePerLiter)}
💵 Total    : ${formatRupiah(form.value.totalPrice)}
💳 Bayar    : ${form.value.paymentMethod || 'Tunai'}
📅 Waktu    : ${form.value.date} ${form.value.time}`;

  navigator.clipboard.writeText(text);
  copied.value = true;
  setTimeout(() => {
    copied.value = false;
  }, 2000);
}

</script>

<template>
  <div class="form-container glass-panel">
    <!-- Header -->
    <div class="form-header">
      <div class="header-left">
        <Fuel :size="20" class="form-step-icon" />
        <div>
          <h2 class="form-title">2. Periksa data nota</h2>
          <p class="form-subtitle">Pastikan rincian sudah benar sebelum disimpan.</p>
        </div>
      </div>

      <div class="header-badges">
        <button class="price-date-badge" :title="`Harga BBM acuan: ${FUEL_PRICE_REGION}. Berlaku sejak ${priceUpdatedLabel}. Ubah di menu Pengaturan.`" @click="$emit('open-api-modal')">
          <Calendar :size="12" />
          <span>Harga BBM {{ priceUpdatedLabel }}</span>
        </button>
        <span v-if="form.ocrConfidence" class="confidence-badge">
          <CheckCircle2 :size="12" />
          <span>Akurasi {{ form.ocrConfidence }}%</span>
        </span>
      </div>
    </div>

    <!-- Batch Navigator Bar (Jika ada lebih dari 1 nota terdeteksi/terpindai) -->
    <div v-if="batchReceipts && batchReceipts.length > 1" class="batch-navigator-card">
      <div class="batch-summary-row">
        <div class="batch-summary-left">
          <span class="batch-summary-title">Kumpulan Nota Terpindai ({{ batchReceipts.length }} Nota)</span>
          <span class="batch-summary-chip">
            Total: <strong>{{ formatRupiah(batchTotalAmount) }}</strong> · {{ formatNumber(batchTotalVolume) }} Ltr
          </span>
        </div>
        <button class="btn btn-primary btn-sm save-all-batch-btn" @click="$emit('save-all-batch')">
          <Save :size="14" /> Simpan Semua Nota ({{ batchReceipts.length }})
        </button>
      </div>

      <div class="batch-tabs-strip">
        <button
          v-for="(item, bIdx) in batchReceipts"
          :key="item.id || bIdx"
          class="batch-tab-item"
          :class="{ active: activeBatchIndex === bIdx }"
          @click="$emit('select-batch-item', bIdx)"
        >
          <span class="batch-tab-num">Nota #{{ bIdx + 1 }}</span>
          <span class="batch-tab-fuel">{{ item.data?.fuelType?.split(' (')[0] || item.name || 'BBM' }}</span>
          <span class="batch-tab-price">{{ formatRupiah(item.data?.totalPrice || 0) }}</span>
        </button>
      </div>
    </div>

    <!-- Peringatan Data Perlu Diperiksa -->
    <div v-if="showReviewBanner" class="review-banner">
      <div class="review-title">
        <AlertTriangle :size="15" />
        <span>Perhatian: Ada data yang perlu diperiksa</span>
      </div>
      <ul class="review-list">
        <li v-if="form.needsReview && form.reviewFields?.length">
          Tidak terbaca dari nota: <strong>{{ (form.reviewFields || []).join(', ') }}</strong>. Isi manual — sistem sengaja tidak mengisi angka apa pun agar laporan tidak salah.
        </li>
        <li v-else-if="form.needsReview">
          Sebagian data nota tidak terbaca jelas.
        </li>
        <li v-if="priceCheck.status === 'warn'">
          Harga nota <strong>{{ formatRupiah(priceCheck.note) }}</strong>/L berbeda
          {{ priceCheck.percent }}% dari harga resmi
          <strong>{{ formatRupiah(priceCheck.official) }}</strong>/L. Pastikan nota & jenis BBM sudah benar.
        </li>
        <li v-if="totalCheck.status === 'warn'">
          {{ formatNumber(form.volumeLiters) }} L × {{ formatRupiah(form.pricePerLiter) }} =
          <strong>{{ formatRupiah(totalCheck.expectedTotal) }}</strong>, sedangkan total tertulis
          <strong>{{ formatRupiah(form.totalPrice) }}</strong> (selisih {{ formatRupiah(totalCheck.diff) }}).
        </li>
      </ul>
    </div>

    <!-- Informasi Ketersediaan / Subsidi -->
    <div v-if="isUnavailableFuel" class="fuel-note warn">
      <AlertTriangle :size="14" class="fuel-note-icon" />
      <span><strong>{{ form.fuelType }}</strong> tercatat belum tersedia di SPBU sejak awal 2026. Harga di bawah hanya harga terakhir yang dipasang.</span>
    </div>
    <div v-else-if="isSubsidizedFuel" class="fuel-note ok">
      <CheckCircle2 :size="14" class="fuel-note-icon" />
      <span><strong>{{ form.fuelType }}</strong> adalah BBM subsidi — harga resmi acuan {{ formatRupiah(activeFuel?.price) }}/L di seluruh Indonesia.</span>
    </div>

    <!-- Pilihan Nama Pengguna / Driver -->
    <div class="driver-selection-box">
      <div class="driver-header-row">
        <div class="driver-label">
          <User :size="15" class="text-emerald" />
          <span>Pilih pengguna tersimpan:</span>
        </div>
        <button class="manage-users-link" @click="$emit('open-users-modal')">
          <Users :size="13" />
          <span>Kelola Daftar Nama</span>
        </button>
      </div>

      <div class="driver-chips">
        <button
          v-for="u in users"
          :key="u.id"
          class="driver-chip"
          :class="{ active: form.employeeName === u.name }"
          @click="selectUser(u)"
        >
          <span class="user-avatar-dot" :style="{ backgroundColor: u.avatarColor || '#10b981' }">
            {{ u.name.charAt(0) }}
          </span>
          <span class="driver-name-text">{{ u.name }}</span>
        </button>

        <button class="driver-chip add-chip" @click="$emit('open-users-modal')">
          <UserPlus :size="13" />
          <span>+ Tambah</span>
        </button>
      </div>
    </div>

    <!-- Quick Fuel Type Selector Chips with Brand Tabs -->
    <div class="quick-fuels-section">
      <div class="quick-fuels-header">
        <span class="quick-label">Pilihan Cepat BBM:</span>
        <div class="brand-filter-tabs">
          <button 
            v-for="b in BRANDS" 
            :key="b" 
            class="brand-tab-btn" 
            :class="{ active: selectedBrandTab === b }"
            @click="selectedBrandTab = b"
          >
            {{ b }}
          </button>
        </div>
      </div>

      <div class="fuel-chips-scroll">
        <button
          v-for="fuel in displayedFuels"
          :key="fuel.name"
          class="fuel-chip"
          :class="{ active: form.fuelType === fuel.name, unavailable: fuel.unavailable }"
          :title="`${fuel.brand} - Rp ${fuel.price.toLocaleString('id-ID')}/L${fuel.unavailable ? ' (belum tersedia)' : ''}`"
          @click="selectFuelType(fuel)"
        >
          <span class="dot" :style="{ backgroundColor: fuel.color }"></span>
          <span v-if="selectedBrandTab === 'Semua'" class="chip-brand-tag">{{ fuel.brand }}</span>
          <span>{{ fuel.name.split(' (')[0] }}</span>
        </button>
      </div>
    </div>

    <!-- Main Grid Form -->
    <div class="form-grid">
      <!-- Employee & SPBU Name -->
      <div class="form-group">
        <label class="form-label">
          <User :size="15" /> Nama Pengguna / Pengemudi
        </label>
        <input
          type="text"
          v-model="form.employeeName"
          :placeholder="users.length ? 'Pilih pengguna tersimpan' : 'Nama pengguna / pengemudi'"
          :readonly="users.length > 0"
          class="form-input"
          @input="emitChange"
        />
        <p v-if="users.length" class="field-hint">Nama mengikuti pengguna yang dipilih.</p>
      </div>

      <div class="form-group">
        <label class="form-label">
          <Building2 :size="15" /> Nama / Lokasi SPBU
        </label>
        <input
          type="text"
          v-model="form.spbuName"
          placeholder="Cth: SPBU 34.12345 TB Simatupang"
          class="form-input"
          @input="emitChange"
        />
      </div>

      <!-- Fuel Type Selection -->
      <div class="form-group">
        <label class="form-label">
          <Fuel :size="15" /> Jenis Bahan Bakar (BBM)
        </label>
        <select
          v-model="form.fuelType"
          class="form-select"
          @change="onFuelTypeSelectChange"
        >
          <option v-for="fuel in fuelList" :key="fuel.name" :value="fuel.name">
            {{ fuel.name }} — Rp {{ fuel.price.toLocaleString('id-ID') }}/L{{ fuel.unavailable ? ' (belum tersedia)' : '' }}{{ fuel.isOverridden ? ' *' : '' }}
          </option>
        </select>
        <p class="field-hint">
          Harga acuan resmi per {{ priceUpdatedLabel }} ({{ FUEL_PRICE_REGION }}).
          <button class="link-btn" @click="$emit('open-api-modal')">Ubah harga</button>
        </p>
      </div>

      <!-- Payment Method -->
      <div class="form-group">
        <label class="form-label">
          <CreditCard :size="15" /> Metode Pembayaran
        </label>
        <select
          v-model="form.paymentMethod"
          class="form-select"
          @change="emitChange"
        >
          <option value="Tunai (Cash)">Tunai (Cash)</option>
          <option value="QRIS / E-Wallet">QRIS / E-Wallet</option>
          <option value="MyPertamina">MyPertamina</option>
          <option value="Kartu Debit">Kartu Debit</option>
          <option value="Kartu Kredit">Kartu Kredit</option>
        </select>
      </div>

      <!-- Volume Liters -->
      <div class="form-group">
        <label class="form-label">
          Volume Pengisian (Liter)
        </label>
        <div class="input-with-addon">
          <input
            type="text"
            inputmode="decimal"
            v-model="volumeText"
            placeholder="0,00"
            class="form-input form-input-mono"
            @blur="commitVolume"
            @keyup.enter="commitVolume"
          />
          <span class="addon">Ltr</span>
        </div>
        <p v-if="form.derivedFields?.includes('volumeLiters')" class="field-hint">
          Dihitung dari nota: total ÷ harga per liter.
        </p>
      </div>

      <!-- Price Per Liter -->
      <div class="form-group">
        <label class="form-label">
          Harga per Liter (Rp)
        </label>
        <div class="input-with-addon">
          <span class="addon-prefix">Rp</span>
          <input
            type="text"
            inputmode="numeric"
            v-model="priceText"
            :placeholder="formatRupiahInput(activeFuel?.price || 15950)"
            class="form-input form-input-mono"
            @blur="commitPrice"
            @keyup.enter="commitPrice"
          />
        </div>
        <p v-if="activeFuel" class="field-hint" :class="{ 'hint-warn': priceCheck.status === 'warn' }">
          Harga resmi {{ activeFuel.name.split(' (')[0] }}:
          <strong>{{ formatRupiah(activeFuel.price) }}/L</strong>
          <template v-if="priceCheck.status === 'ok'"> · nota sesuai harga resmi</template>
          <template v-else-if="priceCheck.status === 'warn'"> · selisih {{ formatRupiah(Math.abs(priceCheck.diff)) }} ({{ priceCheck.percent }}%)</template>
        </p>
      </div>

      <!-- Total Price (Highlighted Hero Input) -->
      <div class="form-group col-span-2 total-hero-group">
        <div class="total-label-row">
          <span class="hero-label">Total Pembayaran BBM</span>
          <span class="formula-hint">= {{ formatNumber(form.volumeLiters) }} L × {{ formatRupiah(form.pricePerLiter) }}</span>
        </div>
        <div class="total-input-wrapper">
          <span class="total-rp">Rp</span>
          <input
            type="text"
            inputmode="numeric"
            v-model="totalText"
            placeholder="0"
            class="total-input form-input-mono"
            @blur="commitTotal"
            @keyup.enter="commitTotal"
          />
        </div>
      </div>

      <!-- Date & Time -->
      <div class="form-group">
        <label class="form-label">
          <Calendar :size="15" /> Tanggal Transaksi
        </label>
        <input 
          type="date" 
          v-model="form.date" 
          class="form-input"
          @input="emitChange"
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          <Clock :size="15" /> Jam Pengisian
        </label>
        <input 
          type="time" 
          v-model="form.time" 
          class="form-input"
          @input="emitChange"
        />
      </div>

      <!-- Pump & Nozzle -->
      <div class="form-group">
        <label class="form-label">Nomor Pompa / Selang</label>
        <div class="dual-input">
          <input 
            type="text" 
            v-model="form.pumpNo" 
            placeholder="Pompa: 04" 
            class="form-input"
            @input="emitChange"
          />
          <input 
            type="text" 
            v-model="form.nozzleNo" 
            placeholder="Nozzle: 02" 
            class="form-input"
            @input="emitChange"
          />
        </div>
      </div>

      <!-- No. Struk -->
      <div class="form-group">
        <label class="form-label">No. Struk / Transaksi</label>
        <input 
          type="text" 
          v-model="form.receiptNo" 
          placeholder="Cth: TRX-9821034"
          class="form-input form-input-mono"
          @input="emitChange"
        />
      </div>
    </div>

    <!-- Actions Footer -->
    <div class="form-actions">
      <div class="action-left">
        <button class="btn btn-secondary btn-sm" @click="$emit('reset-form')">
          <RotateCcw :size="15" /> Reset Form
        </button>
        <button class="btn btn-secondary btn-sm" @click="copyReceiptSummary">
          <Check v-if="copied" :size="15" class="text-emerald" />
          <Copy v-else :size="15" />
          <span>{{ copied ? 'Tersalin!' : 'Salin Rekap' }}</span>
        </button>
      </div>

      <div class="action-right">
        <button 
          class="btn btn-primary btn-lg save-main-btn" 
          @click="handleSave"
        >
          <Check v-if="saveFeedback" :size="20" />
          <Save v-else :size="20" />
          <span>{{ saveFeedback ? 'Berhasil Disimpan!' : 'Simpan ke Riwayat Pengeluaran' }}</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.form-container {
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-width: 0;
  max-width: 100%;
  width: 100%;
}

.form-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 14px;
  border-bottom: 1px solid var(--border-color);
  min-width: 0;
  flex-wrap: wrap;
  gap: 12px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.form-title {
  font-family: var(--font-display);
  font-size: 1.18rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.01em;
}

.form-subtitle {
  font-size: 0.78rem;
  color: var(--text-secondary);
}

/* Batch Navigator Card */
.batch-navigator-card {
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  border-radius: var(--radius-sm);
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.batch-summary-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
}

.batch-summary-left {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.batch-summary-title {
  font-size: 0.84rem;
  font-weight: 700;
  color: #0f172a;
}

.batch-summary-chip {
  font-size: 0.76rem;
  color: #334155;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  padding: 2px 8px;
  border-radius: var(--radius-full);
}

.save-all-batch-btn {
  background: #0f172a !important;
  color: #ffffff !important;
  border-color: #0f172a !important;
  font-weight: 700;
}

.batch-tabs-strip {
  display: flex;
  align-items: center;
  gap: 6px;
  overflow-x: auto;
  padding-bottom: 2px;
}

.batch-tab-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: var(--radius-xs);
  font-size: 0.76rem;
  font-weight: 600;
  color: #475569;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s ease;
}

.batch-tab-item:hover {
  border-color: #0f172a;
  color: #0f172a;
}

.batch-tab-item.active {
  background: #0f172a;
  color: #ffffff;
  border-color: #0f172a;
}

.batch-tab-num {
  font-weight: 700;
}

.batch-tab-price {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  opacity: 0.9;
}

.confidence-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 9px;
  background: #f1f5f9;
  color: #0f172a;
  border: 1px solid #e2e8f0;
  border-radius: var(--radius-full);
  font-size: 0.72rem;
  font-weight: 700;
  font-family: var(--font-mono);
}

.header-badges {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

/* Badge tanggal berlaku harga BBM */
.price-date-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 9px;
  border-radius: var(--radius-full);
  background: #f8fafc;
  color: #334155;
  border: 1px solid #e2e8f0;
  font-size: 0.72rem;
  font-weight: 600;
  font-family: var(--font-mono);
  cursor: pointer;
  transition: all 0.15s ease;
}

.price-date-badge:hover {
  background: #f1f5f9;
  color: #0f172a;
  border-color: #cbd5e1;
}

/* Banner data perlu diperiksa */
.review-banner {
  background: #fffbeb;
  border: 1px solid #fde68a;
  border-radius: var(--radius-md);
  padding: 13px 16px;
  box-shadow: 0 1px 3px rgba(217, 119, 6, 0.08);
}

.review-title {
  font-size: 0.85rem;
  font-weight: 800;
  color: #92400e;
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.review-list {
  margin: 0;
  padding-left: 18px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.review-list li {
  font-size: 0.78rem;
  line-height: 1.45;
  color: #78350f;
}

.review-list strong {
  color: #451a03;
}

/* Catatan ketersediaan / subsidi BBM */
.fuel-note {
  font-size: 0.78rem;
  line-height: 1.45;
  padding: 10px 14px;
  border-radius: var(--radius-sm);
}

.fuel-note.warn {
  background: #fff1f2;
  border: 1px solid #fecdd3;
  color: #9f1239;
}

.fuel-note.ok {
  background: #ecfdf5;
  border: 1px solid #a7f3d0;
  color: #065f46;
}

.field-hint {
  margin-top: 5px;
  font-size: 0.72rem;
  line-height: 1.4;
  color: var(--text-muted);
}

.field-hint strong {
  color: #059669;
}

.field-hint.hint-warn strong {
  color: #d97706;
}

.link-btn {
  background: none;
  border: none;
  padding: 0 2px;
  color: #059669;
  font-size: 0.72rem;
  font-weight: 700;
  text-decoration: underline;
  cursor: pointer;
}

/* Chip BBM yang belum tersedia */
.fuel-chip.unavailable {
  opacity: 0.55;
}

/* Driver Selection Box */
.driver-selection-box {
  background: #f8fafc;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 13px 15px;
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.driver-header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.driver-label {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 0.8rem;
  font-weight: 700;
  color: #0f172a;
}

.manage-users-link {
  background: none;
  border: none;
  color: #2563eb;
  font-size: 0.72rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 4px;
}

.manage-users-link:hover {
  text-decoration: underline;
}

.driver-chips {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.driver-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 13px;
  background: #ffffff;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-full);
  color: var(--text-secondary);
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: var(--shadow-sm);
}

.driver-chip:hover {
  background: #f8fafc;
  border-color: #cbd5e1;
  color: #0f172a;
  transform: translateY(-1px);
}

.driver-chip.active {
  background: #ecfdf5;
  border-color: #059669;
  color: #059669;
}

.user-avatar-dot {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.68rem;
  font-weight: 800;
  color: #fff;
}

.add-chip {
  border-style: dashed;
  color: #059669;
}

/* Quick Fuel Selector */
.quick-fuels-section {
  display: flex;
  flex-direction: column;
  gap: 9px;
  background: #f8fafc;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 12px 14px;
}

.quick-fuels-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
}

.quick-label {
  font-size: 0.75rem;
  font-weight: 700;
  color: var(--text-muted);
  white-space: nowrap;
}

.brand-filter-tabs {
  display: flex;
  align-items: center;
  gap: 4px;
  background: #f1f5f9;
  padding: 2px 4px;
  border-radius: var(--radius-full);
  border: 1px solid var(--border-color);
}

.brand-tab-btn {
  background: none;
  border: none;
  padding: 3px 9px;
  border-radius: var(--radius-full);
  font-size: 0.7rem;
  font-weight: 700;
  color: var(--text-muted);
  cursor: pointer;
  transition: all 0.15s ease;
}

.brand-tab-btn:hover {
  color: #0f172a;
}

.brand-tab-btn.active {
  background: #ffffff;
  color: #059669;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}

.fuel-chips-scroll {
  display: flex;
  align-items: center;
  gap: 7px;
  overflow-x: auto;
  padding-bottom: 3px;
}

.fuel-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  background: #ffffff;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-full);
  color: var(--text-secondary);
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s ease;
  flex-shrink: 0;
  box-shadow: var(--shadow-sm);
}

.chip-brand-tag {
  font-size: 0.68rem;
  font-weight: 700;
  color: var(--text-muted);
  text-transform: uppercase;
}

.fuel-chip:hover {
  background: #f8fafc;
  color: #0f172a;
  border-color: #cbd5e1;
  transform: translateY(-1px);
}

.fuel-chip.active {
  background: #ecfdf5;
  border-color: #059669;
  color: #059669;
}

.dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
}

/* Form Grid */
.form-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}

.col-span-2 {
  grid-column: span 2;
}

.input-with-addon {
  position: relative;
  display: flex;
  align-items: center;
}

.addon {
  position: absolute;
  right: 12px;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--text-muted);
  pointer-events: none;
}

.addon-prefix {
  position: absolute;
  left: 12px;
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text-muted);
  pointer-events: none;
}

.input-with-addon .addon-prefix + input {
  padding-left: 36px;
}

.dual-input {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

/* Total Hero Card */
.total-hero-group {
  background: #0f172a;
  border: 1px solid #1e293b;
  border-radius: var(--radius-md);
  padding: 16px 20px;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.12);
  position: relative;
  overflow: hidden;
}

.total-label-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.hero-label {
  font-family: var(--font-sans);
  font-size: 0.76rem;
  font-weight: 700;
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.formula-hint {
  font-size: 0.76rem;
  font-family: var(--font-mono);
  color: #34d399;
  font-weight: 600;
}

.total-input-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
}

.total-rp {
  font-size: 1.4rem;
  font-weight: 700;
  color: #64748b;
  font-family: var(--font-mono);
}

.total-input {
  font-size: 1.75rem;
  font-weight: 700;
  color: #ffffff;
  background: transparent;
  border: none;
  outline: none;
  width: 100%;
  font-family: var(--font-mono);
  letter-spacing: -0.02em;
}

.total-input::placeholder {
  color: #475569;
}

/* Form Actions */
.form-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 6px;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
}

.action-left, .action-right {
  display: flex;
  align-items: center;
  gap: 10px;
}

.save-main-btn {
  min-width: 260px;
  background: #0f172a;
  color: #ffffff;
  border: 1px solid #0f172a;
  font-weight: 700;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.12);
  transition: all 0.2s ease;
}

.save-main-btn:hover {
  background: #1e293b;
  border-color: #1e293b;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.18);
}

@media (max-width: 720px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
  .col-span-2 {
    grid-column: span 1;
  }
  .form-actions {
    flex-direction: column;
    align-items: stretch;
  }
  .action-left, .action-right {
    width: 100%;
    justify-content: space-between;
  }
  .save-main-btn {
    width: 100%;
  }
}

.form-container {
  padding: 19px;
  gap: 15px;
  border-color: #e2e2e2;
  border-radius: 11px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
}

.form-step-icon,
.text-emerald {
  color: var(--fuel-primary);
}

.form-input:read-only {
  background: #f8f8f8;
  color: #454545;
  cursor: default;
}

.form-title {
  font-size: 1rem;
  letter-spacing: -0.025em;
}

.form-subtitle {
  margin-top: 2px;
  color: #6b6f73;
  font-size: 0.78rem;
}

.form-header {
  padding-bottom: 13px;
  border-bottom-color: #ededed;
}

.driver-selection-box,
.quick-fuels-section {
  border: none;
  border-bottom: 1px solid var(--border-light);
  border-radius: 0;
  background: transparent;
  padding: 2px 0 14px 0;
}

.driver-label {
  color: var(--text-muted);
}

.manage-users-link,
.link-btn {
  color: var(--fuel-primary);
}

.driver-chip.active {
  border-color: var(--charcoal-dark);
  background: var(--charcoal-dark);
  color: #ffffff;
}

.fuel-chip.active {
  border-color: var(--fuel-primary);
  background: var(--fuel-subtle);
  color: var(--fuel-text);
}

.add-chip {
  color: var(--text-muted);
}

.brand-filter-tabs {
  border: none;
  background: transparent;
  padding: 0;
}

.brand-tab-btn.active {
  background: var(--bg-subtle);
  color: var(--text-primary);
  box-shadow: none;
}

.total-hero-group {
  padding: 15px 18px;
  border: 1px dashed #c7c0b2;
  border-radius: var(--radius-md);
  background: var(--bg-paper);
  box-shadow: none;
}

.total-label-row {
  padding-bottom: 8px;
  border-bottom: 1px dashed #ddd7cb;
  margin-bottom: 8px;
}

.hero-label {
  font-family: var(--font-mono);
  color: var(--text-secondary);
  letter-spacing: 0.04em;
}

.formula-hint {
  color: var(--text-muted);
  font-size: 0.72rem;
}

.total-rp {
  color: var(--text-muted);
  font-size: 1.2rem;
}

.total-input {
  color: var(--text-primary);
  font-size: 1.8rem;
}

.total-input::placeholder {
  color: #b8b2a6;
}

.save-main-btn {
  min-height: 44px;
  min-width: 220px;
  border-color: var(--fuel-hover);
  background: var(--fuel-primary);
  box-shadow: none;
}

.save-main-btn:hover {
  border-color: var(--fuel-active);
  background: var(--fuel-hover);
  box-shadow: none;
}

@media (max-width: 720px) {
  .form-container {
    padding: 15px;
  }
}
</style>
