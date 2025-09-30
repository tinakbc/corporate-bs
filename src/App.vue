<script setup>
import { ref } from 'vue' 

const placeholderText = "Click the button to generate some corporate wisdom."

const bsLine = ref(null)
const loading = ref(false)
const error = ref(null)

const fetchLine = async() => {
  loading.value = true
  error.value = null

  try {
    const response = await fetch('https://corporatebs-generator.sameerkumar.website/')
    if (!response.ok) throw new Error('Network response was not ok')
    const data = await response.json()
    bsLine.value = data.phrase.trim()
  } 
  catch (err) {
    error.value = 'Oops, something went wrong.'
  } 
  finally {
    loading.value = false
  }
}

</script>

<template>
    <header class="header">
      <h1>Corporate BS Generator</h1>
      <p class="header-subtitle">Your daily dose of meaningless business jargon.</p>
    </header>

  <main>
    <div class="card">
      <p v-if="!bsLine">{{ placeholderText }}</p>
      <p v-else>{{ bsLine }}</p> 
    </div>
    <p v-if="error" role="alert">{{ error }}</p>

    <button type="button" @click="fetchLine">Generate BS</button>
  </main>
</template>

<style scoped>
header, main {
  display: block;
  width: 100%;
}

header {
  line-height: 1.5;
  margin-bottom: 2rem;
  text-align: center;
}

main {
  align-items: center;  
  display: flex;
  flex-direction: column;
  gap: 1.5rem;       
  margin-top: 2rem;   
}



</style>
