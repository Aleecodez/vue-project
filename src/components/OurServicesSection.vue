<template>
  <section class="our-services" id="services">
    <div class="services-header">
      <h2>Our Services</h2>
      <div class="heading-line"></div>
      <p class="services-intro">
        Lorem Ipsum is simply dummy text of the printing and typesetting industry. 
        Lorem Ipsum has been the industry's standard dummy text ever since the 1500s.
      </p>
    </div>

    <div class="tabs-nav">
      <button 
        v-for="(tab, index) in tabs" 
        :key="index"
        :class="['tab-button', { active: activeTab === index }]"
        @click="activeTab = index"
      >
        {{ tab.title }}
      </button>
    </div>

    <div class="tab-content">
      <p v-for="(paragraph, pIndex) in tabs[activeTab].content" :key="pIndex">
        {{ paragraph }}
      </p>

      <a :href="tabs[activeTab].link" class="learn-more">
  Learn more about {{ tabs[activeTab].title }}
  <span class="arrow">→</span>
</a>
    </div>

  </section>
</template>
<script>
export default {
  name: 'OurServicesSection',
  data() {
    return {
      activeTab: 0, 
      tabs: [
        
        {
          title: 'Software Development',
          content: [
            " Lorem Ipsum has been the industry's standard dummy text ever since the 1500s.",
            "We focus on creating robust, scalable, and efficient software solutions tailored to your business needs, ensuring a seamless user experience."
          ],
          link: '#'
        },
       
        {
          title: 'Web & Mobile Apps', 
          content: [
            " Our team builds beautiful and intuitive applications for both web and mobile platforms.",
            "Using modern frameworks, we deliver fast, responsive, and engaging user interfaces that work flawlessly on any device."
          ],
          link: '#'
        },
       
        {
          title: 'UI/UX Design', 
          content: [
            " We believe that great design is not just about aesthetics, but about creating a meaningful connection with the user.",
            "Our design process is centered around user research and iterative prototyping to create products that are both beautiful and easy to use."
          ],
          link: '#'
        },
      ]
    }
  }
}
</script>

<style scoped>
.our-services {
  padding: 80px 10%;
  background-color: #f8f9fc; 
  text-align: center;
  font-style:inter;
  font-weight:400;
  line-height: 30px;
}

.services-header {
  margin-bottom: 60px;
}

h2 {
  font-size: 36px;
  color: #111;
  margin-bottom: 15px;
}

.heading-line {
  width: 60px;
  height: 4px;
  background-color: #3f0071; 
  margin: 0 auto 30px; 
  border-radius: 2px;
}

.services-intro {
  max-width: 700px;
  margin: 0 auto;
  color: #555;
  line-height: 1.6;
}


.tabs-nav {
  display: flex;
  justify-content: center;
  border-bottom: 1px solid #ddd; 
  margin-bottom: 40px;
}

.tab-button {
  padding: 15px 30px;
  font-size: 18px;
  font-weight: 600;
  color: #999; 
  background: none;
  border: none;
  cursor: pointer;
  position: relative;
  transition: all 0.3s ease;
}


.tab-button.active {
  color: #111; 
}


.tab-button.active::after {
  content: '';
  position: absolute;
  bottom: -1px; 
  left: 0;
  width: 100%;
  height: 4px;
  background-color: #3f0071;
  border-radius: 4px 4px 0 0;
}


.tab-content {
  text-align: left; 
  max-width: 900px;
  margin: 0 auto;
}

.tab-content p {
  margin-bottom: 25px;
  color: #444;
  line-height: 1.7;
}

.learn-more {
  display: inline-flex;
  align-items: center;
  color: #3f0071;
  text-decoration: none;
  font-weight: 700;
  font-size: 16px;
  margin-top: 20px;
}

.arrow {
  margin-left: 8px;
  font-size: 20px;
  transition: transform 0.2s ease;
}

.learn-more:hover .arrow {
  transform: translateX(5px); 
}
</style>