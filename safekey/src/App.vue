<template>
  <HomeView />
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import HomeView from './views/HomeView.vue';

export default defineComponent({
  name: 'App',
  components: { HomeView }
});
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow-x: hidden;
}

body {
  background-color: #000000;
  color: #ffffff;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

#app {
  width: 100% !important;
  max-width: 100% !important;
  min-height: 100vh;
}
</style>