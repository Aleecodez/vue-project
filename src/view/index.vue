<template>
  <div id="app">
    <TheHeader />
    <main>
      <HeroSection />
      <AboutUsSection />
      <OurServicesSection />
      <OurProductsSection />
      <ContactUsSection />    </main>
    <TheFooter />  </div>
</template>

<script>
import TheHeader from '../components/TheHeader.vue';
import HeroSection from '../components/heroSection.vue';
import AboutUsSection from '../components/aboutussection.vue'; 
import OurServicesSection from '../components/OurServicesSection.vue';
import OurProductsSection from '../components/OurProductsSection.vue';
import ContactUsSection from '../components/ContactUsSection.vue';
import TheFooter from '../components/TheFooter.vue';


export default {
  name: 'App',
  components: {
    TheHeader,
    HeroSection,
    AboutUsSection,
    OurServicesSection,
    OurProductsSection,
    ContactUsSection,
    TheFooter
    
  }
}
</script>

<style>
html {
  scroll-behavior: smooth; 
}
body {
  font-family: 'Arial', sans-serif;
  margin: 0;
  box-sizing: border-box;
}
</style>