
<script setup lang="ts">
import Button from './UI/Button.vue'

// Import the component

const handleClick = () => {
  console.log('Button clicked!')
  alert('Hello from reusable button!')
}

</script>

<template>
  <Button @click="handleClick">
    Click Me!
  </Button>
</template>


<style scoped>
.home {
  padding: 20px;
  text-align: center;
}

.reusable-btn {
  margin: 10px;
}
</style>