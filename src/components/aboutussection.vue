<template>
  <section class="about-us" id="about">
    <div class="about-visual">
      <div class="dark-circle"></div>
    </div>

    <div class="about-content">
      <h2>About Us</h2>
      <div class="heading-line"></div>

      <p>
        Backed by an innovative approach, our platform is built on best-of-breed 
        technologies and industry-leading infrastructure providers that creates 
        smooth managed user experiences. At Logicbud, our purpose is simple: 
        to innovate and solve problems with a passionate drive to exceed expectations.
      </p>
      <p>
        To bridge the gap between informal and formal sectors of businesses 
        with excellent financial services.
      </p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutUsSection'
}
</script>

<style scoped>
.about-us {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 80px 10%; 
  gap: 60px; 
  background-color: #fff; 
  font-weight:400;
  font-style:inter;
}

.about-visual {
  flex: 1;
  display: flex;
  justify-content: center; 
}


.dark-circle {
  width: 400px; 
  height: 400px;
  background-color: #1a0b35; 
  border-radius: 50%; 
  max-width: 100%;
}

.about-content {
  flex: 1;
  max-width: 500px; 
}

h2 {
  font-size: 36px;
  color: #222;
  margin-bottom: 10px;
}


.heading-line {
  width: 60px;
  height: 4px;
  background-color: #6e3096; 
  margin-bottom: 30px;
  border-radius: 2px;
}

p {
  font-size: 16px;
  line-height: 1.6; 
  color: #555;
  margin-bottom: 20px;
}


@media (max-width: 768px) {
  .about-us {
    
    flex-direction: column;
    padding: 60px 20px; 
    gap: 40px;
  }

  .about-content {
    
    text-align: center;
  }

  .heading-line {
    
    margin: 0 auto 30px;
  }

  .dark-circle {
   
    width: 250px;
    height: 250px;
  }
}
</style>