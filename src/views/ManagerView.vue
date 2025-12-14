<script setup lang="ts">
import { ref } from 'vue';

const activeTab = ref('data-manager');
</script>

<template>
  <div class="manager-container">
    <aside class="lnb">
      <div class="brand">
        <img src="/Ontology Industries logo.png" alt="Ontology Industries" class="nav-logo" />
        <span class="brand-text">ONTOLOGY<span class="highlight">.IND</span></span>
      </div>
      <nav class="menu">
        <button :class="['menu-item', { active: activeTab === 'data-manager' }]" @click="activeTab = 'data-manager'">
          Data Manager
        </button>
        <button :class="['menu-item', { active: activeTab === 'ontology-manager' }]"
          @click="activeTab = 'ontology-manager'">
          Ontology Manager
        </button>
        <button :class="['menu-item', { active: activeTab === 'object-storage' }]"
          @click="activeTab = 'object-storage'">
          Object Storage
        </button>
      </nav>
    </aside>
    <main class="main-content">
      <iframe v-if="activeTab === 'data-manager'" src="/nifi/" class="content-iframe"></iframe>
      <iframe v-else-if="activeTab === 'object-storage'" src="http://localhost:9001/" class="content-iframe"></iframe>
      <div v-else class="center-logo">
        <img src="/Ontology Industries logo.png" alt="Ontology Industries" class="large-logo" />
      </div>
    </main>
  </div>
</template>

<style scoped>
.manager-container {
  display: flex;
  height: 100vh;
  background-color: #0B0E14;
  color: #E2E8F0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.lnb {
  width: 260px;
  background-color: #1E293B;
  border-right: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  flex-direction: column;
}

.brand {
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.nav-logo {
  height: 24px;
  width: auto;
}

.brand-text {
  font-weight: 800;
  font-size: 1rem;
  color: #fff;
}

.highlight {
  color: #38BDF8;
}

.menu {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.menu-item {
  background: transparent;
  border: none;
  color: #94A3B8;
  padding: 0.75rem 1rem;
  text-align: left;
  cursor: pointer;
  border-radius: 6px;
  font-weight: 500;
  transition: all 0.2s;
  font-size: 0.95rem;
}

.menu-item:hover {
  color: #fff;
  background-color: rgba(255, 255, 255, 0.05);
}

.menu-item.active {
  background-color: rgba(56, 189, 248, 0.1);
  color: #38BDF8;
}

.main-content {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
  background-size: 40px 40px;
}

.center-logo {
  opacity: 0.5;
  animation: pulse 3s infinite ease-in-out;
}

.large-logo {
  width: 200px;
  height: auto;
}

.content-iframe {
  width: 100%;
  height: 100%;
  border: none;
}

@keyframes pulse {

  0%,
  100% {
    opacity: 0.3;
    transform: scale(0.95);
  }

  50% {
    opacity: 0.6;
    transform: scale(1.05);
  }
}
</style>
