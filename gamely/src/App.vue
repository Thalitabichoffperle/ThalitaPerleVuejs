<script setup>
import Header from './components/Header.vue'
import Sidebar from './components/Sidebar.vue'
import ProductList from './components/ProductList.vue' // Este será nosso componente que exibe a lista de produtos
</script>

<template>
  <div id="app">
    <Header />
    <div class="main-content-wrapper">
      <Sidebar />
      <ProductList />
    </div>
  </div>
</template>

<style>
/* Estilos Globais */
body {
  margin: 0;
  font-family: 'Arial', sans-serif;
  background-color: #000; /* Fundo preto */
  color: #E0E0E0; /* Texto claro */
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content-wrapper {
  display: flex;
  flex: 1; /* Ocupa o espaço restante */
  padding: 20px 40px; /* Adiciona um padding nas laterais e em cima/baixo */
  gap: 40px; /* Espaço entre a sidebar e o conteúdo principal */
}
</style>