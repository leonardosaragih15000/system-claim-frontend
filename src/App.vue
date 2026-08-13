<script setup>
import { ref } from 'vue';
import LoginView from './views/LoginView.vue';
import CustomerView from './views/CustomerView.vue';
import AdminView from './views/AdminView.vue';

const token = ref(localStorage.getItem('token') || '');
const currentView = ref(localStorage.getItem('token') ? 'dashboard' : 'login');
const loggedInRole = ref(localStorage.getItem('role') || '');

const handleLoginSuccess = (role, tokenVal) => {
  token.value = tokenVal;
  loggedInRole.value = role;
  currentView.value = (role === 'cs' || role === 'spv') ? 'admin' : 'customer';
};

const handleLogout = () => {
  localStorage.clear();
  token.value = '';
  loggedInRole.value = '';
  currentView.value = 'login';
};
</script>

<template>
  <div>
    <!-- Halaman Login -->
    <LoginView v-if="!token || currentView === 'login'" @login-success="handleLoginSuccess" />

    <!-- Halaman Sesuai Role (Customer / Admin) -->
    <template v-else>
      <CustomerView v-if="loggedInRole === 'user' || loggedInRole === 'customer'" @logout="handleLogout" />
      <AdminView v-else @logout="handleLogout" />
    </template>
  </div>
</template>