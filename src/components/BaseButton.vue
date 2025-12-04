<template>
  <a v-if="href" :href="href" class="base-button" :class="variant">
    {{ text }}
  </a>
  <button v-else class="base-button" :class="variant">
    {{ text }}
  </button>
</template>

<script>
export default {
  props: {
    text: {
      type: String,
      default: 'Click Me'
    },
    href: {
      type: String,
      default: null
    },
    
    variant: {
      type: String,
      default: 'solid' 
    }
  }
}
</script>

<style scoped>
.base-button {
  
  display: inline-block;
  text-decoration: none;
  text-align: center;
  padding: 12px 24px;
  color:white;
  border: 2px solid #15014A;
  border-radius: 30px;
  font-weight: 600;
  cursor: pointer;
 
  transition: all 0.2s ease;
}


.base-button.solid {
  background-color: #15014A;
  color: white;
}


.base-button.solid:hover {
  background-color: #15014A; 
  border-color: #15014A;
}


.base-button.solid:active {
  background-color: #2c004a; 
  border-color: #2c004a;
  transform: translateY(1px); 
}



.base-button.outline {
  background-color: #15014A;
  color: white;
}


.base-button.outline:hover {
  background-color: #f0e6f7; 
}


.base-button.outline:active {
  background-color: #e0d0e8; 
  transform: translateY(1px);
}
</style>