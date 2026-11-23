<template>
    <v-container>
        <h1>To Do List</h1>
        <v-alert v-model="status" v-if="error" variant="tonal" type="error" class="mb-3">{{ error }}</v-alert>
        <v-text-field label="บอกสิ่งที่อยากทำ" v-model="task" prepend-inner-icon="mdi-playlist-edit"></v-text-field>
        <v-btn color="success" prepend-icon="mdi-plus" @click="add_task">เพิ่มรายการ</v-btn>
        &nbsp;
        <v-btn color="error" prepend-icon="mdi-minus" @click="cls_task">ล้างรายการ</v-btn>
        
        <v-table class="mt-3">
            <thead>
                <tr>
                    <th class="border text-center" width="20%">ลำดับ</th>
                    <th class="border text-center">สิ่งที่ต้องทำ</th>
                    <th class="border text-center">จัดการ</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(list,index) in task_list" :key="index">
                    <td class="border text-center">{{index+1}}</td>
                    <td class="border text-center">{{ list }}</td>
                    <td class="border text-center"><v-btn color="error" size="small" @click="del(index)">ลบ</v-btn></td>
                </tr>
            </tbody>
        </v-table>
    </v-container>

</template>

<script setup lang="ts">
import { ref } from 'vue';

const status = ref()
const error = ref('')
const task = ref('')
const task_list = ref([])

function add_task(){
    if(!task.value){
        error.value = 'กรุณากรอกข้อมูล'
    }else{
        task_list.value.push(task.value)
        task.value = ''
        error.value = ''
    }
    

    
}

function cls_task(){
    task_list.value = []
}

function del(index){
    task_list.value.splice(index, 1)
}


</script>

<style scoped>

</style>