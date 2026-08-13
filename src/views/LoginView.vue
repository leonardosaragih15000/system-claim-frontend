<script setup>
import { ref } from 'vue';
import axios from 'axios';

const emit = defineEmits(['login-success']);
const API_URL = 'http://localhost:8080/api/v1';

const username = ref('');
const password = ref('');
const isLoading = ref(false);
const alertMsg = ref('');

const handleLogin = async () => {
  if (!username.value || !password.value) {
    alertMsg.value = 'Username dan password tidak boleh kosong!';
    return;
  }
  isLoading.value = true;
  try {
    const res = await axios.post(`${API_URL}/auth/login`, {
      username: username.value,
      password: password.value
    });
    
    const responseData = res.data;
    const token = responseData.data.token; 
    localStorage.setItem('token', token);
    
    const namaLengkap = responseData.data.user.nama_lengkap || username.value;
    const userRole = responseData.data.user.role || 'user';

    localStorage.setItem('nama_lengkap', namaLengkap);
    localStorage.setItem('role', userRole);

    emit('login-success', userRole, token);
  } catch (error) {
    alertMsg.value = 'Login gagal. Periksa username dan password Anda.';
  } finally {
    isLoading.value = false;
    setTimeout(() => alertMsg.value = '', 3000);
  }
};
</script>

<template>
  <div class="min-h-screen bg-slate-100 flex items-center justify-center p-4 relative">
    
    <!-- Notifikasi Alert Mengambang -->
    <div v-if="alertMsg" class="absolute top-6 bg-amber-50 border-l-4 border-amber-500 text-amber-900 p-4 rounded-xl shadow-md z-50">
      <p class="font-semibold text-sm">{{ alertMsg }}</p>
    </div>

    <!-- Kotak Form Login -->
    <div class="max-w-md w-full bg-white p-8 rounded-3xl shadow-2xl border border-slate-200">
      <div class="text-center mb-6">
        <img src="/sf-logo.png" alt="SF Logo" class="h-20 w-auto mx-auto mb-3 object-contain drop-shadow-md" />
        <h2 class="text-2xl font-black text-slate-900 tracking-tight">SF Express Portal</h2>
        <p class="text-slate-600 text-sm mt-1 font-medium">Masuk untuk mengelola sistem klaim ekspedisi</p>
      </div>
      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Username</label>
          <input v-model="username" class="border border-slate-300 rounded-xl w-full py-3 px-4 focus:ring-2 focus:ring-red-600 focus:outline-none transition font-medium text-slate-900" type="text" placeholder="Masukkan username">
        </div>
        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Password</label>
          <input v-model="password" class="border border-slate-300 rounded-xl w-full py-3 px-4 focus:ring-2 focus:ring-red-600 focus:outline-none transition font-medium text-slate-900" type="password" placeholder="••••••••">
        </div>
        <button @click="handleLogin" :disabled="isLoading" class="w-full bg-red-600 hover:bg-red-700 text-white font-bold py-3.5 px-4 rounded-xl shadow-lg transition duration-200 disabled:opacity-50 mt-2 text-sm tracking-wider uppercase">
          {{ isLoading ? 'Memproses...' : 'Masuk ke Sistem' }}
        </button>
      </div>
    </div>
  </div>
</template>