<template>
  <p>Enter name of shop:</p>
  <input type="text" v-model="nameShop" />
  <h2>{{ nameShop }}</h2>

  <h2>Products</h2>
  <div class="product-list">
    <ProductCard
      v-for="product in products"
      :key="product.id"
      :title="product.title"
      :price="product.price"
      :image="product.image"
      :id="product.id"
      @add-to-cart="calledAddToProduct"
      @remove-from-cart="calledRemovedFromCart"
    />
  </div>

  <h2>Products of Cart</h2>
  <div class="product-list">
    <ProductCard
      v-for="product in cartProducts"
      :key="product.id"
      :id="product.id"
      :title="product.title"
      :price="product.price"
      :image="product.image"
      @remove-from-cart="calledRemovedFromCart"
    />
  </div>
  <p>total items in cart is : {{ totalItems }}</p>
  <p>total price of carts is : {{ totalPrice }}</p>
</template>

<script setup lang="ts">
import { computed, ref, watch, onMounted } from 'vue'
import ProductCard from '../components/ProductCard.vue'

interface Product {
  title: string
  price: number
  image: string
  id: number
}


const nameShop = ref('')
const cartProducts = ref<Product[]>([])

const totalItems = computed(() => cartProducts.value.length)
const totalPrice = computed(() => {
  let sum = 0
  for (const product of cartProducts.value) {
    sum += product.price
  }
  return sum
})

const products = ref<Product[]>([])

onMounted(async () => {
  console.log('Component mounted')
  try {
    const res = await fetch('https://fakestoreapi.com/products')
    if (!res.ok) throw new Error('Failed to fetch products')
    const data = await res.json()
    products.value = data.slice(0, 5).map((p: any) => ({
      id: p.id,
      title: p.title,
      price: p.price,
      image: p.image
    }))
  } catch (err: any) {
    alert(err.message)
  }
})


function calledAddToProduct(product: Product) {
  const exist = cartProducts.value.some(p => p.id === product.id)
  if (!exist) {
    cartProducts.value.push(product)
  }
}

function calledRemovedFromCart(product: Product) {
  cartProducts.value = cartProducts.value.filter(p => p.id !== product.id)
}

watch(totalItems, (newValues, oldValues) => {
  console.log(`Cart items changed from ${oldValues} to ${newValues}`)
  if (newValues > oldValues) {
    console.log('added to cart')
  } else {
    console.log('removed from cart')
  }
})
</script>

<style scoped>
.product-list {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}
</style>
