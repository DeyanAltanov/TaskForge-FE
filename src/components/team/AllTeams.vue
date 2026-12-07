<template>
    <main>
        <h1 class="page_title">All Teams</h1>
        <div class="multiselect form edit_team">
            <div class="team_left">
                <Multiselect
                    v-model="form.team"
                    :options="teams"
                    label="name"
                    track-by="id"
                    placeholder="Select team"
                    @input="teamError = ''"
                />
                <p v-if="teamError" class="error" style="margin: 3px;">{{ teamError }}</p>
            </div>
            <div id="profile_card_buttons">
                <button @click="editTeam" class="button block w-full text-left px-4 py-2 hover:bg-gray-100">Edit</button>
            </div>
        </div>
        <div v-if="form.team" class="team_overview">
            <div v-if="isLoadingOverview" class="loading_block">
                Loading...
            </div>
            <template v-else>
                <section class="team_section">
                    <h2 class="section_title">Tasks</h2>
                    <table v-if="teamTasks.length" class="team_table">
                        <thead>
                            <tr>
                                <th>Created at</th>
                                <th>Title</th>
                                <th>Status</th>
                                <th>Priority</th>
                                <th>Assigned to</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr v-for="task in teamTasks" :key="task.id">
                                <td>{{ formatDate(task.created_at) }}</td>
                                <td>{{ task.title }}</td>
                                <td>{{ task.status_label }}</td>
                                <td>{{ task.priority }}</td>
                                <td>
                                    {{
                                        task.assigned_to
                                            ? `${task.assigned_to.first_name} ${task.assigned_to.last_name}`
                                            : 'Unassigned'
                                    }}
                                </td>
                            </tr>
                        </tbody>
                    </table>
                    <p v-else class="empty_state">No tasks for this team.</p>
                </section>
                <section class="team_section">
                    <h2 class="section_title">Users</h2>
                    <table v-if="teamMembers.length" class="team_table">
                        <thead>
                            <tr>
                                <th>Name</th>
                            </tr>
                        </thead>

                        <tbody>
                            <tr v-for="member in teamMembers" :key="member.id">
                                <td>{{ member.first_name }} {{ member.last_name }}</td>
                            </tr>
                        </tbody>
                    </table>

                    <p v-else class="empty_state">No members in this team.</p>
                </section>
            </template>
        </div>
    </main>
</template>
<script setup>
    import { ref, onMounted, watch } from 'vue'
    import axios from 'axios'
    import Multiselect from 'vue-multiselect'
    import { useRouter } from 'vue-router'

    const teams = ref([])
    const users = ref([])
    const teamError = ref('')
    const router = useRouter()
    const teamTasks = ref([])
    const teamMembers = ref([])
    const isLoadingOverview = ref(false)

    const form = ref({
        team: null
    })

    onMounted(async () => {
        try {
            const response = await axios.get('/all_teams')
            teams.value = response.data.teams
            users.value = response.data.users
        } catch (err) {
            console.error('❌ Error loading data: ', err)
        }
    })

    function editTeam() {
        if (!form.value.team) {
            teamError.value = 'Please select a team!'
            return
        }

        teamError.value = ''
        router.push({ name: 'edit_team', params: { id: form.value.team.id } })
    }

    function formatDate(dateString) {
        if (!dateString) return ''

        const date = new Date(dateString)

        return date.toLocaleString('en-GB', {
            day: '2-digit',
            month: 'short',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
        })
    }

    watch(() => form.value.team, async (team) => {
        teamTasks.value = []
        teamMembers.value = []

        if (!team) {
            return
        }

        isLoadingOverview.value = true

        try {
            const response = await axios.get(`/team-overview/${team.id}`)
            teamTasks.value = response.data.tasks || []
            teamMembers.value = response.data.members || []
        } catch (err) {
            console.error('❌ Error loading team overview: ', err)
        } finally {
            isLoadingOverview.value = false
        }
    })
</script>
<style scoped>
    @import '../../assets/styles/forms.css';

    .edit_team{
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .team_left{
        position:relative;
        flex:1;
    }

    .team_left .error{
        position: absolute;
        top: 100%;
        left: 27%;
        margin-top: 4px;
        white-space: nowrap;
    }

    .team_overview{
        margin-top: 50px;
    }

    .team_section{
        margin-top: 35px;
    }

    .section_title{
        margin-bottom: 15px;
        color: #2d2aa7;
        font-size: 28px;
        font-weight: 700;
    }

    .team_table{
        width: 100%;
        border-collapse: collapse;
        background: white;
    }

    .team_table th,
    .team_table td{
        padding: 14px 16px;
        border-bottom: 1px solid #d7d2ff;
        text-align: left;
    }

    .team_table th{
        color: #2d2aa7;
        font-weight: 700;
    }

    .empty_state{
        margin-top: 10px;
        color: #666;
    }

    .loading_block{
        margin-top: 20px;
        font-size: 18px;
        color: #666;
    }
</style>