<script setup>
    import { ref, onMounted } from 'vue';
    
    const weather = ref([])    
    const loading = ref(true)
    const error = ref('')
    
    const districts = ref([])

    // จังหวัดเชียงราย (18 อำเภอ)
    const districts_chiang_rai = [
        { name: 'เมืองเชียงราย', lat: 19.907, lon: 99.831 },
        { name: 'เวียงชัย', lat: 19.884, lon: 100.056 },
        { name: 'เชียงของ', lat: 20.261, lon: 100.404 },
        { name: 'เทิง', lat: 19.671, lon: 100.194 },
        { name: 'พาน', lat: 19.551, lon: 99.741 },
        { name: 'ป่าแดด', lat: 19.505, lon: 100.197 },
        { name: 'แม่จัน', lat: 20.147, lon: 99.854 },
        { name: 'เชียงแสน', lat: 20.274, lon: 100.086 },
        { name: 'แม่สาย', lat: 20.433, lon: 99.881 },
        { name: 'แม่สรวย', lat: 19.657, lon: 99.542 },
        { name: 'เวียงป่าเป้า', lat: 19.350, lon: 99.508 },
        { name: 'พญาเม็งราย', lat: 19.850, lon: 100.153 },
        { name: 'เวียงแก่น', lat: 20.073, lon: 100.510 },
        { name: 'ขุนตาล', lat: 19.835, lon: 100.245 },
        { name: 'แม่ฟ้าหลวง', lat: 20.224, lon: 99.611 },
        { name: 'แม่ลาว', lat: 19.791, lon: 99.683 },
        { name: 'เวียงเชียงรุ้ง', lat: 19.977, lon: 100.045 },
        { name: 'ดอยหลวง', lat: 20.050, lon: 100.128 },
    ];

    // จังหวัดเชียงใหม่ (25 อำเภอ)
    const districts_chiang_mai = [
        { name: 'เมืองเชียงใหม่', lat: 18.787, lon: 98.993 },
        { name: 'จอมทอง', lat: 18.417, lon: 98.675 },
        { name: 'แม่แจ่ม', lat: 18.499, lon: 98.363 },
        { name: 'เชียงดาว', lat: 19.365, lon: 98.965 },
        { name: 'ดอยสะเก็ด', lat: 18.875, lon: 99.138 },
        { name: 'แม่แตง', lat: 19.116, lon: 98.942 },
        { name: 'แม่ริม', lat: 18.918, lon: 98.943 },
        { name: 'สะเมิง', lat: 18.848, lon: 98.733 },
        { name: 'ฝาง', lat: 19.916, lon: 99.215 },
        { name: 'แม่อาย', lat: 20.028, lon: 99.297 },
        { name: 'พร้าว', lat: 19.365, lon: 99.202 },
        { name: 'สันป่าตอง', lat: 18.629, lon: 98.894 },
        { name: 'สันกำแพง', lat: 18.744, lon: 99.119 },
        { name: 'สันทราย', lat: 18.852, lon: 99.043 },
        { name: 'หางดง', lat: 18.687, lon: 98.919 },
        { name: 'ฮอด', lat: 18.190, lon: 98.608 },
        { name: 'ดอยเต่า', lat: 17.952, lon: 98.684 },
        { name: 'อมก๋อย', lat: 17.801, lon: 98.360 },
        { name: 'สารภี', lat: 18.714, lon: 99.035 },
        { name: 'เวียงแหง', lat: 19.550, lon: 98.647 },
        { name: 'ไชยปราการ', lat: 19.724, lon: 99.136 },
        { name: 'แม่วาง', lat: 18.614, lon: 98.770 },
        { name: 'แม่ออน', lat: 18.730, lon: 99.245 },
        { name: 'ดอยหล่อ', lat: 18.464, lon: 98.790 },
        { name: 'กัลยาณิวัฒนา', lat: 19.061, lon: 98.292 },
    ];

    // จังหวัดน่าน (15 อำเภอ)
    const districts_nan = [
        { name: 'เมืองน่าน', lat: 18.780, lon: 100.780 },
        { name: 'แม่จริม', lat: 18.700, lon: 101.000 },
        { name: 'บ้านหลวง', lat: 18.850, lon: 100.450 },
        { name: 'นาน้อย', lat: 18.320, lon: 100.720 },
        { name: 'ปัว', lat: 19.180, lon: 100.910 },
        { name: 'ท่าวังผา', lat: 19.120, lon: 100.810 },
        { name: 'เวียงสา', lat: 18.570, lon: 100.750 },
        { name: 'ทุ่งช้าง', lat: 19.390, lon: 100.880 },
        { name: 'เชียงกลาง', lat: 19.290, lon: 100.870 },
        { name: 'นาหมื่น', lat: 18.190, lon: 100.660 },
        { name: 'สันติสุข', lat: 18.930, lon: 100.940 },
        { name: 'บ่อเกลือ', lat: 19.150, lon: 101.160 },
        { name: 'สองแคว', lat: 19.360, lon: 100.700 },
        { name: 'ภูเพียง', lat: 18.760, lon: 100.840 },
        { name: 'เฉลิมพระเกียรติ', lat: 19.580, lon: 101.080 },
    ];

    // จังหวัดพะเยา (9 อำเภอ)
    const districts_phayao = [
        { name: 'เมืองพะเยา', lat: 19.215, lon: 100.202 },
        { name: 'จุน', lat: 19.337, lon: 100.134 },
        { name: 'เชียงคำ', lat: 19.523, lon: 100.300 },
        { name: 'เชียงม่วน', lat: 18.887, lon: 100.300 },
        { name: 'ดอกคำใต้', lat: 19.162, lon: 100.003 },
        { name: 'ปง', lat: 19.150, lon: 100.280 },
        { name: 'แม่ใจ', lat: 19.351, lon: 99.819 },
        { name: 'ภูซาง', lat: 19.641, lon: 100.372 },
        { name: 'ภูกามยาว', lat: 19.267, lon: 100.315 },
    ];

    // จังหวัดแพร่ (8 อำเภอ)
    const districts_phrae = [
        { name: 'เมืองแพร่', lat: 18.144, lon: 100.140 },
        { name: 'ร้องกวาง', lat: 18.340, lon: 100.317 },
        { name: 'ลอง', lat: 18.076, lon: 99.833 },
        { name: 'สูงเม่น', lat: 18.052, lon: 100.110 },
        { name: 'เด่นชัย', lat: 17.984, lon: 100.051 },
        { name: 'สอง', lat: 18.470, lon: 100.190 },
        { name: 'วังชิ้น', lat: 17.888, lon: 99.604 },
        { name: 'หนองม่วงไข่', lat: 18.260, lon: 100.170 },
    ];

    // จังหวัดแม่ฮ่องสอน (7 อำเภอ)
    const districts_mae_hong_son = [
        { name: 'เมืองแม่ฮ่องสอน', lat: 19.302, lon: 97.965 },
        { name: 'ขุนยวม', lat: 18.827, lon: 97.934 },
        { name: 'ปาย', lat: 19.358, lon: 98.440 },
        { name: 'แม่สะเรียง', lat: 18.165, lon: 97.932 },
        { name: 'แม่ลาน้อย', lat: 18.385, lon: 97.936 },
        { name: 'สบเมย', lat: 17.965, lon: 97.935 },
        { name: 'ปางมะผ้า', lat: 19.522, lon: 98.260 },
    ];

    // จังหวัดลำปาง (13 อำเภอ)
    const districts_lampang = [
        { name: 'เมืองลำปาง', lat: 18.288, lon: 99.490 },
        { name: 'แม่เมาะ', lat: 18.423, lon: 99.660 },
        { name: 'เกาะคา', lat: 18.197, lon: 99.392 },
        { name: 'เสริมงาม', lat: 18.070, lon: 99.245 },
        { name: 'งาว', lat: 18.755, lon: 99.978 },
        { name: 'แจ้ห่ม', lat: 18.715, lon: 99.555 },
        { name: 'วังเหนือ', lat: 19.146, lon: 99.619 },
        { name: 'เถิน', lat: 17.612, lon: 99.230 },
        { name: 'แม่พริก', lat: 17.447, lon: 99.126 },
        { name: 'แม่ทะ', lat: 18.090, lon: 99.516 },
        { name: 'สบปราบ', lat: 17.877, lon: 99.338 },
        { name: 'ห้างฉัตร', lat: 18.328, lon: 99.360 },
        { name: 'เมืองปาน', lat: 18.760, lon: 99.505 },
    ];

    // จังหวัดลำพูน (8 อำเภอ)
    const districts_lamphun = [
        { name: 'เมืองลำพูน', lat: 18.574, lon: 99.008 },
        { name: 'แม่ทา', lat: 18.464, lon: 99.143 },
        { name: 'บ้านโฮ่ง', lat: 18.325, lon: 98.817 },
        { name: 'ลี้', lat: 17.800, lon: 98.950 },
        { name: 'ทุ่งหัวช้าง', lat: 17.990, lon: 99.025 },
        { name: 'ป่าซาง', lat: 18.526, lon: 98.938 },
        { name: 'บ้านธิ', lat: 18.650, lon: 99.130 },
        { name: 'เวียงหนองล่อง', lat: 18.420, lon: 98.900 },
    ];

    // จังหวัดอุตรดิตถ์ (9 อำเภอ)
    const districts_uttaradit = [
        { name: 'เมืองอุตรดิตถ์', lat: 17.620, lon: 100.099 },
        { name: 'ตรอน', lat: 17.492, lon: 100.114 },
        { name: 'ท่าปลา', lat: 17.787, lon: 100.380 },
        { name: 'น้ำปาด', lat: 17.728, lon: 100.690 },
        { name: 'ฟากท่า', lat: 17.998, lon: 100.881 },
        { name: 'บ้านโคก', lat: 18.022, lon: 100.950 },
        { name: 'พิชัย', lat: 17.283, lon: 100.087 },
        { name: 'ลับแล', lat: 17.650, lon: 100.040 },
        { name: 'ทองแสนขัน', lat: 17.469, lon: 100.306 },
    ];

    function weatherText(code) { 
        if (code === 0) return { text: 'ท้องฟ้าแจ่มใส', icon: '☀️' } 
        if (code <= 2) return { text: 'มีเมฆบางส่วน', icon: '⛅' } 
        if (code === 3) return { text: 'เมฆมาก', icon: '☁️' } 
        if (code <= 48) return { text: 'หมอก', icon: '🌫️' } 
        if (code <= 67) return { text: 'ฝนตก', icon: '🌧️' } 
        if (code <= 82) return { text: 'ฝนตกเป็นช่วง ๆ', icon: '🌦️' } 
        return { text: 'พายุฝนฟ้าคะนอง', icon: '⛈️' } 
    }

    function buildUrl() { 
        const params = new URLSearchParams({
            latitude: districts.value.map(d => d.lat).join(','),
            longitude: districts.value.map(d => d.lon).join(','),
            current: 'temperature_2m,relative_humidity_2m,weather_code',
            timezone: 'Asia/Bangkok',
        })
        return 'https://api.open-meteo.com/v1/forecast?' + params 
    }
    
    async function loadWeather(province) {
        loading.value = true
        error.value = ''
        if(province == "เชียงราย"){
            districts.value = districts_chiang_rai
        }else if(province == "เชียงใหม่"){
            districts.value = districts_chiang_mai
        }else if(province == "น่าน"){
            districts.value = districts_nan
        }else if(province == "พะเยา"){
            districts.value = districts_phayao
        }else if(province == "แพร่"){
            districts.value = districts_phrae
        }else if(province == "แม่ฮ่องสอน"){
            districts.value = districts_mae_hong_son
        }else if(province == "ลำปาง"){
            districts.value = districts_lampang
        }else if(province == "ลำพูน"){
            districts.value = districts_lamphun
        }else if(province == "อุตรดิตถ์"){
            districts.value = districts_uttaradit
        }else{
            districts.value = districts_nan
        }

        try { 
            const res = await fetch(buildUrl()) 
            if (!res.ok) throw new Error('HTTP ' + res.status) 
            const data = await res.json()
                weather.value = districts.value.map((d, i) => ({
                ...d, ...data[i].current,
                }))
        }catch (e){
             error.value = 'โหลดข้อมูลไม่สำเร็จ: ' + e.message
        }finally{
             loading.value = false
        }
    }

    onMounted(loadWeather)

</script>

<template> 
    <main class="page"> 
        <h1>สภาพอากาศ จ.น่าน</h1> 
        <v-btn color="primary" size="large" append-icon="mdi-refresh" block class="mb-2" @click="loadWeather">รีเฟรช</v-btn>
        <v-select
            label="เลือกจังหวัด"
            :items="[
                'เชียงราย',
                'เชียงใหม่',
                'น่าน',
                'พะเยา',
                'แพร่',
                'แม่ฮ่องสอน',
                'ลำปาง',
                'ลำพูน',
                'อุตรดิตถ์'
            ]"
            variant="outlined"
            @update:model-value="loadWeather"
            >
        </v-select>
        <p v-if="loading">กำลังโหลด...</p>    
        <p v-else-if="error" class="error">{{ error }}</p> 
        <div v-else class="grid"> 
            <v-card elevation="5" v-for="d in weather" :key="d.name" class="card"> 
                <h2>{{ d.name }}</h2> 
                <p class="icon">{{ weatherText(d.weather_code).icon }}</p> 
                <p class="temp">{{ d.temperature_2m }} °C</p> 
                <p>ความชื้น {{ d.relative_humidity_2m }}%</p> 
                <p>{{ weatherText(d.weather_code).text }}</p> 
            </v-card> 
        </div> 
    </main> 
</template>

<style scoped> 
    .page { max-width: 1100px; margin: 0 auto; padding: 24px; } 
    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
        gap: 16px; 
    } 
    .v-card {
        background: #eaf6ec;
        border-radius: 16px;
        padding: 16px;
        text-align: center; 
        border: 4px solid #1f7a45;
        transition: all 0.3s ease;
    } 
    .v-card:hover {
        background: #eaf6ec;
        border-radius: 16px;
        padding: 16px;
        text-align: center; 
        border: 4px solid #1f7a45;
        background: darken(#eaf6ec, 5%);
        border: 4px solid darken(#1f7a45, 5%);
    }
    .card h2 { color: #1f7a45; font-size: 20px; } 
    .temp { font-size: 36px; font-weight: bold; } 
    .error { color: #c0392b; } 
</style>