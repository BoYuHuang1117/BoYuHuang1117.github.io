<template>
  <header>
    <h1>Hi there! My name is Michael. I am a software engineer</h1>
  </header>
</template>

<script>
export default {
  name: 'HeaderMain',
};
</script>

<style scoped>
header {
  text-align: center;
  background: var(--color-bg-elevated);
  color: var(--color-text);
  padding: 24px 20px 18px;
  border-bottom: 1px solid var(--color-border);
}

h1 {
  margin: 0;
  font-size: clamp(1.45rem, 3vw, 2.2rem);
  letter-spacing: -0.02em;
}
</style>