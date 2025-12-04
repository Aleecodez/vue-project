<template>
  <section class="hero" id="home">
    
    <div class="hero-content">
      <h1>We provide efficacious Multi Channel Payment Services</h1>
      <p>
        Suited for Governments, online merchants, small businesses and
        others currently inadequately serviced by traditional payment mechanisms.
      </p>
      <div class="button-group">
        <BaseButton text="More About Us" href="#about" />
        <BaseButton text="Contact Us" href="#contact" variant="outline" />
      </div>
    </div>

    <div class="curve-separator">
      <img src="@/assets/images/thin-curve-line.png" alt="Decorative curve">
    </div>

    <div class="hero-image">
      <img src="@/assets/images/Mask Group.png" alt="Man at laptop">
    </div>
  </section>
</template>

<script>
import BaseButton from './BaseButton.vue';

export default {
  name: 'HeroSection',
  components: {
    BaseButton
  }
}
</script>

<style scoped>
.hero {
 
  background-color: #eaf6ff; 
 
  border-radius: 30px; 
  overflow: hidden; 

  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: auto;
  min-height: 80vh;
  position: relative; 
}

.hero-content {
  flex: 1; 
  max-width: 600px;
  padding-right: 20px;
  padding-left: 60px;
}


.curve-separator {
  
  position: absolute;
  top: 0;
  bottom: 0;
   z-index: 1;
   left: 58%;
  transform: translateX(-50%);
  display: flex;
  align-items: center; 
 
}



.curve-separator img {
  height: 100%; 
  width: auto;
  object-fit: contain;
}


.hero-image {
  flex: 1;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  z-index: 2;
  

}

.hero-image img {
  max-width: 100%;
  height: auto;
  object-fit: contain;
  
}

h1 {
  font-family: 'Inter', sans-serif;
  font-size: 48px; 
  color: #201f1f;
  line-height: 1.2;
}

p {
  font-size: 16px;
  color: #555;
  margin-top: 20px;
  line-height: 1.6;
}

.button-group {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}


@media (max-width: 768px) {
  .hero {
    flex-direction: column-reverse; 
    padding: 40px 20px;
    text-align: center;
  }
 

 .hero-image{
  display:none;
 }

  .hero-content {
    padding-left: 0;
    padding-right: 0;
    margin-top: 30px;
  }
  
  

  .button-group {
    justify-content: center;
  }

  
  .curve-separator {
    display: none; 
  }
}
</style>