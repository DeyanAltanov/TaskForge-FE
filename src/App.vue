<template>
  <div v-if="authStore.checked" class="layout">
    <Nav @open-thread="openThread" @unread-conversations="updateUnread" />

    <main class="content">
      <router-view />
    </main>

    <div v-if="hiddenChatWindows.length" class="chat_bubbles_stack">
      <div v-for="win in hiddenChatWindows" :key="win.id" class="chat_bubble_wrap"
        :class="{ 'has-unread': unreadConversationIds.has(String(win.conversationId)) }" >
        <button type="button" class="chat_bubble_btn"
          :title="[win.otherUser?.first_name, win.otherUser?.last_name].filter(Boolean).join(' ')"  @click="restoreChatWindow(win.id)">
          <img
            v-if="win.otherUser?.profile_picture"
            :src="win.otherUser.profile_picture"
            class="chat_bubble_avatar"
            alt=""
          >
          <div v-else class="chat_bubble_fallback">
            {{ getInitials(win.otherUser) }}
          </div>
        </button>

        <div class="chat_bubble_tooltip">
          {{ win.otherUser?.first_name }} {{ win.otherUser?.last_name }}
        </div>

        <button type="button" class="chat_bubble_close" @click.stop="closeChatWindow(win.id)">×</button>
      </div>
    </div>

    <div v-if="visibleChatWindows.length" class="chat_windows_dock">
    <ChatWindow
      v-for="(win, index) in visibleChatWindows"
      :key="win.id"
      :model-value="true"
      :conversation-id="win.conversationId"
      :class="{ 'has-unread': unreadConversationIds.has(String(win.conversationId)) }"
      :other-user="win.otherUser"
      :minimized="win.minimized"
      :window-index="index"
      @update:modelValue="val => { if (!val) closeChatWindow(win.id) }"
      @minimize="minimizeChatWindow(win.id)"
      @restore="restoreChatWindow(win.id)"
    />
    </div>

    <Footer />
  </div>

  <Popup v-if="popup.text" :text="popup.text" :type="popup.type" />
</template>

<script setup>
  import { onMounted, onBeforeUnmount, ref, computed, watch } from 'vue'
  import { useRouter } from 'vue-router'
  import { useAuthStore } from './stores/auth'
  import { usePopup } from './stores/popup'
  import Nav from './components/partials/Nav.vue'
  import Popup from './components/partials/Popup.vue'
  import Footer from './components/partials/Footer.vue'
  import ChatWindow from './components/partials/ChatWindow.vue'

  const authStore = useAuthStore()
  const router = useRouter()
  const { popup } = usePopup()

  const chatWindows = ref([])
  const unreadConversationIds = ref(new Set())
  const chatWindowLimit = ref(window.innerWidth >= 1280 ? 2 : 1)

  function updateUnread(ids) {
    unreadConversationIds.value = new Set(ids.map(String))
  }

  function syncChatLayout() {
    chatWindowLimit.value = window.innerWidth >= 1280 ? 2 : 1
  }

  watch(() => authStore.user?.id, () => {
    chatWindows.value = []
    unreadConversationIds.value = new Set()
  })

  onMounted(() => window.addEventListener('resize', syncChatLayout))
  onBeforeUnmount(() => window.removeEventListener('resize', syncChatLayout))
  let chatWindowSeq = 0

  const visibleChatWindows = computed(() => {
    return chatWindows.value.slice(-chatWindowLimit.value)
  })

  const hiddenChatWindows = computed(() => {
    return chatWindows.value.slice(0, -chatWindowLimit.value)
  })

  function openThread(payload) {
    if (!payload?.conversation_id) return

    const existingIndex = chatWindows.value.findIndex(
      w => String(w.conversationId) === String(payload.conversation_id)
    )

    if (existingIndex !== -1) {
      const existing = chatWindows.value[existingIndex]
      existing.otherUser = payload.other_user ?? existing.otherUser
      existing.minimized = false

      chatWindows.value.splice(existingIndex, 1)
      chatWindows.value.push(existing)
      return
    }

    chatWindows.value.push({
      id: ++chatWindowSeq,
      conversationId: payload.conversation_id,
      otherUser: payload.other_user ?? null,
      minimized: false
    })
  }

  function closeChatWindow(id) {
    chatWindows.value = chatWindows.value.filter(w => w.id !== id)
  }

  function minimizeChatWindow(id) {
    const win = chatWindows.value.find(w => w.id === id)
    if (!win) return
    win.minimized = true
  }

  function restoreChatWindow(id) {
    const index = chatWindows.value.findIndex(w => w.id === id)
    if (index === -1) return

    const win = chatWindows.value[index]
    win.minimized = false

    chatWindows.value.splice(index, 1)
    chatWindows.value.push(win)
  }

  function getInitials(user) {
    if (!user) return '?'

    const first = user.first_name?.[0] ?? ''
    const last = user.last_name?.[0] ?? ''

    const val = `${first}${last}`.trim()
    return val || '?'
  }

  onMounted(() => {
    window.addEventListener('navigate', (event) => {
      router.push(event.detail)
    })
  })
</script>
