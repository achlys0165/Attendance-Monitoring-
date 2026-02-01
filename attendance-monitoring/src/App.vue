<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import { supabase } from './supabaseClient';
import { FeedbackType, type FeedbackState, type AttendanceLog, type Usher, type AppState } from './types';
import { RESET_DELAY } from './constants';

import Header from './components/Header.vue';
import Scanner from './components/Scanner.vue';
import LogsModal from './components/LogsModal.vue';
import Login from './components/Login.vue';
import RegistrationModal from './components/RegistrationModal.vue';

const appState = ref<AppState>('LOGIN');
const ushers = ref<Usher[]>([]);
const logs = ref<AttendanceLog[]>([]);
const feedback = ref<FeedbackState>({ type: FeedbackType.IDLE });
const showLogs = ref(false);
const registrationData = ref<string | null>(null);
const loading = ref(true);

const isConfigured = !!supabase;

const fetchData = async () => {
  if (!supabase) return;
  loading.value = true;
  try {
    const { data: ushersData } = await supabase.from('ushers').select('*');
    if (ushersData) ushers.value = ushersData;

    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const { data: logsData } = await supabase
      .from('attendance_logs')
      .select('*')
      .gte('timestamp', today.toISOString())
      .order('timestamp', { ascending: false });

    if (logsData) {
      logs.value = logsData.map(l => ({
        id: l.id,
        usherName: l.usher_name,
        nfcId: l.nfc_id,
        timestamp: new Date(l.timestamp)
      }));
    }
  } catch (err) {
    console.error("Fetch error:", err);
  } finally {
    loading.value = false;
  }
};

const handleLoginSuccess = () => {
  appState.value = 'DASHBOARD';
  fetchData();
};

let resetTimeout: ReturnType<typeof setTimeout> | null = null;

const handleScan = async (nfcId: string) => {
  if (resetTimeout) clearTimeout(resetTimeout);

  const usher = ushers.value.find(u => u.id === nfcId);
  
  if (usher) {
    const now = new Date();
    if (supabase) {
      const { data, error } = await supabase
        .from('attendance_logs')
        .insert([{ nfc_id: nfcId, usher_name: usher.name, timestamp: now.toISOString() }])
        .select();

      if (!error && data) {
        logs.value.unshift({ id: data[0].id, usherName: usher.name, timestamp: now, nfcId });
        feedback.value = {
          type: FeedbackType.SUCCESS,
          message: `Welcome, ${usher.name}`,
          subMessage: `Logged at ${now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}`
        };
      } else {
        feedback.value = { type: FeedbackType.ERROR, message: 'Sync Error', subMessage: 'Could not save to DB' };
      }
    }
    resetTimeout = setTimeout(() => feedback.value = { type: FeedbackType.IDLE }, RESET_DELAY);
  } else {
    feedback.value = { type: FeedbackType.UNKNOWN_CARD, message: 'Unknown Card', subMessage: `ID: ${nfcId}`, data: nfcId };
  }
};

const handleRegister = async (name: string, id: string) => {
  if (supabase) {
    const { error } = await supabase.from('ushers').insert([{ id, name }]);
    if (error) return alert("Fail: " + error.message);
  }
  ushers.value.push({ id, name });
  registrationData.value = null;
  handleScan(id);
};

const handleLogout = () => {
  appState.value = 'LOGIN';
  feedback.value = { type: FeedbackType.IDLE };
};

const focusInput = () => {
  if (appState.value === 'DASHBOARD' && !showLogs.value && !registrationData.value) {
    window.dispatchEvent(new CustomEvent('focus-scanner'));
  }
};

onMounted(() => {
  window.addEventListener('click', focusInput);
});

onUnmounted(() => {
  window.removeEventListener('click', focusInput);
});
</script>

<template>
  <div v-if="!isConfigured" class="min-h-screen flex items-center justify-center bg-rose-50 p-6">
    <div class="max-w-md w-full bg-white rounded-[2.5rem] shadow-xl p-10 text-center space-y-6 border-2 border-amber-100">
      <h1 class="text-2xl font-bold text-slate-800">Database Setup Needed</h1>
      <p class="text-slate-500 text-sm leading-relaxed">Please add your Supabase credentials to Vercel/Environment Variables:</p>
      <div class="bg-slate-50 p-4 rounded-xl text-left text-[10px] font-mono text-slate-600 space-y-2 select-all">
        <div>NEXT_PUBLIC_SUPABASE_URL</div>
        <div>NEXT_PUBLIC_SUPABASE_ANON_KEY</div>
      </div>
      <button @click="() => window.location.reload()" class="w-full py-3 bg-rose-400 text-white rounded-xl font-bold">Refresh</button>
    </div>
  </div>

  <Login v-else-if="appState === 'LOGIN'" @login-success="handleLoginSuccess" />

  <div v-else class="min-h-screen flex flex-col bg-rose-50">
    <Header @view-logs="showLogs = true" @logout="handleLogout" />
    
    <main class="flex-1 flex items-center justify-center p-4">
      <Scanner 
        :feedback="feedback" 
        @scan="handleScan" 
        @register-request="id => registrationData = id" 
      />
    </main>

    <LogsModal v-if="showLogs" :logs="logs" @close="showLogs = false" />
    <RegistrationModal v-if="registrationData" :nfc-id="registrationData" @close="registrationData = null" @register="handleRegister" />

    <footer class="p-4 text-center text-slate-400 text-sm">
      &copy; {{ new Date().getFullYear() }} Usher's Ministry Management
    </footer>
  </div>
</template>