<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

const produtos = ref([])
const novo_produto = reactive({
  nome: "",
  preco: 0,
})

const buscarProduto = async () => {
  const response = await axios.get('/produtos')
  produtos.value = response.data
}

const adicionarProduto = async () => {
  await axios.post("/produtos/", novo_produto)
  novo_produto.nome = ''
  novo_produto.preco = 0
}
</script>

<template>
  <h1>Listagem de produtos</h1>
  <ul>
    <form>
      <input v-model = "novo_produto.nome" placeholder = "Nome do Produto" />
      <input v-model = "novo_produto.preco" type = "number" placeholder = "Preço do Produto" />
      <button type = "button" @click = "adicionarProduto">Adicionar Produtos</button>
    </form>
    <li v-for="produto in produtos" :key="produto.id">
      {{ produto.nome }}
    </li>
  </ul>
  <button @click="buscarProduto">Buscar</button>
</template>

<style scoped></style>
