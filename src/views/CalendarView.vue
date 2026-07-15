<template>
  <main class="calendar-page">

    <h1>축제 캘린더</h1>

    <p class="description">
      날짜를 선택하면 해당 날짜의 축제를 확인할 수 있습니다.
    </p>

    <!-- 날짜 선택 -->
    <div class="calendar-box">
      <label for="festival-date">날짜 선택</label>

      <input
        id="festival-date"
        type="date"
        v-model="selectedDate"
      />
    </div>

    <!-- 축제 목록 -->
    <section class="festival-list">

      <h2>{{ selectedDate || "날짜를 선택하세요." }}</h2>

      <div
        class="festival-card"
        v-for="festival in filteredFestivals"
        :key="festival.id"
      >

        <h3>{{ festival.name }}</h3>

        <p>📍 {{ festival.location }}</p>

        <p>📅 {{ festival.date }}</p>

        <button @click="showFestival(festival)">
          자세히 보기
        </button>

      </div>

      <p
        v-if="filteredFestivals.length === 0"
        class="empty"
      >
        해당 날짜의 축제가 없습니다.
      </p>

    </section>

  </main>
</template>

<script setup>
import { computed, ref } from "vue"

const selectedDate = ref("")

const festivals = ref([
  {
    id: 1,
    name: "서울 불꽃축제",
    location: "여의도",
    date: "2026-10-10"
  },
  {
    id: 2,
    name: "한강 페스티벌",
    location: "뚝섬",
    date: "2026-08-20"
  },
  {
    id: 3,
    name: "야시장 축제",
    location: "광장시장",
    date: "2026-07-15"
  }
])

const filteredFestivals = computed(() => {

  if (!selectedDate.value) {
    return festivals.value
  }

  return festivals.value.filter(
    festival => festival.date === selectedDate.value
  )

})

function showFestival(festival){

  alert(
    `${festival.name}\n\n장소 : ${festival.location}\n날짜 : ${festival.date}`
  )

}
</script>

<style scoped>

.calendar-page{

    padding:30px;

}

.description{

    color:#666;

    margin-bottom:20px;

}

.calendar-box{

    display:flex;

    gap:15px;

    align-items:center;

    margin-bottom:30px;

}

.calendar-box input{

    padding:8px;

}

.festival-list{

    display:grid;

    gap:20px;

}

.festival-card{

    border:1px solid #ddd;

    border-radius:10px;

    padding:20px;

    background:white;

}

.festival-card button{

    margin-top:10px;

    padding:8px 15px;

    cursor:pointer;

}

.empty{

    text-align:center;

    color:#888;

    margin-top:30px;

}

</style>