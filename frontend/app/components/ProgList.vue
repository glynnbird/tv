<script setup>

// input attributes
const { progs, readonly } = defineProps({ progs: Array, readonly: Boolean })

</script>
<template>
  <v-row>
    <v-col cols="12" xs="12" sm="6" lg="3" xl="4" v-for="prog in progs" :key="prog.id">
      <ProgCard  :prog="prog" showActions="false" :readonly="readonly"></ProgCard>
    </v-col>
  </v-row>
  <!-- if empty, show instructions -->
  <div v-if="progs.length === 0">
    Your list is empty. Start by clicking the <NuxtLink href="/add">+</NuxtLink> icon in the top left.
  </div>

</template>
