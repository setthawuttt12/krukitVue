<template>
    <h2 class="text-center">การใช้ Form</h2>
    <input label="กรอกข้อมูลเงินเดือน" placeholder="กรอกข้อมูลเงินเดือน" type="number" v-model="input_value"></input>
    <input label="กรอกข้อมูล OT" placeholder="กรอกข้อมูล OT" type="number" v-model="input_ot"></input>
    <br><br>
    <button @click="cal">คำนวณ</button> <button @click="reset">เคลียร์ค่า</button>
    <p>เงินเดือน: {{ input_value }}</p>
    <p>OT: {{ input_ot }}</p>
    <p>หัก ณ ที่จ่าย: {{ tax }}</p>
    <p>เงินเดือนสุทธิ: {{ total }}</p>
</template>

<script setup lang="ts">
import { ref } from 'vue';
    const input_value = ref(0)
    const input_ot = ref(0)

    const tax = ref(0)
    const total = ref(0)

    function cal(){
        
        tax.value = input_value.value * 0.03
        const tang = input_value.value - tax.value
        total.value = (tang + input_ot.value)
    }

    const reset = ()=>{
        input_value.value = 0
        input_ot.value = 0
        total.value = 0
    }

</script>

<style scoped>

</style>