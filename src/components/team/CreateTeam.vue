<template>
    <main>
        <div class="form">
            <h1 class="page_title">Create Team</h1>
            <form @submit.prevent="create_team">
                <div class="form-field">
                    <label>Name</label>
                    <input v-model="form.name" @input="clearError('name')" type="text" />
                    <p v-if="errors.name" class="error">{{ errors.name[0] }}</p>
                </div>

                <div class="form-field">
                    <label>Description</label>
                    <input v-model="form.description" @input="clearError('description')" type="text" />
                </div>

                <div class="form-btns">
                    <button type="button" @click="router.back()" class="button back">←</button>
                    <button type="submit" class="button save">Create</button>
                </div>
            </form>
        </div>

        <ConfirmDialog
            v-model="showConfirm"
            :title="confirmCfg.title"
            :message="confirmCfg.message"
            :danger="confirmCfg.danger"
            :single-button="confirmSingleButton"
            @ok="confirmOk && confirmOk()"
            @cancel="confirmCancel && confirmCancel()"
        />
    </main>
</template>

<script setup>
    import { reactive, ref } from 'vue'
    import axios from 'axios'
    import { useRouter } from 'vue-router'
    import { usePopup  } from '../../stores/popup'
    import ConfirmDialog from '../partials/ConfirmDialog.vue'

    const router = useRouter()
    const form = reactive({
        name: '',
        description: ''
    })
    const { show } = usePopup()
    const errors = reactive({})
    const showConfirm = ref(false)
    const confirmCfg = ref({ title: '', message: '', danger: false })
    const confirmSingleButton = ref(false)

    let confirmOk = null
    let confirmCancel = null

    const clearError = (field) => {
        errors[field] = ''
    }

    function ask(message, title = 'Are you sure?', danger = false) {
        if (showConfirm.value) {
            confirmCancel?.()
            confirmOk = null
            confirmCancel = null
            showConfirm.value = false
        }

        confirmSingleButton.value = false
        confirmCfg.value = { title, message, danger }
        showConfirm.value = true

        return new Promise(resolve => {
            confirmOk = () => {
                showConfirm.value = false
                confirmSingleButton.value = false
                confirmOk = null
                confirmCancel = null
                resolve(true)
            }

            confirmCancel = () => {
                showConfirm.value = false
                confirmSingleButton.value = false
                confirmOk = null
                confirmCancel = null
                resolve(false)
            }
        })
    }

    const create_team = async () => {
        const ok = await ask('', 'Are you sure you want to create this team?')

        if (!ok) {
            return
        }

        const formData = new FormData()
        formData.append('name', form.name)
        formData.append('description', form.description)

        try {
            await axios.post('/create_team', formData, {
                headers: { 'Content-Type': 'multipart/form-data' }
            })

            show('Team created!', 'success')
            setTimeout(() => {
                window.location.href = '/dashboard'
            }, 500)
        } catch (error) {
            if (error.response?.status === 422 && error.response.data.errors) {
                Object.assign(errors, error.response.data.errors)
                const firstField = Object.keys(error.response.data.errors)[0]
                const firstError = error.response.data.errors[firstField][0]
                show(firstError, 'error')
            } else {
                console.error('❌ Server error: ', error)
            }
        }
    }
</script>

<style scoped>
    @import '../../assets/styles/forms.css';
</style>