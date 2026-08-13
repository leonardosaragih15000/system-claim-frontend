<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const emit = defineEmits(['logout']);
const API_URL = 'http://localhost:8080/api/v1';

const namaLengkap = ref(localStorage.getItem('nama_lengkap') || 'Pelanggan');
const alertMsg = ref('');
const isSuccess = ref(false);
const isLoading = ref(false);

// Form State
const noResiInput = ref('');
const resiValid = ref(false);
const resiData = ref(null);
const jenisKlaim = ref('barang_rusak');
const nilaiKlaim = ref('');
const namaBank = ref(''); // Default kosong agar memilih dari list
const noRekening = ref('');
const deskripsiKlaim = ref('');
const fileBukti = ref(null);

// History State
const myClaims = ref([]);

const triggerAlert = (msg, success = false) => {
  alertMsg.value = msg;
  isSuccess.value = success;
  setTimeout(() => {
    alertMsg.value = '';
  }, 4000);
};

// 1. Cek Resi / AWB Validation
const handleCekResi = async () => {
  if (!noResiInput.value) {
    triggerAlert('Masukkan nomor resi terlebih dahulu!');
    return;
  }
  isLoading.value = true;
  try {
    const token = localStorage.getItem('token');
    const res = await axios.post(`${API_URL}/claims/cek-resi`, {
      no_resi: noResiInput.value
    }, {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    
    resiData.value = res.data.data || res.data;
    resiValid.value = true;
    triggerAlert('Nomor resi valid dan ditemukan di sistem!', true);
  } catch (error) {
    resiValid.value = false;
    resiData.value = null;
    triggerAlert(error.response?.data?.message || 'Nomor resi tidak ditemukan di sistem.');
  } finally {
    isLoading.value = false;
  }
};

const handleFileUpload = (event) => {
  fileBukti.value = event.target.files[0];
};

// 2. Submit Pengajuan Klaim
const handleSubmitKlaim = async () => {
  if (!resiValid.value) {
    triggerAlert('Pastikan nomor resi sudah diverifikasi!');
    return;
  }
  if (!nilaiKlaim.value || !namaBank.value || !noRekening.value || !deskripsiKlaim.value || !fileBukti.value) {
    triggerAlert('Mohon lengkapi seluruh field formulir (termasuk memilih bank)!');
    return;
  }

  isLoading.value = true;
  try {
    const formData = new FormData();
    formData.append('no_resi', noResiInput.value);
    formData.append('jenis_klaim', jenisKlaim.value);
    formData.append('nilai_klaim', nilaiKlaim.value);
    formData.append('nama_bank', namaBank.value);
    formData.append('no_rekening', noRekening.value);
    formData.append('deskripsi', deskripsiKlaim.value);
    formData.append('foto_bukti', fileBukti.value);

    const token = localStorage.getItem('token');
    await axios.post(`${API_URL}/claims/ajukan`, formData, {
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'multipart/form-data'
      }
    });

    triggerAlert('Pengajuan klaim berhasil dikirim!', true);
    resetForm();
    fetchMyClaims();
  } catch (error) {
    triggerAlert(error.response?.data?.message || 'Gagal mengajukan klaim.');
  } finally {
    isLoading.value = false;
  }
};

const resetForm = () => {
  noResiInput.value = '';
  resiValid.value = false;
  resiData.value = null;
  nilaiKlaim.value = '';
  namaBank.value = '';
  noRekening.value = '';
  deskripsiKlaim.value = '';
  fileBukti.value = null;
};

// 3. Fetch Riwayat Klaim Pelanggan
const fetchMyClaims = async () => {
  const token = localStorage.getItem('token');
  const routes = ['/claims/my-claims', '/claims/riwayat', '/claims'];
  
  for (const route of routes) {
    try {
      const res = await axios.get(`${API_URL}${route}`, {
        headers: { 'Authorization': `Bearer ${token}` }
      });
      const rawData = res.data.data || res.data.claims || res.data.riwayat || res.data;
      if (Array.isArray(rawData) && rawData.length > 0) {
        myClaims.value = rawData;
        return; 
      }
    } catch (e) {
      // Lanjut mencoba rute berikutnya jika rute ini gagal
    }
  }
  myClaims.value = [];
};

onMounted(() => {
  fetchMyClaims();
});
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 pb-12 font-sans">
    
    <!-- Wrapper Sticky untuk Navbar 2 Tingkat ala SF Express Official -->
    <div class="sticky top-0 z-40 shadow-sm">
      
      <!-- Top Utility Bar (Tingkat 1: Sabuk Hitam Tipis) -->
      <div class="bg-[#121212] text-slate-300 text-[11px] py-2 px-4 md:px-6 flex justify-end items-center gap-6 font-medium tracking-wide border-b border-black">
        <span class="flex items-center gap-1.5 hover:text-white cursor-default transition-colors">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
          Official Website
        </span>
        <span class="flex items-center gap-1.5 hover:text-white cursor-default transition-colors">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"></path></svg>
          English
        </span>
      </div>

      <!-- Main Navbar (Tingkat 2: Putih Terang Premium) -->
      <header class="bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 py-3.5 flex items-center justify-between">
          <div class="flex items-center gap-4">
            <img src="/sf-logo.png" alt="SF Logo" class="h-9 w-auto object-contain drop-shadow-sm" />
            <div class="border-l-2 border-slate-200 pl-4">
              <h1 class="text-lg font-black text-slate-800 tracking-tight leading-none">Portal Pelanggan</h1>
              <span class="text-[11px] text-slate-500 font-bold tracking-wide uppercase mt-0.5 block">SF Express Claim</span>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <span class="text-xs font-bold text-slate-700 bg-slate-100 px-4 py-2 rounded-xl border border-slate-200 shadow-inner flex items-center gap-2">
              <span class="text-lg leading-none">👤</span> {{ namaLengkap }}
            </span>
            <button @click="emit('logout')" class="text-xs font-bold text-red-600 hover:text-white bg-red-50 hover:bg-red-600 px-5 py-2 rounded-xl transition-all duration-300 border border-red-100 hover:border-red-600 shadow-sm hover:shadow-md">
              Keluar
            </button>
          </div>
        </div>
      </header>
    </div>

    <!-- Floating Alert (Disesuaikan posisinya karena header lebih tinggi) -->
    <div v-if="alertMsg" 
      :class="[isSuccess ? 'bg-emerald-50 border-emerald-400 text-emerald-800 shadow-emerald-500/10' : 'bg-rose-50 border-rose-400 text-rose-800 shadow-rose-500/10']"
      class="fixed top-28 right-4 border-l-4 p-4 rounded-xl shadow-xl z-50 max-w-md transition-all duration-300 transform translate-y-0">
      <p class="font-bold text-sm tracking-wide">{{ alertMsg }}</p>
    </div>

    <!-- Content Body -->
    <main class="max-w-6xl mx-auto px-4 mt-8 grid grid-cols-1 lg:grid-cols-3 gap-8">
      
      <!-- Left Column: Form Pengajuan (2/3 width) -->
      <section class="lg:col-span-2 space-y-6">
        <div class="bg-white rounded-3xl p-7 shadow-md border border-slate-100 relative overflow-hidden">
          
          <!-- Ornamen dekoratif sudut -->
          <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-red-600 to-rose-400"></div>

          <h2 class="text-xl font-black text-slate-800 mb-1 flex items-center gap-2">
            <span class="text-2xl drop-shadow-sm">📝</span> Ajukan Klaim Baru
          </h2>
          <p class="text-slate-500 text-xs font-medium mb-8 tracking-wide">Langkah 1: Verifikasi Nomor Resi Paket Anda</p>

          <!-- Step 1: Resi Verification -->
          <div class="flex gap-3 mb-8">
            <input v-model="noResiInput" :disabled="resiValid" class="border border-slate-200 rounded-2xl px-5 py-3.5 text-sm w-full focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none uppercase font-bold text-slate-700 disabled:bg-slate-50 disabled:text-slate-400 disabled:border-slate-100 transition-all shadow-inner" placeholder="Contoh: EXP-123451789" />
            
            <button v-if="!resiValid" @click="handleCekResi" :disabled="isLoading" class="bg-slate-800 hover:bg-slate-900 text-white font-bold px-7 py-3.5 rounded-2xl text-xs uppercase tracking-widest whitespace-nowrap shadow-md hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300">
              Cek Resi
            </button>
            <button v-else @click="resiValid = false" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold px-6 py-3.5 rounded-2xl text-xs uppercase tracking-widest shadow-sm hover:shadow-md transition-all duration-300">
              Ubah
            </button>
          </div>

          <!-- Step 2: Form Details -->
          <div v-if="resiValid" class="space-y-5 pt-6 border-t border-slate-100 animate-fade-in">
            
            <div v-if="resiData" class="bg-indigo-50/50 p-5 rounded-2xl border border-indigo-100/50 text-xs space-y-1.5 shadow-inner">
              <p class="font-bold text-indigo-900 uppercase tracking-wider mb-2">📦 Detail Pengiriman Valid</p>
              <p class="text-indigo-700 font-medium">Pengirim/Nama: <span class="font-black text-indigo-900">{{ resiData.nama || '-' }}</span></p>
              <p class="text-indigo-700 font-medium">Rute: <span class="font-black text-indigo-900">{{ resiData.asal || '-' }} ➔ {{ resiData.tujuan || '-' }}</span></p>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-1.5 ml-1">Jenis Klaim</label>
              <select v-model="jenisKlaim" class="w-full border border-slate-200 rounded-2xl p-3.5 text-sm font-semibold text-slate-700 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none bg-white shadow-sm transition-all cursor-pointer">
                <option value="barang_rusak">Barang Rusak</option>
                <option value="barang_hilang">Barang Hilang</option>
                <option value="keterlambatan_parah">Keterlambatan Parah</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-1.5 ml-1">Nilai Klaim (Rp)</label>
              <input v-model="nilaiKlaim" type="number" class="w-full border border-slate-200 rounded-2xl p-3.5 text-sm font-bold text-slate-800 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none shadow-sm transition-all placeholder:font-medium placeholder:text-slate-300" placeholder="Contoh: 150000" />
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
              
              <!-- DROPDOWN NAMA BANK -->
              <div>
                <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-1.5 ml-1">Nama Bank Tujuan</label>
                <select v-model="namaBank" class="w-full border border-slate-200 rounded-2xl p-3.5 text-sm font-bold text-slate-800 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none uppercase bg-white shadow-sm transition-all cursor-pointer">
                  <option value="" disabled selected>-- Pilih Bank --</option>
                  <option value="BCA">BCA (Bank Central Asia)</option>
                  <option value="MANDIRI">Bank Mandiri</option>
                  <option value="BNI">BNI (Bank Negara Indonesia)</option>
                  <option value="BRI">BRI (Bank Rakyat Indonesia)</option>
                  <option value="BSI">BSI (Bank Syariah Indonesia)</option>
                  <option value="CIMB">CIMB Niaga</option>
                  <option value="PERMATA">Permata Bank</option>
                  <option value="DANAMON">Danamon</option>
                  <option value="BNC">BNC (Bank Neo Commerce)</option>
                  <option value="JAGO">Bank Jago</option>
                  <option value="SEABANK">SeaBank</option>
                  <option value="LAINNYA">Bank Lainnya / E-Wallet</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-1.5 ml-1">Nomor Rekening</label>
                <input v-model="noRekening" type="text" class="w-full border border-slate-200 rounded-2xl p-3.5 text-sm font-bold text-slate-800 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none shadow-sm transition-all placeholder:font-medium placeholder:text-slate-300" placeholder="Contoh: 0987654320" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-1.5 ml-1">Deskripsi Kronologi</label>
              <textarea v-model="deskripsiKlaim" rows="3" class="w-full border border-slate-200 rounded-2xl p-3.5 text-sm font-medium text-slate-700 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none shadow-sm transition-all placeholder:font-medium placeholder:text-slate-300 leading-relaxed" placeholder="Jelaskan kondisi barang atau kronologi kejadian secara detail..."></textarea>
            </div>

            <div class="bg-slate-50/50 p-4 rounded-2xl border border-slate-200 border-dashed">
              <label class="block text-xs font-bold text-slate-600 uppercase tracking-wide mb-2 ml-1">Foto Bukti Kerusakan / KTP</label>
              <input @change="handleFileUpload" type="file" accept="image/*" class="w-full text-sm text-slate-500 file:mr-4 file:py-2.5 file:px-5 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-red-50 file:text-red-600 hover:file:bg-red-100 hover:file:text-red-700 cursor-pointer transition-all" />
            </div>

            <button @click="handleSubmitKlaim" :disabled="isLoading" class="w-full mt-4 bg-gradient-to-r from-red-600 to-rose-600 hover:from-red-700 hover:to-rose-700 text-white font-black py-4 px-4 rounded-2xl shadow-lg shadow-red-500/30 hover:shadow-xl hover:shadow-red-500/40 hover:-translate-y-0.5 text-xs uppercase tracking-widest transition-all duration-300">
              {{ isLoading ? 'MENGIRIM DATA...' : '🚀 KIRIM PENGAJUAN KLAIM' }}
            </button>
          </div>
        </div>
      </section>

      <!-- Right Column: Riwayat Klaim Pelanggan -->
      <section class="space-y-4">
        <div class="bg-white rounded-3xl p-7 shadow-md border border-slate-100">
          <h2 class="text-lg font-black text-slate-800 mb-5 flex items-center gap-2">
            <span class="text-2xl drop-shadow-sm">📋</span> Riwayat Klaim Saya
          </h2>

          <div v-if="myClaims.length === 0" class="text-center py-10 bg-slate-50 rounded-2xl border border-slate-100 border-dashed">
            <p class="text-slate-400 font-medium text-xs">Belum ada pengajuan klaim.</p>
          </div>

          <div v-else class="space-y-3 max-h-[550px] overflow-y-auto pr-2 custom-scrollbar">
            <div v-for="(claim, index) in myClaims" :key="claim.id_klaim || claim.id || index" class="p-4 rounded-2xl border border-slate-100 bg-white hover:border-red-200 hover:shadow-md transition-all duration-300 space-y-2 group cursor-default relative overflow-hidden">
              
              <div class="flex items-center justify-between">
                <span class="font-black text-xs text-slate-800 group-hover:text-red-600 transition-colors">{{ claim.no_resi }}</span>
                
                <span :class="{
                  'bg-amber-50 text-amber-700 border-amber-200': claim.status?.toLowerCase() === 'pending' || claim.status?.toLowerCase() === 'diproses_cs',
                  'bg-blue-50 text-blue-700 border-blue-200': claim.status?.toLowerCase() === 'menunggu_pembayaran',
                  'bg-emerald-50 text-emerald-700 border-emerald-200': claim.status?.toLowerCase() === 'selesai',
                  'bg-rose-50 text-rose-700 border-rose-200': claim.status?.toLowerCase() === 'ditolak' || claim.status?.toLowerCase() === 'ditolak_cs'
                }" class="text-[9px] font-black px-2.5 py-1 rounded-lg uppercase tracking-wider border shadow-sm">
                  {{ claim.status }}
                </span>
              </div>
              
              <p class="text-sm font-black text-slate-900 tracking-tight">Rp {{ Number(claim.nilai_klaim || claim.nominal_klaim || 0).toLocaleString('id-ID') }}</p>
              <p class="text-[11px] text-slate-500 font-medium leading-relaxed line-clamp-2">{{ claim.deskripsi }}</p>
            </div>
          </div>
        </div>
      </section>

    </main>
  </div>
</template>

<style scoped>
/* Tambahan agar scrollbar di riwayat klaim lebih manis */
.custom-scrollbar::-webkit-scrollbar {
  width: 4px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background-color: #cbd5e1;
  border-radius: 20px;
}
.custom-scrollbar:hover::-webkit-scrollbar-thumb {
  background-color: #94a3b8;
}
/* Animasi fade in untuk form transisi */
.animate-fade-in {
  animation: fadeIn 0.4s ease-out forwards;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-5px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>