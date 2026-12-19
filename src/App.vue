<script setup lang="ts">
import AppLayout from "./components/AppLayout.vue";
import { Toaster } from "vue-sonner";
</script>

<template>
  <AppLayout />
  <Toaster position="bottom-right" :theme="'dark'" rich-colors />
</template>
