<script setup>
// Define as props que este componente espera receber
defineProps({
  titulo: String,
  categoria: String,    
  precoAtual: String,  
  precoAntigo: String, 
  imagem: String,
  rating: Number        
})
</script>

<template>
  <div class="product-card">
    <img :src="imagem" :alt="titulo" class="product-image" />
    
    <div class="product-info">
      <span class="product-category">{{ categoria }}</span>
      <h3 class="product-title">{{ titulo }}</h3>
      
      <div class="product-pricing">
        <span class="product-price-current">{{ precoAtual }}</span>
        <span class="product-price-old" v-if="precoAntigo">{{ precoAntigo }}</span>
      </div>
      
      <div class="product-rating">
        <span v-for="n in rating" :key="'filled-' + n" class="star filled">&#9733;</span>
        <span v-for="n in (5 - rating)" :key="'empty-' + n" class="star empty">&#9734;</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-card {
  background-color: #1a1a1a;
  border-radius: 8px;
  overflow: hidden;
  color: #e0e0e0;
  display: flex;
  flex-direction: column;
  transition: transform 0.2s ease-in-out;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-image {
  width: 100%;
  height: 350px;
  object-fit: cover;
}

.product-info {
  padding: 15px;
  /* Garante que o conteúdo de texto comece mais em cima e que o fundo escuro ocupe todo o espaço */
  display: flex;
  flex-direction: column;
  justify-content: space-between; /* Ajusta o espaçamento interno */
  flex-grow: 1; /* Permite que o info cresça e ocupe o espaço */
}

.product-category {
  font-size: 0.8em;
  color: #aaa;
  display: block;
  margin-bottom: 5px;
}

.product-title {
  font-size: 1.1em;
  margin: 0 0 8px 0;
  line-height: 1.3em;
  color: #fff;
  min-height: 2.6em; /* Garante altura mínima para 2 linhas */
}

.product-pricing {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-bottom: 8px;
}

.product-price-current {
  font-size: 1.1em;
  font-weight: bold;
  color: #fff;
}

.product-price-old {
  font-size: 0.9em;
  color: #888;
  text-decoration: line-through;
}

.product-rating {
  display: flex;
  gap: 2px;
  margin-top: auto; /* Empurra as estrelas para o final do card-info */
}

.star.filled {
  color: #FFC107; /* Amarelo/Dourado para estrelas preenchidas */
  font-size: 1.1em;
}

.star.empty {
  color: #555; /* Cinza para estrelas vazias */
  font-size: 1.1em;
}
</style>