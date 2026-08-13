<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const emit = defineEmits(['logout']);
const API_URL = 'http://localhost:8080/api/v1';

const namaAdmin = ref(localStorage.getItem('nama_lengkap') || 'Staff Admin');
const userRole = ref((localStorage.getItem('role') || 'cs').toLowerCase()); 
const claims = ref([]);
const alertMsg = ref('');
const isSuccess = ref(false);

const showModal = ref(false);
const selectedClaim = ref(null);
const actionStatus = ref(''); 
const catatanAdmin = ref('');
const isLoading = ref(false);

const triggerAlert = (msg, success = false) => {
  alertMsg.value = msg;
  isSuccess.value = success;
  setTimeout(() => { alertMsg.value = ''; }, 7000); 
};

const getNominal = (claim) => {
  if (!claim) return 0;
  return Number(claim.nilai_klaim || claim.nominal_klaim || claim.nilaiKlaim || 0);
};

const getClaimImage = (claim) => {
  if (!claim) return '';
  const rawPath = 
    claim.path_file || claim.pathFile || claim.nama_file || claim.namaFile ||
    claim.bukti_klaim?.path_file || claim.bukti_klaim?.pathFile ||
    (Array.isArray(claim.bukti_klaim) && (claim.bukti_klaim[0]?.path_file || claim.bukti_klaim[0]?.pathFile)) ||
    claim.foto_bukti || claim.file_bukti || claim.foto || '';

  if (!rawPath) return '';
  const cleanPath = rawPath.replace(/\\/g, '/');
  if (cleanPath.startsWith('http')) return cleanPath;
  if (cleanPath.startsWith('uploads/')) return `http://localhost:8080/${cleanPath}`;
  if (cleanPath.startsWith('/')) return `http://localhost:8080${cleanPath}`;
  return `http://localhost:8080/uploads/${cleanPath}`;
};

const fetchAllClaims = async () => {
  const token = localStorage.getItem('token');
  const routes = ['/admin/claims', '/claims/admin', '/claims/all', '/claims'];

  for (const route of routes) {
    try {
      const res = await axios.get(`${API_URL}${route}`, {
        headers: { 'Authorization': `Bearer ${token}` }
      });
      const rawData = res.data.data || res.data.claims || res.data.riwayat || res.data;
      if (Array.isArray(rawData)) {
        claims.value = rawData;
        return;
      }
    } catch (e) {
      // Lanjut cari rute Get All
    }
  }
  claims.value = [];
};

const openApprovalModal = (claim) => {
  selectedClaim.value = claim;
  catatanAdmin.value = claim.catatan || claim.alasan || '';

  if (userRole.value === 'spv') {
    actionStatus.value = 'menunggu_pembayaran'; 
  } else {
    const nominal = getNominal(claim);
    if (nominal < 1000000) {
      actionStatus.value = 'menunggu_pembayaran';
    } else {
      actionStatus.value = 'diteruskan_ke_spv';
    }
  }
  
  showModal.value = true;
};

const submitApproval = async () => {
  if (!selectedClaim.value) return;
  
  const c = selectedClaim.value;
  const claimId = c.id_klaim || c.klaim_id || c.claim_id || c.id;

  if (!claimId) {
    triggerAlert('GAGAL: ID Klaim tidak ditemukan di baris data.');
    return;
  }

  if (c.status?.toLowerCase() === 'selesai') {
    triggerAlert('Tindakan ditolak! Klaim ini sudah dicairkan dan tidak dapat diproses berulang kali.');
    return;
  }

  isLoading.value = true;
  const token = localStorage.getItem('token');
  
  try {
    if (actionStatus.value === 'refund') {
      
      const currentStatus = c.status?.toLowerCase();
      if (currentStatus !== 'menunggu_pembayaran') {
        const preRefundUrl = userRole.value === 'spv' 
          ? `${API_URL}/admin/claims/${claimId}/approval-spv` 
          : `${API_URL}/admin/claims/${claimId}/verifikasi-cs`;

        await axios.put(preRefundUrl, {
          status: 'menunggu_pembayaran',
          keputusan: 'menunggu_pembayaran',
          catatan: catatanAdmin.value || 'Otomatis disetujui sebelum refund'
        }, { headers: { 'Authorization': `Bearer ${token}` } });
      }

      const refundUrl = `${API_URL}/claims/${claimId}/refund`;
      const refundRes = await axios.post(refundUrl, {}, {
        headers: { 'Authorization': `Bearer ${token}` }
      });

      triggerAlert(`SUKSES REFUND! ${refundRes.data?.message || 'Dana berhasil dicairkan.'}`, true);
    
    } else {
      const targetUrl = userRole.value === 'spv' 
        ? `${API_URL}/admin/claims/${claimId}/approval-spv` 
        : `${API_URL}/admin/claims/${claimId}/verifikasi-cs`;

      await axios.put(targetUrl, {
        status: actionStatus.value,
        keputusan: actionStatus.value,
        catatan: catatanAdmin.value
      }, { headers: { 'Authorization': `Bearer ${token}` } });

      triggerAlert('SUKSES! Status klaim berhasil diperbarui!', true);
    }

    showModal.value = false;
    fetchAllClaims();
    
  } catch (error) {
    const status = error.response?.status || 'Unknown';
    const serverMsg = error.response?.data?.message || error.message;
    triggerAlert(`GAGAL (${status}): ${serverMsg}`);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchAllClaims();
});
</script>

<template>
  <div class="min-h-screen bg-slate-50 pb-12 font-sans text-slate-900">
    
    <!-- Wrapper Sticky untuk Navbar 2 Tingkat ala SF Express -->
    <div class="sticky top-0 z-40 shadow-sm">
      
      <!-- Top Utility Bar (Tingkat 1: Gelap) -->
      <div class="bg-[#121212] text-slate-300 text-[11px] py-2 px-6 flex justify-end items-center gap-6 font-medium tracking-wide border-b border-black">
        <span class="flex items-center gap-1.5 hover:text-white cursor-default transition-colors">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
          Official Website
        </span>
        <span class="flex items-center gap-1.5 hover:text-white cursor-default transition-colors">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"></path></svg>
          English
        </span>
        <span class="flex items-center gap-1.5 text-white font-bold pl-2 border-l border-slate-700">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path></svg>
          {{ namaAdmin }}
        </span>
      </div>

      <!-- Main Navbar (Tingkat 2: Terang/Putih) -->
      <header class="bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div class="flex items-center gap-5">
            <img src="/sf-logo.png" alt="SF Logo" class="h-8 w-auto object-contain drop-shadow-sm" />
            <div class="border-l-2 border-slate-200 pl-5">
              <h1 class="text-lg font-black tracking-tight leading-none text-slate-800">Dashboard Admin & CS</h1>
              <span class="text-[11px] text-red-600 font-extrabold uppercase tracking-widest mt-0.5 block">Role: {{ userRole }}</span>
            </div>
          </div>
          <div class="flex items-center">
            <button @click="emit('logout')" class="text-xs font-bold text-red-600 hover:text-white bg-red-50 hover:bg-red-600 px-6 py-2.5 rounded-xl transition-all duration-300 border border-red-100 hover:border-red-600 shadow-sm hover:shadow-md">
              Keluar Portal
            </button>
          </div>
        </div>
      </header>
    </div>

    <!-- Floating Alert -->
    <div v-if="alertMsg" 
      :class="[isSuccess ? 'bg-emerald-50 border-emerald-500 text-emerald-900 shadow-emerald-500/20' : 'bg-rose-50 border-rose-500 text-rose-900 shadow-rose-500/20']"
      class="fixed top-24 right-4 border-l-4 p-4 rounded-xl shadow-xl z-50 max-w-2xl transition-all">
      <p class="font-bold text-sm">{{ alertMsg }}</p>
    </div>

    <main class="max-w-7xl mx-auto px-6 mt-8">
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="p-6 border-b border-slate-100 flex items-center justify-between bg-white">
          <div>
            <h2 class="text-xl font-black text-slate-800">Daftar Masuk Pengajuan Klaim</h2>
            <p class="text-slate-500 text-xs mt-1 font-medium">Kelola dan verifikasi klaim pelanggan ekspedisi</p>
          </div>
          <button @click="fetchAllClaims" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold px-4 py-2.5 rounded-xl text-xs transition-colors border border-slate-200 shadow-sm">
            🔄 Refresh Data
          </button>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-widest font-black text-[10px]">
                <th class="p-5">No. Resi</th>
                <th class="p-5">Jenis Klaim</th>
                <th class="p-5">Nominal</th>
                <th class="p-5">Deskripsi / Kronologi</th>
                <th class="p-5">Status</th>
                <th class="p-5 text-center">Aksi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100 font-medium text-slate-700">
              <tr v-if="claims.length === 0">
                <td colspan="6" class="text-center py-12 text-slate-400 bg-slate-50/50">Belum ada data klaim masuk.</td>
              </tr>
              <tr v-for="(c, index) in claims" :key="c.id_klaim || c.id || index" class="hover:bg-slate-50/80 transition-colors">
                <td class="p-5 font-bold text-slate-900">{{ c.no_resi }}</td>
                <td class="p-5">{{ c.jenis_klaim }}</td>
                <td class="p-5 font-black text-slate-900">Rp {{ getNominal(c).toLocaleString('id-ID') }}</td>
                <td class="p-5 max-w-xs truncate text-slate-500" :title="c.deskripsi">{{ c.deskripsi }}</td>
                <td class="p-5">
                  <span :class="{
                    'bg-amber-50 text-amber-700 border-amber-200': c.status?.toUpperCase() === 'PENDING' || c.status?.toUpperCase() === 'DIPROSES_CS',
                    'bg-indigo-50 text-indigo-700 border-indigo-200': c.status?.toUpperCase() === 'DITERUSKAN_SPV' || c.status?.toUpperCase() === 'MENUNGGU_SPV' || c.status?.toUpperCase() === 'DITERUSKAN_KE_SPV',
                    'bg-blue-50 text-blue-700 border-blue-200': c.status?.toUpperCase() === 'MENUNGGU_PEMBAYARAN',
                    'bg-emerald-50 text-emerald-700 border-emerald-200': c.status?.toUpperCase() === 'SELESAI' || c.status?.toUpperCase() === 'DISETUJUI',
                    'bg-rose-50 text-rose-700 border-rose-200': c.status?.toUpperCase() === 'DITOLAK_CS' || c.status?.toUpperCase() === 'DITOLAK'
                  }" class="px-3 py-1.5 rounded-lg text-[10px] font-black uppercase tracking-wider border shadow-sm">
                    {{ c.status }}
                  </span>
                </td>
                <td class="p-5 text-center">
                  <button @click="openApprovalModal(c)" class="bg-slate-800 hover:bg-slate-900 text-white font-bold px-4 py-2 rounded-xl text-[11px] transition-all shadow-sm hover:shadow-md hover:-translate-y-0.5">
                    {{ c.status?.toLowerCase() === 'selesai' ? 'Lihat Detail' : 'Proses / Update' }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </main>

    <div v-if="showModal" class="fixed inset-0 bg-slate-900/40 backdrop-blur-sm flex items-center justify-center z-50 p-4 overflow-y-auto">
      <div class="bg-white rounded-3xl max-w-lg w-full p-7 shadow-2xl border border-slate-100 space-y-5 my-8">
        <div class="flex items-center justify-between border-b border-slate-100 pb-4">
          <h3 class="font-black text-slate-800 text-lg">Detail Klaim</h3>
          <button @click="showModal = false" class="text-slate-400 hover:text-rose-600 font-bold text-lg transition-colors">✕</button>
        </div>

        <div v-if="selectedClaim" class="space-y-5 text-xs">

          <div class="bg-indigo-50/50 p-4 rounded-2xl border border-indigo-100/50 space-y-1.5 shadow-inner">
            <p class="text-indigo-700 font-medium">ID Klaim: <span class="font-black text-indigo-900">{{ selectedClaim.id_klaim || selectedClaim.id }}</span></p>
            <p class="text-indigo-700 font-medium">No Resi: <span class="font-black text-indigo-900">{{ selectedClaim.no_resi || selectedClaim.noResi }}</span></p>
            <p class="text-indigo-700 font-medium">Nominal: <span class="font-black text-indigo-900 text-sm">Rp {{ getNominal(selectedClaim).toLocaleString('id-ID') }}</span></p>
          </div>

          <div class="space-y-1.5">
            <label class="block font-bold text-slate-600 uppercase tracking-wide mb-1">Foto Bukti Kerusakan</label>
            <div class="border border-slate-200 rounded-2xl p-2 bg-slate-50 text-center">
              <template v-if="getClaimImage(selectedClaim)">
                <a :href="getClaimImage(selectedClaim)" target="_blank" class="block">
                  <img :src="getClaimImage(selectedClaim)" alt="Bukti Klaim" class="max-h-32 mx-auto rounded-xl object-contain shadow-sm hover:opacity-90 transition-opacity" />
                </a>
              </template>
              <template v-else>
                <p class="text-slate-400 italic py-4">Tidak ada foto terlampir.</p>
              </template>
            </div>
          </div>

          <!-- PENGUNCIAN FORM JIKA SUDAH SELESAI -->
          <template v-if="selectedClaim.status?.toLowerCase() === 'selesai'">
            <div class="bg-emerald-50 border border-emerald-200 p-5 rounded-2xl text-center shadow-sm">
              <p class="font-black text-emerald-800 text-sm mb-1">✅ KLAIM SELESAI</p>
              <p class="text-[11px] text-emerald-600 font-medium leading-relaxed">Pencairan dana untuk resi ini sudah berhasil dieksekusi melalui Payment Gateway. Data bersifat final dan tidak dapat diubah kembali.</p>
            </div>
          </template>

          <template v-else>
            <div>
              <label class="block font-bold text-slate-600 uppercase tracking-wide mb-2">Status Keputusan (SOP)</label>
              <select v-model="actionStatus" class="w-full border border-slate-200 rounded-2xl p-3.5 font-bold text-slate-700 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none uppercase bg-white shadow-sm transition-all cursor-pointer">
                
                <template v-if="userRole === 'cs'">
                  <option value="diproses_cs">DIPROSES CS</option>
                  
                  <template v-if="getNominal(selectedClaim) < 1000000">
                    <option value="menunggu_pembayaran" class="text-blue-700">DISETUJUI CS (MENUNGGU PEMBAYARAN)</option>
                    <option value="refund" class="bg-emerald-100 text-emerald-800">✅ EKSEKUSI PENCAIRAN DANA (REFUND)</option>
                  </template>
                  
                  <option value="diteruskan_ke_spv" class="text-indigo-700">DITERUSKAN KE SPV</option>
                  <option value="ditolak_cs" class="text-rose-700">DITOLAK CS</option>
                </template>

                <template v-else>
                  <option value="menunggu_pembayaran" class="text-blue-700">DISETUJUI SPV (MENUNGGU PEMBAYARAN)</option>
                  <option value="refund" class="bg-emerald-100 text-emerald-800">✅ EKSEKUSI PENCAIRAN DANA (REFUND)</option>
                  <option value="ditolak" class="text-rose-700">DITOLAK SPV</option>
                </template>
                
              </select>
            </div>

            <div>
              <label class="block font-bold text-slate-600 uppercase tracking-wide mb-2">Catatan / Alasan</label>
              <textarea v-model="catatanAdmin" rows="3" class="w-full border border-slate-200 rounded-2xl p-3.5 font-medium text-slate-700 focus:ring-4 focus:ring-red-500/10 focus:border-red-500 focus:outline-none shadow-sm transition-all leading-relaxed" placeholder="Tuliskan catatan internal..."></textarea>
            </div>
          </template>
        </div>

        <div class="flex gap-3 pt-3">
          <button @click="showModal = false" :class="selectedClaim?.status?.toLowerCase() === 'selesai' ? 'w-full' : 'w-1/2'" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold py-3 rounded-2xl text-xs uppercase tracking-widest transition-colors">
            {{ selectedClaim?.status?.toLowerCase() === 'selesai' ? 'Tutup' : 'Batal' }}
          </button>
          
          <button v-if="selectedClaim?.status?.toLowerCase() !== 'selesai'" @click="submitApproval" :disabled="isLoading" class="w-1/2 bg-red-600 hover:bg-red-700 text-white font-black py-3 rounded-2xl text-xs uppercase tracking-widest transition-all shadow-md hover:shadow-lg hover:-translate-y-0.5">
            {{ isLoading ? 'Menyimpan...' : 'Simpan' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>