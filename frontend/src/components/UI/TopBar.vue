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

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
          aria-controls="navbarSupportedContent" aria-label="Toggle navigation">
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
            <!-- </router-link> -->

            <li class="nav-item dropdown">
              <!-- <router-link to="/"> -->
              <a href="#" class="d-flex align-items-center" @click="toggleDiv">
                <i class="ri-group-line"></i>
              </a>
              <!-- </router-link> -->

              <div v-if="showDiv" class="sub-drop sub-drop-large dropdown-menu show" aria-labelledby="group-drop"
                data-bs-popper="none">
                <div class="card shadow-none m-0" style="height: 45vh">
                  <div class="card-header d-flex justify-content-between bg-primary">
                    <div class="header-title">
                      <h5 class="mb-0 text-white">All Users</h5>
                    </div>
                    <small class="badge bg-light text-dark">{{ users.length }}</small>
                  </div>
                  <div class="card-body p-0" style=" overflow: auto;height: 500px;scrollbar-width: none;">
                    <div class="iq-friend-request">
                      <div class="iq-sub-card iq-sub-card-big d-flex align-items-center justify-content-between"
                        v-for="user in users" :key="user.id">
                        <div class="d-flex align-items-center">
                          <img :src="`http://localhost:4000/images/${user.avatar_url}`" alt="Avatar"
                            class="col-2 profile-pic rounded-circle avatar-35" height="35" width="35">
                          <div class="ms-3">
                            <h6 class="mb-0 ">{{ user.first_name }} {{ user.last_name }}</h6>
                          </div>
                        </div>
                        <div class="d-flex align-items-center">
                          <router-link :to="`/user/${user.id}`">
                            <a href="javascript:void();" class="me-3 btn btn-primary rounded">Follow</a>
                          </router-link>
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
import axios from 'axios';
import NavDropDown from "./NavDropDown.vue";
import AccountDropDown from "./AccountDropDown.vue";
import { mapGetters } from 'vuex';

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
      showDiv: false,
      users: []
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
    ...mapGetters({
      getUser: 'auth/user',
    }),
    getUserData() {
      return this.getUser();
    },
    async toggleDiv() {
      try {
        const response = await axios.get('api/users', {
          withCredentials: true // Inclure les cookies dans la requête
        });
        this.users = response.data;
      } catch (error) {
        console.error('Erreur:', error);
        // Gérer l'erreur ici, par exemple, afficher un message à l'utilisateur
      }
      this.showDiv = !this.showDiv;
    },
  },
};
</script>