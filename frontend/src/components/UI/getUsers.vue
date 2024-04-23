<template>
    <div class="iq-top-navbar">
        <div class="iq-navbar-custom">
            <nav class="navbar navbar-expand-lg navbar-light p-0">

                <div class="iq-navbar-logo d-flex justify-content-between">
                    <router-link to="/">
                        <a>
                            <span>Social Network</span>
                        </a>
                    </router-link>
                    <div class="iq-menu-bt align-self-center">
                        <div class="wrapper-menu">
                            <div class="main-circle">
                                <i class="ri-menu-line"></i>
                            </div>
                        </div>
                    </div>
                </div>

                <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
                    data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent"
                    aria-label="Toggle navigation">
                    <i class="ri-menu-3-line"></i>
                </button>

                <div class="collapse navbar-collapse" id="navbarSupportedContent">
                    <ul class="navbar-nav ms-auto navbar-list gap-1">
                        <li>
                            <router-link to="/">
                                <a to="/" class="d-flex align-items-center">
                                    <i class="ri-home-line"></i>
                                </a>
                            </router-link>
                        </li>

                        <li>
                            <router-link to="/">
                                <a class="d-flex align-items-center" @click="toggleDiv">
                                    <i class="ri-group-line"></i>
                                </a>
                            </router-link>

                            <div v-if="showDiv" class="sub-drop sub-drop-large dropdown-menu show"
                                aria-labelledby="group-drop" data-bs-popper="none">
                                <div class="card shadow-none m-0">
                                    <div class="card-header d-flex justify-content-between bg-primary">
                                        <div class="header-title">
                                            <h5 class="mb-0 text-white">All Users</h5>
                                        </div>
                                        <small class="badge bg-light text-dark">{{ users.length }}</small>
                                    </div>
                                    <div class="card-body p-0">
                                        <div class="iq-friend-request">
                                            <div class="iq-sub-card iq-sub-card-big d-flex align-items-center justify-content-between"
                                                v-for="user in users" :key="user.id">
                                                <div class="d-flex align-items-center">
                                                    <!-- Affichage du prénom et du nom de famille -->
                                                    <h6 class="mb-0 ">{{ user.first_name }} {{ user.last_name }}</h6>
                                                </div>
                                                <div class="d-flex align-items-center">
                                                    <a href="javascript:void();"
                                                        class="me-3 btn btn-primary rounded">Confirm</a>
                                                    <a href="javascript:void();"
                                                        class="me-3 btn btn-secondary rounded">Delete Request</a>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </li>

                        <li class="nav-item dropdown">
                            <nav-drop-down :menuAttr="requestDD" :requests="getRequests"></nav-drop-down>
                        </li>

                        <li class="nav-item dropdown">
                            <account-drop-down :accountAttr="accountDD"></account-drop-down>
                        </li>
                    </ul>
                </div>
            </nav>
        </div>
    </div>
</template>

<script>
import NavDropDown from "./NavDropDown.vue"
import AccountDropDown from "./AccountDropDown.vue"
import { mapGetters } from 'vuex'
export default {
    components: {
        NavDropDown,
        AccountDropDown
    },
    name: "TopBar",
    data() {
        return {
            requestDD: {
                id: "follow-drop",
                icon: "ri-notification-4-line",
                title: "All Notifications",
            },
            accountDD: {
                id: "",
                name: "",
            },
            showDiv: false, // Nouvelle propriété pour contrôler la visibilité de la div
        }
    },
    computed: {
        ...mapGetters({
            getRequests: 'requests',
        })
    },
    created() {
        const data = this.getUserData();

        this.accountDD.id = data.id
        this.accountDD.name = `${data.firstName} ${data.lastName}`
    },
    methods: {
        async toggleDiv() {
            this.showDiv = !this.showDiv; // Inverse la valeur de showDiv pour afficher/masquer la div
            if (this.showDiv) {
                try {
                    const response = await fetch('/api/users');
                    if (!response.ok) {
                        throw new Error('Erreur lors de la récupération des utilisateurs');
                    }
                    const usersData = await response.json();
                    this.users = usersData;
                } catch (error) {
                    console.error('Erreur:', error);
                    // Gérer l'erreur ici, par exemple, afficher un message à l'utilisateur
                }
            }
        }
    }
};
</script>

<style></style>