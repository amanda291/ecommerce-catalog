<template>
  <div id="app" :class="pageClass">
    <div class="card">
      
      <div v-if="!isProductAvailable" class="product-unavailable">
        <div class="sad-face-icon">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
            <path d="M25,40 A20,20 0 0,0 35,50 M65,50 A20,20 0 0,0 75,40 M30,65 A30,20 0 0,0 70,65" fill="none" stroke="#DCDCDC" stroke-width="4" stroke-linecap="round"/>
          </svg>
        </div>
        <p>This product is unavailable to show</p>
        <button @click="fetchNextProduct">Next product</button>
      </div>

      <div v-else class="product-available">
        <div class="product-image">
          <img :src="product.image" alt="Product Image" />
        </div>
        <div class="product-details">
          <h1 class="title">{{ product.title }}</h1>
          <div class="sub-details">
            <span>{{ product.category }}</span>
            <div class="rating">
              <span>{{ product.rating.rate }}/5</span>
              <div class="rating-circles">
                <span 
                  v-for="circle in 5" 
                  :key="circle"
                  :class="['circle', { 'filled': circle <= Math.round(product.rating.rate) }]">
                </span>
              </div>
            </div>
          </div>
          <hr />
          <p class="description">{{ product.description }}</p>
          <hr />
          <h2 class="price">$ {{ product.price }}</h2>
          <div class="buttons">
            <button class="buy-now">Buy now</button>
            <button @click="fetchNextProduct" class="next-product">
              Next product
            </button>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

const product = ref(null);
const currentIndex = ref(1);
const isProductAvailable = ref(false);

const fetchNextProduct = async () => {
  if (currentIndex.value > 20) {
    currentIndex.value = 1;
  }
  try {
    const response = await fetch(`https://fakestoreapi.com/products/${currentIndex.value}`);
    const data = await response.json();
    if (data.category === "men's clothing" || data.category === "women's clothing") {
      product.value = data;
      isProductAvailable.value = true;
    } else {
      isProductAvailable.value = false;
    }
  } catch (error) {
    console.error("Error fetching product:", error);
    isProductAvailable.value = false;
  } finally {
    currentIndex.value++;
  }
};

const pageClass = computed(() => {
  if (!isProductAvailable.value || !product.value) {
    return 'page-unavailable';
  }
  return product.value.category === "men's clothing" ? 'page-men' : 'page-women';
});

onMounted(() => {
  fetchNextProduct();
});
</script>

<style>
/* DESAIN: Color Palette dari Figma */
:root {
  --navy-blue: #002772;
  --light-blue: #D6E6FF;
  --dark-magenta: #720060;
  --light-pink: #FDE2FF;
  --dark-grey: #3F3F3F;
  --medium-grey: #DCDCDC;
  --black: #1E1E1E;
  --white: #FFFFFF;
  --font-family: 'Inter', sans-serif;
}

/* --- Base & Reset Styles --- */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: var(--font-family); }
#app {
  min-height: 100vh;
  padding: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: background-color 0.4s ease;
}
.card {
  width: 100%;
  max-width: 1024px;
  background-color: var(--white);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  border-radius: 10px;
  min-height: 600px;
  display: flex;
  overflow: hidden;
}

/* --- Latar Belakang Solid --- */
.page-men {
  background-color: var(--light-blue);
}
.page-women {
  background-color: var(--light-pink);
}
.page-unavailable { background-color: var(--medium-grey); }

/* --- Style untuk Unavailable Product --- */
.product-unavailable {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
}
.sad-face-icon {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 300px;
  height: 300px;
  z-index: 1;
}
.product-unavailable p { z-index: 2; font-size: 20px; color: var(--black); }
.product-unavailable button {
  z-index: 2;
  margin-top: 20px;
  padding: 10px 60px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  border: 3px solid var(--black);
  background-color: var(--white);
  color: var(--black);
  border-radius: 4px;
}

/* --- Style untuk Available Product --- */
.product-available { display: flex; width: 100%; }
.product-image { width: 40%; padding: 40px; display: flex; align-items: center; justify-content: center; }
.product-image img { max-width: 100%; max-height: 100%; object-fit: contain; }
.product-details { width: 60%; padding: 40px; display: flex; flex-direction: column; text-align: left; }
.title { font-size: 28px; font-weight: 600; }
.sub-details { display: flex; justify-content: space-between; margin: 15px 0; color: var(--dark-grey); }
.rating { display: flex; align-items: center; gap: 10px; }
.rating-circles { display: flex; gap: 4px; }
.circle {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  border: 2px solid;
}
hr { border: 0; border-top: 1px solid var(--medium-grey); margin: 5px 0 20px; }
.description { font-size: 16px; line-height: 1.6; color: var(--dark-grey); flex-grow: 1; }
.price { font-size: 28px; font-weight: 700; }
.buttons { display: flex; gap: 20px; margin-top: 20px; }
.buttons button { width: 100%; padding: 12px; border-radius: 4px; font-size: 14px; font-weight: 600; cursor: pointer; }

/* --- Style spesifik untuk Men Section --- */
.page-men .title, .page-men .price { color: var(--navy-blue); }
.page-men .buy-now { background-color: var(--navy-blue); color: var(--white); border: 2px solid var(--navy-blue); }
.page-men .next-product { color: var(--navy-blue); border: 2px solid var(--navy-blue); background-color: var(--white); }
.page-men .circle { border-color: var(--navy-blue); }
.page-men .circle.filled { background-color: var(--navy-blue); }

/* --- Style spesifik untuk Women Section --- */
.page-women .title, .page-women .price { color: var(--dark-magenta); }
.page-women .buy-now { background-color: var(--dark-magenta); color: var(--white); border: 2px solid var(--dark-magenta); }
.page-women .next-product { color: var(--dark-magenta); border: 2px solid var(--dark-magenta); background-color: var(--white); }
.page-women .circle { border-color: var(--dark-magenta); }
.page-women .circle.filled { background-color: var(--dark-magenta); }
</style>