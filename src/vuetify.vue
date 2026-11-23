<template>
    <v-container>
        <v-row justify="center">
            <v-col cols="12" md="8">
                <v-card>
                    <v-card-title><h1 class="text-center">KK shop login</h1></v-card-title>
                    <v-card-text>
                        <br>
                        <v-form @submit.prevent="login">
                            <v-row>
                                <v-col cols="12" md="12">
                                    <v-text-field v-model="username" :error-messages="error.username" prepend-inner-icon="mdi-account" label="ชื่อผู้ใช้"></v-text-field>
                                </v-col>
                                <v-col cols="12" md="12">
                                    <v-text-field v-model="password" :error-messages="error.password" :prepend-inner-icon="eye ? 'mdi-eye':'mdi-eye-off'" :type="show ? 'text':'password'" label="รหัสผ่าน" @click:prepend-inner="eye = !eye , show = !show"></v-text-field>
                                </v-col>
                            </v-row>
                            <v-row>
                                <v-col cols="12" md="12">
                                    <center>
                                        <v-btn class="text-center text-white ma-2" type="submit" color="primary">ยืนยัน</v-btn>
                                        <v-btn class="text-center text-white ma-2" type="reset" color="error">ยกเลิก</v-btn>
                                    </center>
                                </v-col>
                            </v-row>
                        </v-form>
                    </v-card-text>
                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>

<script setup lang="ts">
import { ref } from 'vue';


const error = ref<Record<string,string>>({})
const show = ref(false)
const eye = ref(false)
const username = ref('')
const password = ref('')

const validate = ()=>{

    error.value = {}

    if(!username.value.trim())error.value.username = 'กรุณากรอกชื่อผู้ใช้'
    else if(username.value.trim() === 'admin')error.value.username = 'ชื่อผู้ใช้ไม่ถูกต้อง'

    if(!password.value.trim())error.value.password = 'กรุณากรอกรหัสผ่าน'
    else if(password.value.trim() === '1234')error.value.password = 'รหัสผ่านไม่ถูกต้อง'

    return Object.keys(error.value).length === 0

}

const login = ()=>{
    if(!validate())return
    try {
        alert('เข้าสู่ระบบสำเร็จ')
    } catch (error) {
        console.error("error login",error);
        
    }
}

</script>

<style scoped>

</style>