<template>
  <Teleport to="body">
    <aside v-if="modelValue" class="chat_drawer" role="dialog" aria-modal="false" aria-label="Chats" @keydown.esc="close">
      <header class="chat_header">
        <h2>Chats</h2>
        <button type="button" aria-label="Close chats" @click="close">×</button>
      </header>

      <div class="chat_search">
        <label for="chat-contact">Find a teammate</label>
        <input id="chat-contact" ref="searchInput" v-model="search" maxlength="80" placeholder="Search by name…" autocomplete="off">
        <button type="button" :aria-pressed="groupMode" @click="toggleGroup">{{ groupMode ? 'Cancel group' : 'New group' }}</button>
      </div>

      <form v-if="groupMode" class="chat_group" @submit.prevent="createGroup">
        <label for="chat-group-title">Group name</label>
        <input id="chat-group-title" v-model="groupTitle" maxlength="80" placeholder="Name this group">
        <p>Find and select 2–12 teammates.</p>
        <div class="chat_chips">
          <button v-for="user in selected" :key="user.id" type="button" @click="toggleSelected(user)" :aria-label="'Remove ' + nameOf(user)">
            {{ nameOf(user) }} ×
          </button>
        </div>
        <button type="submit" class="chat_primary" :disabled="busy || selected.length < 2 || !groupTitle.trim()">Create group</button>
      </form>

      <p v-if="error" class="chat_error" role="status">{{ error }}</p>

      <section v-if="search.trim()" class="chat_scroll" aria-label="Teammate search results">
        <p v-if="search.trim().length < 2">Enter at least 2 characters.</p>
        <p v-else-if="searching">Searching…</p>
        <p v-else-if="!results.length">No matching teammates.</p>
        <button v-for="user in results" :key="user.id" type="button" class="chat_row"
          :aria-pressed="groupMode ? selected.some(item => item.id === user.id) : undefined"
          :disabled="busy" @click="groupMode ? toggleSelected(user) : openDm(user)">
          <img v-if="user.profile_picture" :src="user.profile_picture" alt="">
          <span>
            <strong>{{ nameOf(user) }}</strong>
            <small v-if="onlineIds.has(user.id)">Online</small>
          </span>
        </button>
      </section>

      <section v-else-if="!groupMode" class="chat_scroll" aria-label="Chat list">
        <p v-if="!conversations.length && !availableOnline.length">No chats yet. Search for a teammate to get started.</p>
        <button v-for="chat in conversations" :key="chat.id" type="button" class="chat_row" @click="openConversation(chat)">
          <img v-if="chat.other_user?.profile_picture" :src="chat.other_user.profile_picture" alt="">
          <span v-else class="chat_avatar" aria-hidden="true">{{ chatTitle(chat).slice(0, 1) }}</span>
          <span class="chat_text">
            <strong>{{ chatTitle(chat) }}</strong>
            <small>{{ chat.last_message?.body || (chat.last_message?.has_image ? 'Image' : 'New conversation') }}</small>
          </span>
          <span v-if="chat.unread_count" class="chat_unread" :aria-label="chat.unread_count + ' unread'">{{ chat.unread_count }}</span>
        </button>
        <button v-if="hasMore" type="button" :disabled="loadingList" @click="loadConversations(true)">Load more chats</button>
        <p v-if="availableOnline.length" class="chat_subheading">Online teammates</p>
        <button v-for="user in availableOnline" :key="user.id" type="button" class="chat_row" :disabled="busy" @click="openDm(user)">
          <img v-if="user.profile_picture" :src="user.profile_picture" alt="">
          <span><strong>{{ nameOf(user) }}</strong><small>Online</small></span>
        </button>
      </section>
    </aside>
  </Teleport>
</template>

<script setup>
import axios from 'axios'
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useAuthStore } from '../../stores/auth'

const props = defineProps({ modelValue: Boolean })
const emit = defineEmits(['update:modelValue', 'unread', 'open-thread', 'unread-conversations'])
const auth = useAuthStore()
const search = ref('')
const searchInput = ref(null)
const results = ref([])
const conversations = ref([])
const online = ref([])
const searching = ref(false)
const loadingList = ref(false)
const busy = ref(false)
const error = ref('')
const groupMode = ref(false)
const groupTitle = ref('')
const selected = ref([])
const hasMore = ref(false)
const onlineIds = computed(() => new Set(online.value.map(u => u.id)))
const availableOnline = computed(() => online.value.filter(u => !conversations.value.some(c => c.other_user?.id === u.id)))
const nameOf = u => u?.name || [u?.first_name, u?.last_name].filter(Boolean).join(' ') || 'Member'
const chatTitle = c => c.type === 'group' ? c.title || 'Group chat' : nameOf(c.other_user)
let page = 1
let searchGeneration = 0
let authGeneration = 0
let searchTimer
let listTimer
let presenceTimer

function close() { emit('update:modelValue', false) }

function toggleGroup() {
  error.value = ''
  groupMode.value = !groupMode.value
  groupTitle.value = ''
  selected.value = []
  searchInput.value?.focus()
}

function toggleSelected(user) {
  if (selected.value.some(item => item.id === user.id)) {
    selected.value = selected.value.filter(item => item.id !== user.id)
  } else if (selected.value.length < 12) {
    selected.value = [...selected.value, user]
  }
}

async function loadConversations(more = false) {
  if (!auth.user?.id || document.hidden || loadingList.value) return
  const token = authGeneration
  loadingList.value = true
  const next = more ? page + 1 : 1
  try {
    const { data } = await axios.get('/chat/conversations', { params: { page: next } })
    if (token !== authGeneration) return
    if (error.value === 'Could not load chats. Retrying…') error.value = ''
    const arr = Array.isArray(data.conversations) ? data.conversations : []
    if (more) {
      const known = new Set(conversations.value.map(c => c.id))
      conversations.value = [...conversations.value, ...arr.filter(c => !known.has(c.id))]
    } else {
      const known = new Set(arr.map(c => c.id))
      conversations.value = page > 1 ? [...arr, ...conversations.value.filter(c => !known.has(c.id))] : arr
    }
    if (more || page === 1) {
      page = next
      hasMore.value = Boolean(data.has_more)
    }
    emit('unread', Boolean(data.has_unread))
    emit('unread-conversations', data.unread_conversation_ids ?? [])
  } catch {
    if (token === authGeneration && props.modelValue && !conversations.value.length) error.value = 'Could not load chats. Retrying…'
  } finally {
    if (token === authGeneration) loadingList.value = false
  }
}

async function presence() {
  if (!auth.user?.id || document.hidden) return
  const token = authGeneration
  try {
    await axios.post('/online/ping')
    if (!props.modelValue || token !== authGeneration) return
    const { data } = await axios.get('/online/my-teams')
    if (token === authGeneration) online.value = Array.isArray(data.online) ? data.online : []
  } catch {
    // Presence is optional; the chats and search still work.
  }
}

watch(search, value => {
  const token = ++searchGeneration
  clearTimeout(searchTimer)
  results.value = []
  searching.value = false
  const q = value.trim()
  if (q.length < 2) return
  searching.value = true
  searchTimer = setTimeout(async () => {
    try {
      const { data } = await axios.get('/chat/contacts', { params: { q } })
      if (token === searchGeneration) results.value = data.users ?? []
    } catch {
      if (token === searchGeneration) error.value = 'Could not search teammates. Try again.'
    } finally {
      if (token === searchGeneration) searching.value = false
    }
  }, 250)
})

function openConversation(chat) {
  const user = chat.type === 'group' ? { first_name: chatTitle(chat), group: true } : chat.other_user
  emit('open-thread', { conversation_id: chat.id, other_user: user })
  if (window.matchMedia('(max-width: 839px)').matches) close()
}

async function openDm(user) {
  if (busy.value) return
  const token = authGeneration
  busy.value = true
  error.value = ''
  try {
    const { data } = await axios.post('/chat/dm', { user_id: user.id })
    if (token !== authGeneration) return
    openConversation({ id: data.conversation_id, other_user: user })
    search.value = ''
    loadConversations()
  } catch (e) {
    if (token === authGeneration) error.value = e.response?.data?.message || 'Could not start chat.'
  } finally {
    if (token === authGeneration) busy.value = false
  }
}

async function createGroup() {
  if (busy.value || selected.value.length < 2 || !groupTitle.value.trim()) return
  const token = authGeneration
  busy.value = true
  error.value = ''
  const title = groupTitle.value.trim()
  try {
    const { data } = await axios.post('/chat/groups', { title, user_ids: selected.value.map(user => user.id) })
    if (token !== authGeneration) return
    openConversation({ id: data.conversation_id, type: 'group', title })
    groupMode.value = false
    selected.value = []
    groupTitle.value = ''
    search.value = ''
    loadConversations()
  } catch (e) {
    if (token === authGeneration) error.value = e.response?.data?.message || 'Could not create group.'
  } finally {
    if (token === authGeneration) busy.value = false
  }
}

function stopPolling() {
  clearInterval(listTimer)
  clearInterval(presenceTimer)
}

watch(() => auth.user?.id, userId => {
  ++authGeneration
  ++searchGeneration
  clearTimeout(searchTimer)
  stopPolling()
  loadingList.value = busy.value = searching.value = false
  conversations.value = online.value = results.value = selected.value = []
  groupMode.value = false
  groupTitle.value = search.value = error.value = ''
  page = 1
  hasMore.value = false
  emit('unread', false)
  emit('unread-conversations', [])
  if (userId) {
    loadConversations()
    presence()
    listTimer = setInterval(loadConversations, 6500)
    presenceTimer = setInterval(presence, 20000)
  }
}, { immediate: true })

watch(() => props.modelValue, async open => {
  document.body.classList.toggle('chat-drawer-open', open)
  error.value = ''
  if (open) {
    loadConversations()
    presence()
    await nextTick()
    searchInput.value?.focus()
  } else {
    search.value = ''
    groupMode.value = false
    selected.value = []
  }
})

onMounted(() => window.addEventListener('taskforge:chat-updated', loadConversationsNow))
function loadConversationsNow() { loadConversations() }
onBeforeUnmount(() => {
  ++authGeneration
  ++searchGeneration
  stopPolling()
  clearTimeout(searchTimer)
  window.removeEventListener('taskforge:chat-updated', loadConversationsNow)
  document.body.classList.remove('chat-drawer-open')
})
</script>
