<template>
  <section v-if="modelValue" class="cw_root" :class="[{ minimized }, 'cw_root_' + windowIndex]" :aria-label="title">
    <header class="cw_header">
      <button v-if="minimized" type="button" class="cw_title" @click="emit('restore')">{{ title }}</button>
      <strong v-else class="cw_title">{{ title }}</strong>
      <div class="cw_tools">
        <button v-if="!minimized" type="button" aria-label="Minimize chat" @click="emit('minimize')">−</button>
        <button type="button" aria-label="Close chat" @click="emit('update:modelValue', false)">×</button>
      </div>
    </header>

    <template v-if="!minimized">
      <div ref="msgScroll" class="cw_messages" role="log" aria-label="Messages">
        <button v-if="hasOlder" type="button" class="cw_older" :disabled="loading" @click="pull('older')">Load earlier messages</button>
        <p v-if="!messages.length && !error" class="cw_empty">{{ loading ? 'Loading…' : 'Start the conversation.' }}</p>
        <article v-for="m in messages" :key="m.id" class="cw_msg" :class="{ mine: isMine(m) }">
          <img v-if="m.has_image" :src="imageUrl(m.id)" class="cw_image" alt="Image attached to message" loading="lazy">
          <div v-if="m.body" class="cw_text">{{ m.body }}</div>
          <div class="cw_meta">
            <span v-if="otherUser?.group && !isMine(m)">{{ m.sender_name || 'Member' }} · </span>
            <time :datetime="m.created_at">{{ fmtTime(m.created_at) }}</time>
            <span v-if="isMine(m) && !otherUser?.group"> · {{ m.seen_at ? 'Seen' : m.delivered_at ? 'Delivered' : 'Sent' }}</span>
          </div>
        </article>
      </div>
      <p v-if="error" class="cw_error" role="status">{{ error }}</p>
      <div v-if="attachment" class="cw_attachment">
        <img :src="attachment.preview" alt="Image to send">
        <button type="button" @click="removeAttachment">Remove image</button>
      </div>
      <div v-if="showEmoji" class="cw_emojis" aria-label="Emoji picker">
        <button v-for="emoji in emojis" :key="emoji" type="button" @click="addEmoji(emoji)">{{ emoji }}</button>
      </div>
      <form class="cw_composer" @submit.prevent="send">
        <input ref="fileInput" type="file" hidden accept="image/jpeg,image/png,image/webp,image/gif" @change="pick">
        <button type="button" aria-label="Attach an image" title="Attach an image" @click="fileInput?.click()">📎</button>
        <button type="button" aria-label="Emoji" :aria-expanded="showEmoji" @click="showEmoji = !showEmoji">☺</button>
        <input ref="composer" v-model="draft" aria-label="Message" maxlength="2000" autocomplete="off" placeholder="Message…" @paste="paste">
        <button type="submit" class="cw_send" aria-label="Send message" :disabled="sending || (!draft.trim() && !attachment)">
            <i class="fa-solid fa-chevron-right"></i>
        </button>
      </form>
    </template>
  </section>
</template>

<script setup>
import axios from 'axios'
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { useAuthStore } from '../../stores/auth'

const props = defineProps({
  modelValue: Boolean,
  conversationId: [Number, String],
  otherUser: Object,
  minimized: Boolean,
  windowIndex: Number,
})
const emit = defineEmits(['update:modelValue', 'minimize', 'restore'])
const auth = useAuthStore()
const title = computed(() => {
  const u = props.otherUser
  return u?.name || [u?.first_name, u?.last_name].filter(Boolean).join(' ') || 'Chat'
})
const messages = ref([])
const draft = ref('')
const error = ref('')
const msgScroll = ref(null)
const composer = ref(null)
const fileInput = ref(null)
const attachment = ref(null)
const loading = ref(false)
const sending = ref(false)
const hasOlder = ref(false)
const showEmoji = ref(false)
const emojis = ['😀', '🙂', '😂', '👍', '🙌', '❤️', '🔥', '✅']
const supported = new Set(['image/jpeg', 'image/png', 'image/webp', 'image/gif'])
let timer
let generation = 0
let lastSeen = 0

const endpoint = () => '/chat/conversations/' + props.conversationId
const imageUrl = id => axios.getUri({ url: endpoint() + '/messages/' + id + '/image' })
const isMine = msg => String(msg.sender_id) === String(auth.user?.id)

function fmtTime(value) {
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return ''
  return date.toLocaleString([], { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' })
}

function removeAttachment() {
  if (attachment.value) URL.revokeObjectURL(attachment.value.preview)
  attachment.value = null
}

function attach(file) {
  if (!file) return
  if (!supported.has(file.type) || file.size > 4 * 1024 * 1024) {
    error.value = 'Use a JPEG, PNG, GIF or WebP under 4 MB.'
    return
  }
  removeAttachment()
  attachment.value = { file, preview: URL.createObjectURL(file) }
  error.value = ''
}

function pick(event) {
  attach(event.target.files?.[0])
  event.target.value = ''
}

function paste(event) {
  const file = [...(event.clipboardData?.files ?? [])].find(item => item.type.startsWith('image/'))
  if (!file) return
  event.preventDefault()
  attach(file)
}

function addEmoji(emoji) {
  if ((draft.value + emoji).length <= 2000) draft.value += emoji
  showEmoji.value = false
  composer.value?.focus()
}

function coveredByDrawer() {
  return window.matchMedia('(max-width: 839px)').matches &&
    document.body.classList.contains('chat-drawer-open')
}

async function markSeen(id, token) {
  if (coveredByDrawer()) return
  if (props.minimized || document.hidden || !id || id <= lastSeen || token !== generation) return
  await axios.post(endpoint() + '/seen', { through_id: id })
  if (token !== generation) return
  lastSeen = id
  window.dispatchEvent(new Event('taskforge:chat-updated'))
}

async function pull(mode = 'new') {
  if (coveredByDrawer()) return
  if (loading.value || !props.conversationId || props.minimized || document.hidden) return
  const token = generation
  const scroll = msgScroll.value
  const oldHeight = scroll?.scrollHeight ?? 0
  const oldTop = scroll?.scrollTop ?? 0
  const nearBottom = !scroll || oldHeight - oldTop - scroll.clientHeight < 100
  const first = messages.value[0]?.id
  const last = messages.value.at(-1)?.id
  loading.value = true
  try {
    const params = mode === 'older' && first ? { before_id: first } : mode === 'new' && last ? { after_id: last } : {}
    const { data } = await axios.get(endpoint() + '/messages', { params })
    if (token !== generation) return
    if (error.value === 'Could not load messages. Retrying…') error.value = ''
    const received = Array.isArray(data.messages) ? data.messages : []
    const all = new Map(messages.value.map(m => [m.id, m]))
    received.forEach(m => all.set(m.id, m))
    for (const receipt of data.receipts ?? []) {
      const current = all.get(receipt.id)
      if (current) Object.assign(current, receipt)
    }
    messages.value = [...all.values()].sort((a, b) => a.id - b.id)
    if (!last || mode === 'older') hasOlder.value = Boolean(data.has_more)
    await nextTick()
    if (token !== generation) return
    if (scroll && mode === 'older') scroll.scrollTop = oldTop + scroll.scrollHeight - oldHeight
    else if (scroll && (!last || nearBottom)) scroll.scrollTop = scroll.scrollHeight
    if ((mode === 'new' && nearBottom) || !last) {
      await markSeen(messages.value.at(-1)?.id, token)
    }
  } catch {
    if (token === generation && !messages.value.length) error.value = 'Could not load messages. Retrying…'
  } finally {
    if (token === generation) loading.value = false
  }
}

async function send() {
  if (!props.conversationId || sending.value || (!draft.value.trim() && !attachment.value)) return
  const token = generation
  const body = draft.value
  const image = attachment.value
  const form = new FormData()
  form.append('body', body.trim())
  if (image) form.append('image', image.file)
  sending.value = true
  error.value = ''
  try {
    const { data } = await axios.post(endpoint() + '/messages', form)
    if (token !== generation) return
    // Do not jump the polling cursor past any earlier incoming messages.
    if (draft.value === body) draft.value = ''
    if (attachment.value === image) removeAttachment()
    if (msgScroll.value) msgScroll.value.scrollTop = msgScroll.value.scrollHeight
    window.dispatchEvent(new Event('taskforge:chat-updated'))
    if (data?.message?.id) await pull()
  } catch (e) {
    if (token === generation) error.value = e.response?.data?.message || 'Message not sent. Try again.'
  } finally {
    if (token === generation) sending.value = false
  }
}

watch(() => [props.conversationId, props.modelValue, auth.user?.id], () => {
  ++generation
  clearInterval(timer)
  messages.value = []
  hasOlder.value = false
  draft.value = ''
  removeAttachment()
  error.value = ''
  loading.value = false
  sending.value = false
  lastSeen = 0
  if (props.modelValue && props.conversationId && auth.user?.id) {
    pull()
    timer = setInterval(pull, 3000)
  }
}, { immediate: true })
watch(() => props.minimized, minimized => { if (!minimized) pull() })

onBeforeUnmount(() => {
  ++generation
  clearInterval(timer)
  removeAttachment()
})
</script>
