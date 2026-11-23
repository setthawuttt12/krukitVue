<template>
    <h2>รายชื่อนักเรียน</h2>
    <p v-for="(std,index) in student" :key="std.name"><b>ไอดี: {{ index+1 }}</b> || <b>ชื่อ-นามสกุล</b> {{ std.name }} || <b>คะแนน:</b> {{ std.score }} </p>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const student = ref([
    {id:1,name:"สมหมาย ใจบุญ",score:36},
    {id:2,name:"สมหญิง ดีอุด",score:20},
    {id:3,name:"สมปอง ดองผัก",score:80},
    {id:4,name:"สมชาย มั่นคง",score:25},
])
</script>

<style scoped>

</style>