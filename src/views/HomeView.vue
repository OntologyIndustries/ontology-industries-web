<script setup lang="ts">
import { ref, onMounted } from 'vue';

// Simple particle effect logic could go here, but let's stick to CSS for performance and simplicity first.
</script>

<template>
  <div class="home-container">
    <div class="background-grid"></div>
    <div class="glow-effect"></div>

    <nav class="navbar">
      <div class="brand">
        <img src="/Ontology Industries logo.png" alt="Ontology Industries" class="nav-logo" />
        <span class="brand-text">ONTOLOGY<span class="highlight">.IND</span></span>
      </div>
      <div class="nav-links">
        <a href="#features">Features</a>
        <a href="#docs">Docs</a>
        <a href="#login" class="btn-login">Login</a>
      </div>
    </nav>

    <main class="hero-section">
      <div class="content-wrapper">
        <div class="text-content">
          <div class="badge">Demo</div>
          <h1 class="hero-title">
            Ontology.IND<br />
            <span class="gradient-text">Reimagined</span>
          </h1>
          <p class="hero-subtitle">
            ontology management system<br>
            Model, query, and visualize complex relationships with zero friction.
          </p>

          <div class="cta-group">
            <button class="btn primary" @click="$router.push('/manager')">
              <span class="icon">>_</span> 시작하기
            </button>
            <a href="https://github.com/OntologyIndustries" target="_blank" class="btn secondary">
              오픈소스 GitHub
            </a>
          </div>

          <div class="tech-stack">
            <span>Trusted by developers at</span>
            <div class="logos">
              <span class="tech-logo">NEXUS</span>
              <span class="tech-logo">VERTEX</span>
              <span class="tech-logo">CORE</span>
            </div>
          </div>
        </div>

        <div class="visual-content">
          <div class="code-window">
            <div class="window-header">
              <div class="dots">
                <span class="dot red"></span>
                <span class="dot yellow"></span>
                <span class="dot green"></span>
              </div>
              <span class="filename">schema.ont</span>
            </div>
            <div class="window-body">
              <pre><code><span class="keyword">define</span> <span class="entity">Entity</span> <span class="brace">{</span>
  <span class="property">id</span>: <span class="type">UUID</span>;
  <span class="property">type</span>: <span class="string">"Node"</span>;
  <span class="property">relations</span>: <span class="type">Graph</span>&lt;<span class="type">Edge</span>&gt;;

  <span class="comment">// Real-time inference enabled</span>
  <span class="keyword">compute</span> <span class="function">resolveContext</span>() <span class="brace">{</span>
    <span class="keyword">return</span> <span class="this">this</span>.graph.query(<span class="string">"*"</span>);
  <span class="brace">}</span>
<span class="brace">}</span></code></pre>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
/* Reset & Base */
.home-container {
  min-height: 100vh;
  background-color: #0B0E14;
  /* Deep dark blue/black */
  color: #E2E8F0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  overflow: hidden;
  position: relative;
}

/* Background Grid */
.background-grid {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  mask-image: radial-gradient(circle at center, black 40%, transparent 100%);
  pointer-events: none;
  z-index: 0;
}

.glow-effect {
  position: absolute;
  top: -20%;
  right: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(56, 189, 248, 0.15) 0%, transparent 70%);
  filter: blur(80px);
  z-index: 0;
  pointer-events: none;
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 4rem;
  position: relative;
  z-index: 10;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.nav-logo {
  height: 32px;
  width: auto;
}

.brand-text {
  font-weight: 800;
  font-size: 1.25rem;
  letter-spacing: -0.02em;
  color: #fff;
}

.highlight {
  color: #38BDF8;
  /* Sky blue */
}

.nav-links {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-links a {
  color: #94A3B8;
  text-decoration: none;
  font-size: 0.9rem;
  transition: color 0.2s;
  font-weight: 500;
}

.nav-links a:hover {
  color: #fff;
}

.btn-login {
  color: #fff !important;
  font-weight: 600;
}

/* Hero Section */
.hero-section {
  position: relative;
  z-index: 1;
  padding: 6rem 4rem;
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  min-height: calc(100vh - 80px);
}

.content-wrapper {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 4rem;
  align-items: center;
  width: 100%;
}

/* Text Content */
.badge {
  display: inline-block;
  padding: 0.35rem 0.85rem;
  background: rgba(56, 189, 248, 0.1);
  color: #38BDF8;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
  border: 1px solid rgba(56, 189, 248, 0.2);
  letter-spacing: 0.05em;
}

.hero-title {
  font-size: 4.5rem;
  line-height: 1.1;
  font-weight: 800;
  margin-bottom: 1.5rem;
  letter-spacing: -0.03em;
  color: #fff;
}

.gradient-text {
  background: linear-gradient(135deg, #38BDF8 0%, #818CF8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: #94A3B8;
  line-height: 1.6;
  margin-bottom: 2.5rem;
  max-width: 580px;
}

.cta-group {
  display: flex;
  gap: 1rem;
  margin-bottom: 4rem;
}

.btn {
  padding: 0.875rem 1.75rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
}

.btn.primary {
  background: #38BDF8;
  color: #0F172A;
  border: none;
}

.btn.primary:hover {
  background: #7DD3FC;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(56, 189, 248, 0.3);
}

.btn.secondary {
  background: transparent;
  color: #E2E8F0;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.btn.secondary:hover {
  border-color: #38BDF8;
  color: #38BDF8;
  background: rgba(56, 189, 248, 0.05);
}

.tech-stack {
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  padding-top: 2rem;
}

.tech-stack span {
  display: block;
  font-size: 0.75rem;
  color: #64748B;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-weight: 600;
}

.logos {
  display: flex;
  gap: 2.5rem;
  opacity: 0.6;
}

.tech-logo {
  font-weight: 700;
  font-family: monospace;
  color: #94A3B8;
  font-size: 1.1rem;
}

/* Visual Content (Code Window) */
.visual-content {
  display: flex;
  justify-content: center;
  perspective: 1000px;
}

.code-window {
  background: #1E293B;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  overflow: hidden;
  width: 100%;
  max-width: 600px;
  transform: rotateY(-5deg) rotateX(2deg);
  transition: transform 0.4s ease;
}

.code-window:hover {
  transform: rotateY(0) rotateX(0);
}

.window-header {
  background: #0F172A;
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.dots {
  display: flex;
  gap: 6px;
  margin-right: 1rem;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

.red {
  background: #EF4444;
}

.yellow {
  background: #F59E0B;
}

.green {
  background: #10B981;
}

.filename {
  font-family: 'Fira Code', monospace;
  font-size: 0.8rem;
  color: #64748B;
}

.window-body {
  padding: 1.5rem;
  font-family: 'Fira Code', monospace;
  font-size: 0.95rem;
  line-height: 1.6;
  color: #E2E8F0;
  background: #1E293B;
}

/* Syntax Highlighting Simulation */
.keyword {
  color: #C084FC;
}

.entity {
  color: #F472B6;
}

.property {
  color: #38BDF8;
}

.type {
  color: #818CF8;
}

.string {
  color: #34D399;
}

.comment {
  color: #64748B;
  font-style: italic;
}

.function {
  color: #60A5FA;
}

.brace {
  color: #94A3B8;
}

.this {
  color: #F472B6;
}

@media (max-width: 1024px) {
  .navbar {
    padding: 1.5rem 2rem;
  }

  .hero-section {
    padding: 4rem 2rem;
    min-height: auto;
  }

  .content-wrapper {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }

  .hero-title {
    font-size: 3rem;
  }

  .hero-subtitle {
    margin: 0 auto 2.5rem;
  }

  .cta-group {
    justify-content: center;
  }

  .code-window {
    transform: none;
    margin: 0 auto;
  }

  .logos {
    justify-content: center;
  }

  .brand {
    justify-content: center;
  }
}
</style>
