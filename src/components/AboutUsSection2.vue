<template>
  <div id="app">
    <TheHeader />
    <main>
      <HeroSection />
      <AboutUsSection />
      </main>
    </div>
</template>

<script>
import TheHeader from './components/TheHeader.vue';
import HeroSection from './components/heroSection.vue';
import AboutUsSection from './components/aboutussection.vue'; 

export default {
  name: 'App',
  components: {
    TheHeader,
    HeroSection,
    AboutUsSection
  }
}
</script>

<style>
body {
  font-family: 'Arial', sans-serif;
  margin: 0;
  box-sizing: border-box;
}
</style>