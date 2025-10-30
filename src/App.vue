<template>
  <div id="app" :class="pageClass">
    <div class="card">
      
      <div v-if="isLoading" class="loader-container">
        <div class="loader"></div>
        <p>Loading product...</p>
      </div>

      <div v-else-if="!isProductAvailable" class="product-unavailable">
        <div class="sad-face">
          <div class="eyes"></div>
          <div class="mouth"></div>
        </div> 
        
        <div class="unavailable-content">
            <p>This product is unavailable to show</p>
            <button @click="fetchNextProduct" class="next-product-unavailable">Next product</button>
        </div>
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
                  :class="['circle', { filled: circle <= Math.round(product.rating.rate) }]"
                ></span>
              </div>
            </div>
          </div>
          
          <hr /> 
          
          <p class="description">{{ product.description }}</p>
          
          <hr v-if="product.category === 'men\'s clothing'" /> 
          
          <h2 class="price">$ {{ product.price }}</h2>
          <div class="buttons">
            <button class="buy-now">Buy now</button>
            <button @click="fetchNextProduct" class="next-product">Next product</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";

const product = ref(null);
const currentIndex = ref(1);
const isProductAvailable = ref(false);
const isLoading = ref(false);

const fetchNextProduct = async () => {
  if (currentIndex.value > 20) currentIndex.value = 1;

  isLoading.value = true;
  product.value = null; 
  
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
    isLoading.value = false;
  }
};

const pageClass = computed(() => {
  if (isLoading.value) return ""; 
  if (!isProductAvailable.value) return "page-unavailable";
  
  return product.value.category === "men's clothing" ? "page-men" : "page-women";
});

onMounted(() => fetchNextProduct());
</script>

<style>
:root {
  --navy-blue: #002772;
  --light-blue: #d6e6ff;
  --dark-magenta: #720060;
  --light-pink: #fde2ff;
  --medium-grey: #dcdcdc;
  --dark-grey: #3f3f3f;
  --white: #ffffff;
  --black: #1e1e1e;
  --font-family: "Inter", sans-serif;
}

body {
  margin: 0;
  font-family: var(--font-family);
  background-color: var(--black);
}

#app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: background-color 0.4s ease;
  position: relative;
  width: 100%;
}

/* === PAGE THEMES === */
.page-men, .page-women, .page-unavailable {
  padding: 0; 
  width: 100%; 
  min-height: 100vh;
  display: flex; 
  justify-content: center;
  align-items: center;
}

.page-men {
  background: linear-gradient(to bottom, var(--light-blue) 50%, var(--white) 50%);
}
.page-women {
  background: linear-gradient(to bottom, var(--light-pink) 50%, var(--white) 50%);
}
.page-unavailable {
  background: linear-gradient(to bottom, var(--medium-grey) 50%, var(--white) 50%);
}

/* === CARD === */
.card {
  position: relative;
  background: var(--white);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); 
  border-radius: 10px;
  overflow: hidden;
  width: 90%; 
  max-width: 900px;
  min-height: 480px; 
  display: flex;
  justify-content: center;
  align-items: flex-start; 
  padding: 40px 70px; 
  z-index: 2;
  margin: auto;
}

.product-available {
  display: flex;
  flex-direction: row;
  width: 100%;
}

/* === PRODUCT DETAILS === */
.product-image {
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.product-image img {
  width: 100%; 
  object-fit: contain;
}

.product-details {
  display: flex;
  flex-direction: column;
}

.title {
  font-size: 26px; 
  font-weight: 700;
  margin-bottom: 6px;
}

.sub-details {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: var(--dark-grey);
  margin-bottom: 12px;
}

.rating {
  display: flex;
  gap: 8px;
  align-items: center;
}

.rating-circles {
  display: flex;
  gap: 3px;
}

.circle {
  width: 10px; 
  height: 10px; 
  border-radius: 50%;
  border: 1.5px solid currentColor;
}
.circle.filled {
  background-color: currentColor;
}

hr {
  border: none;
  border-top: 1px solid var(--medium-grey);
  margin: 18px 0;
}

.description {
  font-size: 15px; 
  line-height: 1.55; 
  color: var(--dark-grey);
}

.price {
  font-size: 28px; 
  font-weight: 700;
}

.buttons {
  display: flex;
  gap: 12px;
}

.buttons button {
  flex: 1;
  padding: 12px 0;
  border-radius: 4px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 16px;
}

/* === MEN THEME === */
.page-men .product-available { gap: 70px; }
.page-men .product-image { width: 30%; }
.page-men .product-details { width: 70%; }
.page-men .description { margin-bottom: 30px; }
.page-men .price { margin-bottom: 40px; }

.page-men .title, .page-men .price { color: var(--navy-blue); }
.page-men .buy-now {
  background-color: var(--navy-blue);
  color: var(--white);
  border: none;
}
.page-men .next-product {
  border: 1px solid var(--navy-blue);
  color: var(--navy-blue);
  background: var(--white);
}
.page-men .circle, .page-men .circle.filled { border-color: var(--navy-blue); }

/* === WOMEN THEME === */
.page-women .product-available { gap: 50px; }
.page-women .product-image { width: 40%; }
.page-women .product-image img { max-height: 380px; max-width: none; }
.page-women .product-details { width: 60%; }
.page-women .description { margin-bottom: 8px; }
.page-women .price { margin-bottom: 12px; }
.page-women .product-details hr:last-of-type { display: none; }

.page-women .title, .page-women .price { color: var(--dark-magenta); }
.page-women .buy-now {
  background-color: var(--dark-magenta);
  color: var(--white);
  border: none;
}
.page-women .next-product {
  border: 1px solid var(--dark-magenta);
  color: var(--dark-magenta);
  background: var(--white);
}
.page-women .circle, .page-women .circle.filled { border-color: var(--dark-magenta); }

/* === UNAVAILABLE PAGE === */
.page-unavailable .card {
  max-width: 600px;
  min-height: 550px; 
  padding: 0; 
  align-items: center;
}

.product-unavailable {
  text-align: center;
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.sad-face {
  position: absolute;
  top: 30%;
  left: 50%;
  transform: translate(-50%, -20%);
  opacity: 0.07;
  width: 80%;
  max-width: 700px;
  height: 300px;
}

.sad-face .eyes {
  position: relative;
}

.sad-face .eyes::before,
.sad-face .eyes::after {
  content: "";
  position: absolute;
  width: 60px;
  height: 60px;
  background-color: var(--black);
  border-radius: 50%;
  top: 0;
}

.sad-face .eyes::before { left: 30%; }
.sad-face .eyes::after { right: 30%; }

.sad-face .mouth {
  position: absolute;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%) rotate(180deg);
  width: 80%;
  height: 150px;
  border: 20px solid var(--black);
  border-color: var(--black) transparent transparent transparent;
  border-radius: 50%/100px 100px 0 0;
}

.unavailable-content {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.product-unavailable p {
  color: var(--black);
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 15px;
}

.next-product-unavailable {
  padding: 12px 30px;
  font-weight: 600;
  border: 2px solid var(--black);
  background-color: var(--white);
  color: var(--black);
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.next-product-unavailable:hover {
  background-color: var(--medium-grey);
}

/* === LOADER === */
.loader-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  min-height: 480px; 
  justify-content: center;
}
.loader {
  border: 5px solid #f3f3f3;
  border-top: 5px solid var(--navy-blue);
  border-radius: 50%;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
}
@keyframes spin {
  0% { transform: rotate(0); }
  100% { transform: rotate(360deg); }
}
</style>
