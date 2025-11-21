<script setup>

import count from './component/count.vue';
import buttons from './component/buttons.vue';
import { ref } from 'vue';


const counter = ref(0);

const increment = ()=>counter.value++;
const decrement = ()=>counter.value--;
const reset = ()=>counter.value=0;


</script>

<template>
  <div class="body">
    <div class="card">
      <count :counter="counter"/>
      <buttons :increment="increment" :decrement="decrement" :reset="reset"/>
    </div>
  </div>
</template>

<style scoped>
  .body{
    width: 100%;
      min-height: 98vh;
        background-color: gray;
        display: flex;
        justify-content: center;
        align-items: center;
  }

  .card{
    width: 50%;
    border-radius: 15px;
    background-color: whitesmoke;
    min-height: 20vh;
    padding-bottom: 20px;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
  }

  h1{
    font-size: 50px;

  }

  .btn{
    width: 100%;
  display: flex;
  justify-content: space-around;
  }
  button, :deep(button){
    border: solid 1px black;
    border-radius: 15px;
    padding: 12px 50px;
    font-size: 30px;
  }

</style>