<template>
  <HeaderMain />
  <div id="app">
    <nav class="site-navigation" aria-label="Primary navigation">
      <router-link to="/">Home</router-link>
      <router-link to="/project">Projects</router-link>
      <router-link to="/tech">Tech Blog</router-link>
      <router-link to="/publication">Publications and Awards</router-link>
      <router-link to="/photo">Photo</router-link>
    </nav>
    <router-view />
  </div>
  <FooterMain />
</template>

<script>
import HeaderMain from '@/components/HeaderMain.vue';
import FooterMain from '@/components/FooterMain.vue';

export default {
  name: 'App',
  components: {
    HeaderMain,
    FooterMain
  },
};
</script>

<style>
:root {
  --color-bg: #0b1120;
  --color-bg-elevated: #111827;
  --color-surface: #172033;
  --color-surface-hover: #1e293b;
  --color-border: #334155;
  --color-text: #f8fafc;
  --color-text-muted: #94a3b8;
  --color-accent: #2dd4bf;
  --color-accent-soft: rgba(45, 212, 191, 0.14);
  --shadow-card: 0 12px 30px rgba(2, 6, 23, 0.28);
}

* {
  box-sizing: border-box;
}

html {
  background: var(--color-bg);
}

body {
  margin: 0;
  min-width: 320px;
  background: var(--color-bg);
  color: var(--color-text);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

#app {
  min-height: 100vh;
  background: var(--color-bg);
}

.site-navigation {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 6px;
  padding: 12px 20px;
  background: var(--color-bg-elevated);
  border-bottom: 1px solid var(--color-border);
}

.site-navigation a {
  padding: 9px 14px;
  border-radius: 6px;
  color: var(--color-text-muted);
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.site-navigation a:hover,
.site-navigation a:focus-visible,
.site-navigation a.router-link-exact-active {
  background: var(--color-accent-soft);
  color: var(--color-accent);
}

.site-navigation a:focus-visible,
button:focus-visible,
a:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 3px;
}

@media (max-width: 768px) {
  .site-navigation {
    justify-content: flex-start;
    overflow-x: auto;
    flex-wrap: nowrap;
  }

  .site-navigation a {
    white-space: nowrap;
  }
}
</style>