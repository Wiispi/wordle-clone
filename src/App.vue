<script setup>
import MainGame from './components/MainGame.vue';
import Keyboard from './components/Keyboard.vue'
import list from './data/wordle-La.txt?raw'


import { ref } from 'vue'

const results = ref([])

const gameOverWin = () => {
  document.getElementById('win').style.opacity= '1'
  
    while(results.value.length < 6){
      results.value.push('game over')
    }
}

const gameOverLose = () => {
  document.getElementById('lose').style.opacity= '1'
}


const getResult = (value) => {
  if (value != true && results.value.length == 5) {
    gameOverLose()
    results.value.push(1)
  } else if(value != true) {
    results.value.push(1)
  } else {
    results.value.push(1)
    gameOverWin()
  }
}


//Gets a random word
const getRandomWord = () => {

    const array = list.split("\n")


    try {
      const number = Math.floor(Math.random() * array.length)
      return(array[number])
    } catch(err) {
      console.log(err)
    }


}

const word = getRandomWord()

const displayedWord = word.toUpperCase()

</script>

<template>

  <div>
    <p class="topElement" id="win">You won 🎉</p>
    <p class="topElement" id="noElement">not in word list!</p>
    <p class="topElement" id="lose">Game over! Correct word: {{ displayedWord }}</p>
  </div>

  <!--<InsertWord/> -->

  <!--
  <div v-for="n in 5" :key="n + 1">
    <MainGame @result="getResult" :readOnly="results.length !== n"/>
  </div>
  -->

  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 0"/>
  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 1"/>
  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 2"/>
  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 3"/>
  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 4"/>
  <MainGame @result="getResult" :desiredWord="word" :readOnly="results.length !== 5"/>
  <Keyboard/>
</template>

<style scoped>


.topElement {
  font-size: 1.2rem;
  display: flex;
  justify-content: center;
  background-color: #383838;
  border-radius: 10px;

  opacity: 0;
  transition: 0.5s ease-in-out;
}

</style>
