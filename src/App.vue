<script setup>
import { reactive, ref } from 'vue';



const student = ref({
  name:"นายสมหมาย คลายกล้ามเนื้อ",
  dept:"ช่างกล",
  img: "http://placehold.co/200x200"
})

const loginStatus = ref(false)
const count = ref(0)
const detail = reactive({
  name:"บรรจง ชงข่าว",
  cash:5000,

})

function addScore(){
  detail.cash += 50
}

function delScore(){
  detail.cash -= 50
}
</script>
<template>
  <button  @click="loginStatus = !loginStatus"><p v-if="loginStatus === false">เข้าสู่ระบบ</p><p v-else>ออกจากระบบ</p></button>
  <p>{{ loginStatus === false ? 'ไม่อยู่ในระบบ':'อยู่ในระบบ' }}</p>
  <div v-if="loginStatus === true">
    <p>{{ detail.name }} มีเงิน {{ detail.cash }} บาท</p>
    <button @click="addScore">เพิ่มจำนวน</button>
    &nbsp;
    <button @click="delScore">ลบจำนวน</button>
    <h1>ข้อมูลนักเรียน</h1>
    <p><b>ชื่อ:  </b>{{ student.name }}</p>
    <p><b>สาขา: </b>{{ student.dept }} </p>
    <img :src="student.img" alt="student img">
    <br>
    <p>จำนวน {{ count }}</p>
    <button @click="count++">เพิ่มจำนวน</button>
    &nbsp;
    <button @click="count--">ลบจำนวน</button>
    <br>
    <br>
  </div>
  
  
</template>