<template>
    <footer>
      <p>&copy; May 2024 My Personal Website</p>
    </footer>
  </template>
  
  <script>
  export default {
    name: 'FooterMain',
  };
  </script>
  
  <style scoped>
  footer {
    text-align: center;
    background: var(--color-bg-elevated);
    color: var(--color-text-muted);
    padding: 18px;
    border-top: 1px solid var(--color-border);
  }

  p {
    margin: 0;
  }
  </style>
  