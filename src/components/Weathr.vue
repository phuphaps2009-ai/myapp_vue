<script setup>
import { ref, computed, onMounted } from 'vue';

const forecast = ref([])
const loading = ref(true)
const error = ref('')

const selectedProvince = ref('น่าน')
const selectedDistrict = ref('เมืองน่าน')

const provincesData = {
    'เชียงราย': [
        { name: 'เมืองเชียงราย', lat: 19.91, lon: 99.83 },
        { name: 'แม่สาย', lat: 20.43, lon: 99.88 },
        { name: 'เชียงแสน', lat: 20.27, lon: 100.09 },
        { name: 'พาน', lat: 19.55, lon: 99.74 },
        { name: 'เทิง', lat: 19.68, lon: 100.19 },
    ],
    'เชียงใหม่': [
        { name: 'เมืองเชียงใหม่', lat: 18.79, lon: 98.98 },
        { name: 'แม่ริม', lat: 18.91, lon: 98.94 },
        { name: 'หางดง', lat: 18.68, lon: 98.92 },
        { name: 'สันทราย', lat: 18.85, lon: 99.04 },
        { name: 'ฝาง', lat: 19.92, lon: 99.21 },
    ],
    'น่าน': [
        { name: 'เมืองน่าน', lat: 18.78, lon: 100.78 },
        { name: 'ภูเพียง', lat: 18.76, lon: 100.84 },
        { name: 'แม่จริม', lat: 18.70, lon: 101.00 },
        { name: 'บ้านหลวง', lat: 18.85, lon: 100.45 },
        { name: 'นาน้อย', lat: 18.32, lon: 100.72 },
        { name: 'นาหมื่น', lat: 18.19, lon: 100.66 },
        { name: 'เวียงสา', lat: 18.57, lon: 100.75 },
        { name: 'สันติสุข', lat: 18.93, lon: 100.94 },
        { name: 'ท่าวังผา', lat: 19.12, lon: 100.81 },
        { name: 'ปัว', lat: 19.18, lon: 100.91 },
        { name: 'บ่อเกลือ', lat: 19.15, lon: 101.16 },
        { name: 'เชียงกลาง', lat: 19.29, lon: 100.87 },
        { name: 'สองแคว', lat: 19.36, lon: 100.70 },
        { name: 'ทุ่งช้าง', lat: 19.39, lon: 100.88 },
        { name: 'เฉลิมพระเกียรติ', lat: 19.58, lon: 101.08 },
    ],
    'พะเยา': [
        { name: 'เมืองพะเยา', lat: 19.17, lon: 99.90 },
        { name: 'เชียงคำ', lat: 19.52, lon: 100.30 },
        { name: 'ดอกคำใต้', lat: 19.16, lon: 99.99 },
        { name: 'แม่ใจ', lat: 19.34, lon: 99.81 },
    ],
    'แพร่': [
        { name: 'เมืองแพร่', lat: 18.14, lon: 100.14 },
        { name: 'สูงเม่น', lat: 18.05, lon: 100.11 },
        { name: 'เด่นชัย', lat: 17.98, lon: 100.06 },
        { name: 'ลอง', lat: 18.08, lon: 99.83 },
    ],
    'แม่ฮ่องสอน': [
        { name: 'เมืองแม่ฮ่องสอน', lat: 19.30, lon: 97.97 },
        { name: 'ปาย', lat: 19.36, lon: 98.44 },
        { name: 'แม่สะเรียง', lat: 18.16, lon: 97.93 },
        { name: 'ขุนยวม', lat: 18.84, lon: 97.95 },
    ],
    'ลำปาง': [
        { name: 'เมืองลำปาง', lat: 18.29, lon: 99.49 },
        { name: 'เกาะคา', lat: 18.19, lon: 99.39 },
        { name: 'งาว', lat: 18.76, lon: 99.98 },
        { name: 'เถิน', lat: 17.61, lon: 99.22 },
    ],
    'ลำพูน': [
        { name: 'เมืองลำพูน', lat: 18.58, lon: 99.01 },
        { name: 'ป่าซาง', lat: 18.53, lon: 98.94 },
        { name: 'บ้านโฮ่ง', lat: 18.31, lon: 98.82 },
        { name: 'ลี้', lat: 17.80, lon: 98.95 },
    ],
    'อุตรดิตถ์': [
        { name: 'เมืองอุตรดิตถ์', lat: 17.62, lon: 100.10 },
        { name: 'ลับแล', lat: 17.65, lon: 100.03 },
        { name: 'พิชัย', lat: 17.29, lon: 100.09 },
        { name: 'ท่าปลา', lat: 17.80, lon: 100.38 },
    ],
}

const provinceList = Object.keys(provincesData)

const districtList = computed(() => {
    return (provincesData[selectedProvince.value] || []).map(d => d.name)
})

const dateRangeText = computed(() => {
    if (!forecast.value.length) return ''
    const first = new Date(forecast.value[0].date)
    const last = new Date(forecast.value[forecast.value.length - 1].date)
    const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
    if (first.getMonth() === last.getMonth()) {
        return `${months[first.getMonth()]} ${first.getDate()}–${last.getDate()}`
    }
    return `${months[first.getMonth()]} ${first.getDate()} – ${months[last.getMonth()]} ${last.getDate()}`
})

function formatDay(dateStr) {
    const d = new Date(dateStr)
    const days = ['SUN', 'MON', 'TUE', 'WED', 'THU', 'FRI', 'SAT']
    return {
        dayName: days[d.getDay()],
        dayNum: d.getDate()
    }
}

function weatherIcon(code) {
    if (code === 0) return '☀️'
    if (code <= 2) return '⛅'
    if (code === 3) return '☁️'
    if (code <= 48) return '🌫️'
    if (code <= 67) return '🌧️'
    if (code <= 82) return '🌦️'
    return '⛈️'
}

function onProvinceChange() {
    const list = provincesData[selectedProvince.value] || []
    selectedDistrict.value = list.length ? list[0].name : ''
    loadForecast()
}

async function loadForecast() {
    const list = provincesData[selectedProvince.value] || []
    const target = list.find(d => d.name === selectedDistrict.value) || list[0]
    if (!target) return

    loading.value = true
    error.value = ''

    const params = new URLSearchParams({
        latitude: target.lat,
        longitude: target.lon,
        daily: 'weather_code,temperature_2m_max,temperature_2m_min,wind_speed_10m_max',
        timezone: 'Asia/Bangkok',
    })

    try {
        const res = await fetch('https://api.open-meteo.com/v1/forecast?' + params)
        if (!res.ok) throw new Error('HTTP ' + res.status)
        const data = await res.json()
        const daily = data.daily

        forecast.value = daily.time.map((date, i) => ({
            date,
            ...formatDay(date),
            code: daily.weather_code[i],
            max: Math.round(daily.temperature_2m_max[i]),
            min: Math.round(daily.temperature_2m_min[i]),
            wind: Math.round(daily.wind_speed_10m_max[i]),
        }))
    } catch (e) {
        error.value = 'โหลดข้อมูลไม่สำเร็จ: ' + e.message
    } finally {
        loading.value = false
    }
}

onMounted(loadForecast)
</script>

<template>
    <div class="sky-wrapper">
        <!-- แถบเลือกจังหวัดและอำเภอ -->
        <div class="selector-bar">
            <v-select
                v-model="selectedProvince"
                label="จังหวัด"
                :items="provinceList"
                variant="solo"
                density="compact"
                hide-details
                class="glass-select"
                @update:model-value="onProvinceChange"
            ></v-select>

            <v-select
                v-model="selectedDistrict"
                label="อำเภอ"
                :items="districtList"
                variant="solo"
                density="compact"
                hide-details
                class="glass-select"
                @update:model-value="loadForecast"
            ></v-select>

            <button class="glass-btn" :disabled="loading" @click="loadForecast" title="รีเฟรช">
                <span :class="{ spin: loading }">↻</span>
            </button>
        </div>

        <!-- การ์ดพยากรณ์อากาศ 7 วัน สไตล์ Glassmorphism -->
        <section class="forecast-glass-card">
            <div class="glass-sheen"></div>

            <header class="card-header">
                <h1>7-Day Forecast</h1>
                <p class="location-line">
                    <span class="pin">📍</span>
                    <span>อ.{{ selectedDistrict }}, จ.{{ selectedProvince }}</span>
                    <span v-if="dateRangeText" class="dot">•</span>
                    <span v-if="dateRangeText">{{ dateRangeText }}</span>
                </p>
            </header>

            <div v-if="loading" class="status-msg">กำลังโหลดพยากรณ์อากาศ 7 วัน...</div>
            <div v-else-if="error" class="status-msg error-text">{{ error }}</div>

            <div v-else class="days-row">
                <div
                    v-for="(item, idx) in forecast"
                    :key="item.date"
                    class="day-col"
                    :class="{ 'with-divider': idx !== forecast.length - 1 }"
                >
                    <div class="day-name">{{ item.dayName }}</div>
                    <div class="day-num">{{ item.dayNum }}</div>

                    <div class="weather-icon">
                        {{ weatherIcon(item.code) }}
                    </div>

                    <div class="temp-max">{{ item.max }}°</div>
                    <div class="temp-min">{{ item.min }}°</div>

                    <div class="wind-row">
                        <span class="wind-icon">༄</span>
                        <span>{{ item.wind }} km/h</span>
                    </div>
                </div>
            </div>
        </section>
    </div>
</template>

<style scoped>
/* พื้นหลังโทนฟ้า-ม่วงอ่อนเหมือนภาพตัวอย่าง */
.sky-wrapper {
    min-height: 100vh;
    padding: 36px 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #b8c9ee 0%, #8fb3e8 50%, #9ab4e6 100%);
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

/* แถบเลือกจังหวัด/อำเภอ */
.selector-bar {
    width: 100%;
    max-width: 860px;
    display: flex;
    gap: 12px;
    margin-bottom: 18px;
    align-items: center;
}

.glass-select {
    flex: 1;
    max-width: 240px;
}

:deep(.glass-select .v-field) {
    background: rgba(255, 255, 255, 0.45) !important;
    backdrop-filter: blur(12px);
    border-radius: 14px !important;
    box-shadow: 0 4px 16px rgba(31, 68, 130, 0.12) !important;
    color: #16325c !important;
    font-weight: 600;
}

.glass-btn {
    width: 42px;
    height: 42px;
    border-radius: 14px;
    border: 1px solid rgba(255, 255, 255, 0.6);
    background: rgba(255, 255, 255, 0.4);
    backdrop-filter: blur(12px);
    color: #16325c;
    font-size: 20px;
    font-weight: bold;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s ease, transform 0.15s ease;
}

.glass-btn:hover:not(:disabled) {
    background: rgba(255, 255, 255, 0.65);
    transform: translateY(-1px);
}

.spin {
    display: inline-block;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

/* การ์ดกระจก 7-Day Forecast */
.forecast-glass-card {
    position: relative;
    width: 100%;
    max-width: 860px;
    padding: 32px 28px 34px;
    border-radius: 28px;
    overflow: hidden;
    color: #ffffff;
    background: linear-gradient(145deg, rgba(68, 132, 224, 0.85) 0%, rgba(56, 117, 209, 0.9) 100%);
    backdrop-filter: blur(22px);
    -webkit-backdrop-filter: blur(22px);
    border: 1.5px solid rgba(255, 255, 255, 0.55);
    box-shadow:
        0 24px 48px rgba(28, 69, 135, 0.32),
        inset 0 1px 2px rgba(255, 255, 255, 0.75),
        inset 0 -8px 20px rgba(135, 206, 250, 0.25);
}

/* แสงสะท้อนเฉียงบนกระจก */
.glass-sheen {
    position: absolute;
    top: -30%;
    right: -10%;
    width: 55%;
    height: 160%;
    background: linear-gradient(
        115deg,
        rgba(255, 255, 255, 0.24) 0%,
        rgba(255, 255, 255, 0.06) 45%,
        transparent 60%
    );
    transform: rotate(18deg);
    pointer-events: none;
}

.card-header {
    position: relative;
    z-index: 1;
    margin-bottom: 26px;
}

.card-header h1 {
    margin: 0 0 6px;
    font-size: 28px;
    font-weight: 700;
    letter-spacing: -0.3px;
    text-shadow: 0 2px 8px rgba(15, 45, 95, 0.2);
}

.location-line {
    margin: 0;
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 14px;
    color: rgba(255, 255, 255, 0.85);
    font-weight: 500;
}

.dot {
    opacity: 0.7;
}

/* ตาราง 7 คอลัมน์ */
.days-row {
    position: relative;
    z-index: 1;
    display: grid;
    grid-template-columns: repeat(7, 1fr);
}

.day-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 8px 6px;
    text-align: center;
    transition: transform 0.2s ease, background-color 0.2s ease;
    border-radius: 16px;
}

.day-col:hover {
    background: rgba(255, 255, 255, 0.1);
    transform: translateY(-3px);
}

.with-divider {
    position: relative;
}

.with-divider::after {
    content: '';
    position: absolute;
    right: 0;
    top: 12%;
    height: 76%;
    width: 1px;
    background: linear-gradient(
        to bottom,
        transparent,
        rgba(255, 255, 255, 0.22) 25%,
        rgba(255, 255, 255, 0.22) 75%,
        transparent
    );
}

.day-name {
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.6px;
    color: #ffffff;
}

.day-num {
    font-size: 13px;
    color: rgba(255, 255, 255, 0.75);
    margin-top: 2px;
}

.weather-icon {
    font-size: 46px;
    line-height: 1;
    margin: 18px 0 20px;
    filter: drop-shadow(0 6px 10px rgba(15, 40, 90, 0.25));
}

.temp-max {
    font-size: 28px;
    font-weight: 700;
    line-height: 1.1;
    color: #ffffff;
}

.temp-min {
    font-size: 17px;
    font-weight: 500;
    color: rgba(255, 255, 255, 0.72);
    margin-top: 4px;
}

.wind-row {
    margin-top: 16px;
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 11px;
    color: rgba(255, 255, 255, 0.78);
    white-space: nowrap;
}

.wind-icon {
    font-size: 13px;
    opacity: 0.85;
}

.status-msg {
    text-align: center;
    padding: 48px 0;
    font-size: 16px;
    color: rgba(255, 255, 255, 0.9);
}

.error-text {
    color: #ffd6d6;
}

/* รองรับหน้าจอมือถือ */
@media (max-width: 720px) {
    .days-row {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
    }
    .with-divider::after {
        display: none;
    }
    .day-col {
        background: rgba(255, 255, 255, 0.08);
        padding: 14px 8px;
    }
}
</style>