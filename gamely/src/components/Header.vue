<script setup>
import { ref } from 'vue'

// 1. Cria uma variável reativa para controlar o estado do menu
const isMenuOpen = ref(false)
</script>

<template>
  <header class="app-header">
    <div class="logo">GAME<span class="logo-ly">LY</span></div>
    
    <nav class="main-nav">
      
      <div class="nav-item" @click="isMenuOpen = !isMenuOpen">
        Menu 
        <span class="arrow-down" :class="{ 'rotated': isMenuOpen }"></span>
      </div>
      
      <div v-if="isMenuOpen" class="dropdown-menu">
        <a href="#" class="dropdown-item">Loja</a>
        <a href="#" class="dropdown-item">Ajuda</a>
      </div>

    </nav>
    
    <div class="search-bar">
      <input type="text" placeholder="pesquisar" />
      <button class="search-button"></button>
    </div>
    <div class="cart-icon"></div>
  </header>
</template>

<style scoped>
.app-header {
  background-color: #0d0d0d;
  padding: 15px 40px;
  display: flex;
  align-items: center;
  gap: 30px;
  border-bottom: 1px solid #222;
}

.logo {
  font-weight: bold;
  font-size: 1.8em;
  color: #fff;
  letter-spacing: 1px;
}

.logo-ly {
  color: #8A2BE2; /* Roxo */
}

/* --- ESTILOS NOVOS E MODIFICADOS PARA O MENU --- */

/* 1. Precisamos de 'position: relative' para ancorar o dropdown */
.main-nav {
  position: relative; 
}

.main-nav .nav-item {
  color: #e0e0e0;
  text-decoration: none;
  font-size: 1.1em;
  display: flex;
  align-items: center;
  cursor: pointer; /* Mãozinha ao passar o mouse */
  user-select: none; /* Impede de selecionar o texto "Menu" */
}

.arrow-down {
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 5px solid #e0e0e0;
  margin-left: 8px;
  transition: transform 0.2s ease; /* Adiciona animação na seta */
}

/* 2. Gira a seta 180 graus quando o menu está aberto */
.arrow-down.rotated {
  transform: rotate(180deg);
}

/* 3. Estilo do container do dropdown */
.dropdown-menu {
  position: absolute;
  top: 120%; /* Posição logo abaixo do botão "Menu" */
  left: 0;
  background-color: #1a1a1a;
  border: 1px solid #333;
  border-radius: 5px;
  padding: 5px;
  min-width: 150px;
  z-index: 100; /* Garante que o menu fique por cima de tudo */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
}

/* 4. Estilo dos links "Loja" e "Ajuda" */
.dropdown-item {
  display: block;
  color: #e0e0e0;
  text-decoration: none;
  padding: 10px 15px;
  border-radius: 4px;
  transition: background-color 0.2s ease;
}

/* 5. Efeito hover roxo nos itens */
.dropdown-item:hover {
  background-color: #8A2BE2;
  color: #fff;
}

/* --- FIM DOS ESTILOS DO MENU --- */


.search-bar {
  flex-grow: 1; 
  display: flex;
  background-color: #000;
  border-radius: 5px;
  overflow: hidden;
  max-width: 500px;
  border: 1px solid #333;
}

.search-bar input {
  flex-grow: 1;
  border: none;
  padding: 10px 15px;
  background-color: transparent;
  color: #e0e0e0;
  font-size: 1em;
  outline: none;
}

.search-bar input::placeholder {
  color: #888;
}

.search-button {
  background-color: #8A2BE2;
  border: none;
  padding: 10px 15px;
  cursor: pointer;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="%23fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-search"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>');
  background-repeat: no-repeat;
  background-position: center;
  width: 45px;
}

.cart-icon {
  width: 24px;
  height: 24px;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="%23fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-shopping-bag"><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"></path><line x1="3" y1="6" x2="21" y2="6"></line><path d="M16 10a4 4 0 0 1-8 0"></path></svg>');
  background-repeat: no-repeat;
  background-position: center;
  margin-left: 20px;
  cursor: pointer;
}
</style>