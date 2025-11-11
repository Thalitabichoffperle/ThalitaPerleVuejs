<script setup>
import { ref } from 'vue'
import ProductCard from './ProductCard.vue'

// Os dados dos seus 4 produtos originais, com as novas informações adicionadas
const produtos = ref([
  {
    id: 1,
    titulo: 'Battlefield 6',
    categoria: 'Conta Xbox', // <-- Adicionado
    precoAtual: 'R$34,90',
    precoAntigo: 'R$59,90', // <-- Adicionado (exemplo)
    imagem: '/src/assets/bf6.jpg', 
    rating: 4 // <-- Adicionado (exemplo)
  },
  {
    id: 2,
    titulo: 'Minecraft: Java & Bedrock Edition',
    categoria: 'PC', // <-- Adicionado (exemplo)
    precoAtual: 'R$120,90',
    precoAntigo: 'R$150,00', // <-- Adicionado (exemplo)
    imagem: '/src/assets/minecraft.jpg',
    rating: 5 // <-- Adicionado (exemplo)
  },
  {
    id: 3,
    titulo: 'Battlefield 6 Edição Phantom',
    categoria: 'Conta Xbox', // <-- Adicionado
    precoAtual: 'R$48,90',
    precoAntigo: 'R$89,90', // <-- Adicionado (exemplo)
    imagem: '/src/assets/bf6-phantom.jpg',
    rating: 3 // <-- Adicionado (exemplo)
  },
  {
    id: 4,
    titulo: 'Edição Standard do EA SPORTS FC™ 26',
    categoria: 'Conta Origin', // <-- Adicionado (exemplo)
    precoAtual: 'R$250,90',
    precoAntigo: 'R$299,00', // <-- Adicionado (exemplo)
    imagem: '/src/assets/fc26.jpg',
    rating: 5 // <-- Adicionado (exemplo)
  }
]);
</script>

<template>
  <main class="product-list-container">
    <div class="breadcrumb">
      Página inicial > Loja
    </div>
    <h2 class="section-title">
  <span class="title-text-wrapper">Loja - Xbox</span> 
  <img src="/src/assets/xbox-logo.png" alt="Xbox Logo" class="xbox-logo" />
</h2>
    
    <div class="product-grid">
      <ProductCard
        v-for="produto in produtos"
        :key="produto.id"
        :titulo="produto.titulo"
        :imagem="produto.imagem"
        :categoria="produto.categoria"     
        :precoAtual="produto.precoAtual" 
        :precoAntigo="produto.precoAntigo"
        :rating="produto.rating"
      />
    </div>
  </main>
</template>

<style scoped>
.product-list-container {
  flex-grow: 1; 
}

.breadcrumb {
  font-size: 0.9em;
  color: #aaa;
  margin-bottom: 20px;
}

.section-title {
  font-size: 1.5em;
  color: #fff;
  margin-bottom: 25px;
  display: flex;
  align-items: center;
  gap: 10px;
}

/* --- ADICIONE ESTAS DUAS NOVAS REGRAS CSS --- */
.title-text-wrapper {
  position: relative; /* Necessário para posicionar a linha */
  padding-bottom: 8px; /* Espaço entre o texto e a linha */
}

.title-text-wrapper::after {
  content: ''; /* Obrigatório para pseudo-elementos */
  position: absolute;
  bottom: 0; /* Posiciona a linha na parte de baixo */
  left: 0; /* Posiciona a linha na esquerda */
  width: 100%; /* A linha terá 100% da largura do texto */
  height: 3px; /* Grossura da linha */
  background-color: #8A2BE2; /* A cor roxa */
  border-radius: 2px; /* Deixa as bordas da linha suavemente arredondadas */
}
/* --- FIM DA ADIÇÃO --- */


.xbox-logo {
  width: 25px;
  height: auto;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); 
  gap: 25px; 
}
</style>