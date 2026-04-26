<template>
  <nav>
    <RouterLink to="/">Главная</RouterLink> |
    <RouterLink to="/about">О нас</RouterLink> |
    <RouterLink to="/contacts">Контакты</RouterLink>
  </nav>
  <main>
    <RouterView />
  </main>
</template>

<style scoped>
nav { padding: 1rem; background: #f5f5f5; margin-bottom: 1rem; }
nav a { margin-right: 1rem; text-decoration: none; color: #333; }
nav a.router-link-active { font-weight: bold; color: #42b883; }
main { padding: 1rem; }
</style>