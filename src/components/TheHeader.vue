<template>
  <header class="main-header">
    <img src="@/assets/images/logo.svg" alt="LogicBud Logo" class="logo">
    
    <button 
      class="hamburger-btn" 
      @click="isMobileMenuOpen = !isMobileMenuOpen"
      aria-label="Toggle navigation"
    >
      <span></span>
      <span></span>
      <span></span>
    </button>
    
    <nav :class="{ 'menu-open': isMobileMenuOpen }">
      <ul>
        <li v-for="link in links" :key="link.id">
          <a 
            :href="link.href"
            :class="{ active: activeLink === link.id }"
            @click="selectLink(link.id)"
          >
            {{ link.text }}
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'TheHeader',
  data() {
    return {
      activeLink: 'home', 
      links: [
        { id: 'home', text: 'Home', href: '#home' },
        { id: 'about', text: 'About Us', href: '#about' },
        { id: 'services', text: 'Services', href: '#services' },
        { id: 'products', text: 'Our Products', href: '#products' },
        { id: 'contact', text: 'Contact Us', href: '#contact' }
        
      ],
    
      isMobileMenuOpen: false
    }
  },
  methods: {
    
    selectLink(id) {
      this.activeLink = id;
      this.isMobileMenuOpen = false; 
    }
  }
}
</script>

<style scoped>

.main-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 5%;
  width: 100%;
  box-sizing: border-box;
  position: relative; 
  background-color: #fff; 
}

.logo {
  height: 40px; 
}

nav ul {
  display: flex;
  list-style: none;
  gap: 30px; 
}

nav a {
  text-decoration: none;
  color: #555;
  font-weight: 600;
  padding-bottom: 5px;
  position: relative;
  transition: color 0.3s ease;
}

nav a.active {
  color: #3f0071;
}

nav a.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 3px;
  background-color: #3f0071;
  border-radius: 2px;
}

nav a:not(.active):hover {
  color: #333;
}


.hamburger-btn {
  display: none; 
  flex-direction: column;
  justify-content: space-around;
  width: 30px;
  height: 25px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
  z-index: 10; 
}

.hamburger-btn span {
  width: 100%;
  height: 3px;
  background-color: #3f0071; 
  border-radius: 2px;
}


@media (max-width: 768px) {
  
  
  .hamburger-btn {
    display: flex;
  }

  
  nav {
    display: none; 
    position: absolute;
    top: 100%; 
    left: 0;
    width: 100%;
    background-color: white;
    box-shadow: 0 5px 10px rgba(0,0,0,0.1); 
    z-index: 9; 
  }

 
  nav.menu-open {
    display: block;
  }

  
  nav ul {
    flex-direction: column;
    align-items: center;
    padding: 20px 0;
    gap: 20px;
  }

  nav a {
    font-size: 18px; 
  }
}
</style>