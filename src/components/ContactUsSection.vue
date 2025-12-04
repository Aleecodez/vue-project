<template>
 <section class="contact-us" id="contact">
    <div class="contact-content">
      <div>
      <h2> Contact Us</h2>
      <div class="heading-line"></div>
      </div>
      <p>
        We're happy to answer any questions you may have, just call or send us a message via<br>
        our customer support number; <a href="tel:09024655848">09024655848</a>.
      </p>
      <p>
        Get in touch via mail and let us know how we can help at <a href="mailto:support@logicbud.ng">support@logicbud.ng</a>
      </p>
      
      <div class="address-block">
        <h3>Logicbud Solutions Ltd.</h3>
        <p>Plot 320, Aminu Babandi Street,</p>
        <p>Railway quarters,</p>
        <p>Kano.</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ContactUsSection'
}
</script>

<style scoped>
.contact-us {
  background-color: #eaf6ff; 
  padding: 80px 10%;
  text-align: center;

}

.contact-content {
  max-width: 800px;
  margin: 0 auto;
}

h2 {
  font-size: 36px;
  color: #111;
  margin-bottom: 30px;
}

p {
  font-size: 16px;
  line-height: 1.6;
  color: #4F4F4F;
  margin-bottom: 20px;
  font-style:inter;
  font-weight: 400;
}

p a {
  color: #3f0071; 
  text-decoration: none;
  font-weight: 600;
}

.address-block {
  margin-top: 50px;
  line-height: 1.5;
}

.address-block h3 {
  font-size: 18px;
  color: #333;
  margin-bottom: 10px;
}

.address-block p {
  font-size: 15px;
  color: #666;
  margin: 0; 
}
.heading-line {
  width: 60px;
  height: 4px;
  background-color: #3f0071; 
  margin: 0 auto 30px; 
  border-radius: 2px;
}

</style>