<template>
  <div>
    <h2>About</h2>
    <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Quibusdam, fugit accusantium optio provident delectus dolor, recusandae, dolores placeat beatae modi vitae cupiditate ipsum. Esse amet ad atque earum est maiores.</p>
    <div>{{ data }}</div>
  </div>
</template>

<script setup>
  const { data } = await useFetch('/api/ninja')
</script>

<style scoped>
 h2{
  margin-bottom: 20px;
  font-size: 36px;
 }
 p{
  margin: 20px 0;
 }
</style>