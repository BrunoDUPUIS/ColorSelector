<script setup>
import colorsList from './assets/data.json'
import { ref } from 'vue'
const selectedColor = ref('rgb(245, 245, 245)')
const selectColor = (color) => {
  selectedColor.value = color
}
</script>

<template>
  <h1>Sélectionnez une couleur</h1>
  <div class="container">
    <section class="colors">
      <div v-for="subColor in colorsList" :key="subColor[0]">
        <div
          v-for="color in subColor"
          :key="color[0]"
          :style="{ backgroundColor: color }"
          @click="selectColor(color)"
        ></div>
      </div>
    </section>
    <section>
      <div class="cube">
        <div>{{ selectedColor }}</div>
      </div>
    </section>
  </div>
</template>

<style scoped>
h1 {
  text-align: center;
  margin-top: 20px;
  font-size: 50px;
  font-weight: bold;
}

.colors div > div {
  width: 30px;
  height: 30px;
  border: solid 1px black;
  margin-bottom: 5px;
}
section > div {
  /* border: solid 2px green; */
  width: 300px;
  display: flex;
  gap: 15px;
}

.cube {
  width: 200px;
  height: 200px;
  border: solid 1px black;
  background-color: v-bind(selectedColor);
}
.cube > div {
  /* border: solid 1px red; */
  align-content: center;
  width: 100%;
  text-align: center;
  font-size: 20px;
}
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin-top: 30px;
}
</style>
