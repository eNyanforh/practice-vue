<template>
  <h1>{{nameUser}}</h1>
  <p>Clothes Type: {{ clothes.type }}</p>
  <p>Clothes Size: {{ clothes.size }}</p>
  <h4>Available Stock: {{ clothes.availableStock() }}</h4>
  <p v-if="clothes.availableStock() > 0">In stock</p>
  <p v-else>Not Available</p>
  <div>Our top buyers</div>
  <div class="buyers-list">
  <p class="buyers" v-for ="buyer in clothes.buyers" :key="buyer">{{ buyer }}</p>
  </div>
   <a :href="clothes.link" target="_blank">Visit our website</a>
   
   <button v-on:click="toggleStatus">Buy one</button>
  </template>

  <style scoped>
  h1 {
    color: #42b983;
  }
  .buyers-list {
    font-weight: bold;
    display:flex;
    gap: 10px;
  }
  </style>

  <script setup>
  import { ref } from 'vue';
      const nameUser = ref("John Doe");
      const clothes = ref({
        type: 'T Shirt',
        size: 'M',
        stock: 15,
        sold:5,
        availableStock () {
          return clothes.value.stock - clothes.value.sold;
        },
        buyers :['Alice', 'Bob', 'Charlie'],
        link: 'https://alibaba.com'
      });
      const toggleStatus =() => {
        if (clothes.value.availableStock() > 0){
        clothes.value.stock--;
      }
    }
   
  </script>