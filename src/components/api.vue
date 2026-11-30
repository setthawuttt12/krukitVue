<template>
    <v-container>
        <h3 class="text-enter">List Post</h3>
        <v-row justify="center">
            <v-col cols="12" md="4" v-for="(list,index) in post">
                <v-card elevation="3" width="300" height="300" class="bg-white ma-2 pa-4">
                    <v-chip variant="tonal" color="primary">{{ index+1 }}</v-chip>
                    <p>{{ list.title }}</p>
                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue';

const post = ref([])

onMounted(async()=>{
    const res = await fetch('https://jsonplaceholder.typicode.com/posts')
    post.value = await res.json()
})
</script>

<style scoped>

</style>