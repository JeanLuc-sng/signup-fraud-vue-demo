<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Synthetic faces at sign-up</h1>
    <p>A blog post series about fake sign-ups, with a detector demo.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Demo only; production fraud checks need proper vendors.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
