<script setup lang="ts">
import { type AttendanceLog } from '../types';
const props = defineProps<{ logs: AttendanceLog[] }>();
defineEmits(['close']);

const exportCSV = () => {
  const content = [
    ['Name', 'Time', 'ID'].join(','),
    ...props.logs.map(l => [`"${l.usherName}"`, `"${l.timestamp.toLocaleTimeString()}"`, `"${l.nfcId}"`].join(','))
  ].join('\n');
  const blob = new Blob([content], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `Logs_${new Date().toISOString().split('T')[0]}.csv`;
  a.click();
};
</script>
<template>
  <div class="fixed inset-0 z-50 flex items-center justify-center p-4">
    <div class="absolute inset-0 bg-slate-900/40 backdrop-blur-sm" @click="$emit('close')"></div>
    <div class="relative bg-white w-full max-w-2xl rounded-3xl shadow-2xl flex flex-col max-h-[80vh]">
      <div class="p-6 border-b flex justify-between items-center">
        <h3 class="text-xl font-bold">Today's Logs</h3>
        <button @click="$emit('close')" class="text-slate-400">✕</button>
      </div>
      <div class="flex-1 overflow-y-auto p-6 space-y-4">
        <div v-for="log in logs" :key="log.id" class="flex justify-between p-4 bg-rose-50 rounded-2xl">
          <div>
            <p class="font-semibold">{{ log.usherName }}</p>
            <p class="text-xs text-slate-400">{{ log.nfcId }}</p>
          </div>
          <p class="text-rose-600 font-medium">{{ log.timestamp.toLocaleTimeString() }}</p>
        </div>
      </div>
      <div class="p-6 border-t flex justify-end space-x-2">
        <button v-if="logs.length" @click="exportCSV" class="bg-rose-400 text-white px-6 py-2 rounded-full">Export CSV</button>
        <button @click="$emit('close')" class="bg-slate-100 px-6 py-2 rounded-full">Close</button>
      </div>
    </div>
  </div>
</template>
