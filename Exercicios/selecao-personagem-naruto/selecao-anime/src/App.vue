<template>

  
  <fundo_anime></fundo_anime>
  
  
  <div class="layout">
    <div v-for="personagem in dados" :key="personagem.id">
      <button
        @click="idSelecionado = personagem.id" 
        :class="{ ativo: idSelecionado === personagem.id}"
        >
        <img class="selecao_persona" :src="personagem.listImage"/>
        
      </button>
    </div>

  </div>
    <div class="layout-gif" v-if="itemAtual">
      
      <div class="name-persona">{{ itemAtual.name }}</div>
      <img class="gif" :src="itemAtual.detailImage" :alt="itemAtual.name">
      <button class="selecionar" v-show="selecionado === false" v-on:click="selecionado = true">Selecionar</button>
      
    </div>
    


</template>

<script>
import fundo_anime from './components/fundo_anime.vue';
import personagens from './assets/personagens.json'


export default {
  name: 'App',
  components: {
    fundo_anime
  },
  data(){
    return  {
      dados: personagens,
      idSelecionado: null,
      selecionado: false
    }
  },
  computed: {
    itemAtual(){
      return this.dados.find(personagem => personagem.id === this.idSelecionado)
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.selecionar{
  width: 90px;
  height: 30px;
  background-color: yellow;
  margin-left: 100px;
  font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;

}

.gif{
  width: 200px;
  height: 200px;
  margin-left: 50px;
}

.name-persona{
  width: auto;
  height: auto;
  transform: translateX(-460px);
  font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
  color: yellow;
  
}

.layout-gif{
  margin-left: 50px;
  flex-direction: column;
  display: flex;
  gap: 30px;
}

.layout{
  margin: auto;
  display: flex;
  flex-wrap: wrap;
  height: 20px;
  width: 460px;
  gap: 5px;
  align-items: center;
  justify-content: center;
}

.selecao_persona{
  width: 90px;
  height: 100px;
  transform: translateX(-3px);

}

button{
  width: 90px;
  height: 90px;
  background-color: inherit;

}

body{
  background-image: url("./assets/background-naruto.jpeg");
  background-size: cover;
  background-repeat: no-repeat;
  background-position-y: -70px;
}
div{
  font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;

}

</style>
