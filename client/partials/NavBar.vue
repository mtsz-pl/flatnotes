<template>
  <nav class="mb-2 flex justify-between align-top md:mb-12">
    <RouterLink :to="{ name: 'home' }">
      <Logo responsive></Logo>
    </RouterLink>
    <div class="flex grow items-start justify-end">
      <!-- New Note -->
      <RouterLink v-if="showNewButton" :to="{ name: 'new' }">
        <CustomButton :iconPath="mdilPlusCircle" label="New Note" />
      </RouterLink>
      <!-- Search -->
      <CustomButton
        class="ml-1"
        :iconPath="mdilMagnify"
        label="Search"
        @click="emit('toggleSearchModal')"
      />
      <!-- Log Out -->
      <CustomButton
        v-if="showLogOutButton"
        class="ml-1"
        :iconPath="mdilLogout"
        label="Log Out"
        @click="logOut"
      />
    </div>
  </nav>
</template>

<script setup>
import { mdilLogout, mdilMagnify, mdilPlusCircle } from "@mdi/light-js";
import { computed } from "vue";
import { RouterLink, useRouter } from "vue-router";

import CustomButton from "../components/CustomButton.vue";
import Logo from "../components/Logo.vue";
import { authTypes } from "../constants.js";
import { useGlobalStore } from "../globalStore.js";
import { clearStoredToken } from "../tokenStorage.js";

const globalStore = useGlobalStore();
const router = useRouter();

const emit = defineEmits(["toggleSearchModal"]);

const showNewButton = computed(() => {
  return globalStore.config.authType !== authTypes.readOnly;
});

const showLogOutButton = computed(() => {
  return ![authTypes.none, authTypes.readOnly].includes(
    globalStore.config.authType,
  );
});

function logOut() {
  clearStoredToken();
  localStorage.clear();
  router.push({ name: "login" });
}
</script>
