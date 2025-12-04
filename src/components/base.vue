<template>
  <button class="base-button">
    {{ text }}
  </button>
</template>

<script>
export default {
  props: {
    text: {
      type: String,
      default: 'Click Me'
    }
  }
}
</script>

<style scoped>


.base-button {
  background-color: darkblue; 
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  width: 208;
height: 60;
top: 418px;
left: 71px;
opacity: 1;
}
</style>