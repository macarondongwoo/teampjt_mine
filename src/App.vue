<template>
  <div id="app">

    <!-- 상단 메뉴 -->
    <HeaderBar
      @changeView="currentView = $event"
    />
    
    <main class="content">

      <!-- 화면 -->
      <HomeView
        v-if="currentView === 'home'"
        @changeView="currentView = $event"
      />


      <MapView v-if="currentView === 'map'" />

      <CalendarView v-if="currentView === 'calendar'" />

      <CommunityView v-if="currentView === 'community'" />

    </main>

    <!-- 항상 표시 -->
    <ChatBot />

    <!-- 필요할 때 사용할 모달 -->
    <PlaceModal v-if="showPlaceModal" />

    <PostModal v-if="showPostModal" />

  </div>
</template>

<script setup>
import { ref } from 'vue'

import HeaderBar from './components/HeaderBar.vue'
import ChatBot from './components/ChatBot.vue'
import PlaceModal from './components/PlaceModal.vue'
import PostModal from './components/PostModal.vue'

import HomeView from './views/HomeView.vue'
import MapView from './views/MapView.vue'
import CalendarView from './views/CalendarView.vue'
import CommunityView from './views/CommunityView.vue'

// 현재 화면
const currentView = ref('home')

// 모달 표시 여부
const showPlaceModal = ref(false)
const showPostModal = ref(false)
</script>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html,
body,
#app{
  width:100%;
  min-height:100vh;
}

#app{
  display:flex;
  flex-direction:column;
}

.content{
  flex:1;
  padding-top:20px;
}
</style>