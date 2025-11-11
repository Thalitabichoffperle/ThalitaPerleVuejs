<script setup>
// Exemplo de dados para as categorias
const categorias = [
  { nome: 'Conta Xbox', count: 7 },
  { nome: 'Anime', count: 7 },
  { nome: 'Corrida', count: 5 },
  { nome: 'Luta', count: 8 },
  { nome: 'Tiro', count: 3 },
  { nome: 'Outros', count: 8 },
  { nome: 'Promoções', count: 4 },
  { nome: 'RPG', count: null } // RPG não tem contagem na imagem, por isso null
];
</script>

<template>
  <aside class="app-sidebar">
    <h2 class="sidebar-title">CATEGORIAS</h2>
    <ul class="category-list">
      <li v-for="categoria in categorias" :key="categoria.nome">
        <a href="#">
          {{ categoria.nome }}
          <span v-if="categoria.count !== null">({{ categoria.count }})</span>
        </a>
      </li>
    </ul>
  </aside>
</template>

<style scoped>
.app-sidebar {
  width: 200px; /* Largura da barra lateral */
  padding-right: 20px;
}

.sidebar-title {
  font-size: 1.1em;
  color: #fff;
  margin-bottom: 15px;
  text-transform: uppercase;
}

.category-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.category-list li {
  margin-bottom: 10px;
}

.category-list a {
  color: #e0e0e0;
  text-decoration: none;
  font-size: 1em;
  transition: color 0.2s;
  display: block; /* Para que o padding e hover funcionem na área toda */
  padding: 5px 0;
}

.category-list a:hover {
  color: #8A2BE2; /* Roxo no hover */
}
</style>