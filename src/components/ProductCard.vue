<template>
  <div style="background-color: azure ; width: 200px;margin: 10px" class="product-style">
    <img :src="image" :alt="title" width="200px" height="200px" >
    <h2>{{ title }}</h2>
    <p>${{ price }}</p>
    <button @click="addToCart"> Add to Cart </button>
    <button @click="removedFromCart">Remove from Cart</button>
  </div>
</template>

<script setup lang="ts">
import { defineProps , defineEmits } from 'vue'

const props = defineProps<{
  title: string
  price: number
  image: string
  id:number
}>()

const emit = defineEmits<{
  (e:'add-to-cart',product:{title:string , price:number , id:number, image:string}):void ,
  (e:'remove-from-cart',product:{title:string , price:numbe , id:number , image:string }):void ,
}>()

function addToCart() {
  emit('add-to-cart',{title:props.title , price:props.price , id:props.id , image:props.image})
}

function removedFromCart() {
  emit('remove-from-cart',{title:props.title,price:props.price , id:props.id , image:props.image})
}
</script>

<style scoped>

.product-style{
  justify-content: center;
  padding: 20px;
}


</style>
