<template>
  <section class="our-products">
    <div class="products-container">
      
      <div class="products-text">
        <h2>Our Products</h2>
        <div class="heading-line"></div>
        <p>
          Backed by an innovative approach, our platform is built on best-of-breed 
          technologies and industry-leading infrastructure providers that creates 
          smooth managed user experiences.
        </p>
      </div>

      <div class="products-cards" ref="cardsContainer">
        
        <div 
          v-for="product in products" 
          :key="product.id" 
          class="product-card"
        >
          <img :src="product.logo" :alt="product.name" class="card-logo" />
          <p>{{ product.description }}</p>
          <a :href="product.link" class="visit-link">Visit</a>
        </div>

      </div>

    </div>

    <div class="nav-arrows">
      <button class="arrow-btn left-arrow" @click="scrollLeft">←</button>
      <button class="arrow-btn right-arrow" @click="scrollRight">→</button>
    </div>

  </section>
</template>


<script>
import zainpayLogo from '@/assets/images/zainpay.png';
import zainmfbLogo from '@/assets/images/zainMFB logo-1.svg';

export default {
  name: 'OurProductsSection',
  data() {
    return {
      
      products: [
        {
          id: 1,
          logo: zainpayLogo,
          name: 'Zainpay',
          description: "Zainpay is a secure and flexible payment solution for modern businesses. Streamline your transactions today.",
          link: '#'
        },
        {
          id: 2,
          logo: zainmfbLogo,
          name: 'ZainMFB',
          description: "Zain Microfinance Bank provides accessible financial services to help small businesses grow and thrive.",
          link: '#'
        },
        
        {
          id: 3,
          logo: zainpayLogo, 
          name: 'LogicGate',
          description: "An advanced API gateway ensuring your multiple payment channels.",
          link: '#'
        },
        {
          id: 4,
          logo: zainmfbLogo, 
          name: 'FutureWallet',
          description: "An advanced payment gateway............",
          link: '#'
        }
      ]
    }
  },
  methods: {
    scrollLeft() {
      
      const container = this.$refs.cardsContainer;
      
      container.scrollBy({ left: -350, behavior: 'smooth' });
    },
    scrollRight() {
      const container = this.$refs.cardsContainer;
      
      container.scrollBy({ left: 350, behavior: 'smooth' });
    }
  }
}
</script>
<style scoped>
.our-products {
  
  background: linear-gradient(135deg, #0099cc 0%, #1a237e 100%);
  color: white;
  padding: 80px 10%;
  position: relative; 
}

.products-container {
  display: flex;
  gap: 60px; 
  align-items: center;
}

.products-text {
  flex: 1;
  max-width: 450px;
}

h2 {
  font-size: 36px;
  margin-bottom: 15px;
}

.heading-line {
  width: 50px;
  height: 3px;
  background-color: white;
  margin-bottom: 30px;
}

.products-text p {
  font-size: 16px;
  line-height: 1.6;
  opacity: 0.9; 
}


.products-cards {
  flex: 1.5;
  display: flex;
  gap: 30px;
  
  overflow-x: auto; 
 
  scroll-behavior: smooth;
 
  scrollbar-width: none; 
  -ms-overflow-style: none;  
  padding: 20px 5px;
}

.product-card {
 background-color: white;
  color: #333;
  padding: 40px 30px;
  border-radius: 15px;
  
  min-width: 280px; 
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.card-logo {
  height: 40px; 
  margin-bottom: 25px;
  display: block;
}

.product-card p {
  font-size: 14px;
  line-height: 1.6;
  color: #666;
  margin-bottom: 30px;
}

.visit-link {
  color: #1a237e; 
  text-decoration: none;
  font-weight: 700;
  font-size: 16px;
}


.nav-arrows {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 60px;
}

.arrow-btn {
  width: 50px;
  height: 50px;
  border: 2px solid rgba(255, 255, 255, 0.5); 
  border-radius: 50%;
  background: transparent;
  color: white;
  font-size: 24px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  padding-bottom: 5px; 
}

.arrow-btn:hover {
  background-color: white;
  color: #1a237e;
  border-color: white;
}
</style>