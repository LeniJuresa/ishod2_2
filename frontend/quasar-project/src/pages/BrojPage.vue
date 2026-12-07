<template>
  <q-page padding>
    <div>

      <q-card class="my-card">
        <q-card-section class="text-h2">
          {{ broj }}
        </q-card-section>
      </q-card>
      <br>
      <q-btn class="q-mt-md" color="red" label="Prikaži" @click="prikazi()" />
    </div>

  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const broj = ref(0)

function prikazi() {
  broj.value += 1
}




//
</script>
