<template>
    <div class="col-12 iq-follow-request">
      <div
        class="
          iq-sub-card iq-sub-card-big
          d-flex
          align-items-center
          justify-content-between
        "
      >
        <div class="col-6 d-flex align-items-center">
          <img :src="message.avatar" class="col-2 profile-pic rounded-circle avatar-35" alt="" height="35" width="35" />
          <div class="ms-3">
            <h6 class="mb-0">{{ message.author }}</h6>
            <p class="mb-0">{{ message.sub }}</p>
          </div>
        </div>
        <div class="col-6 d-flex align-items-center justify-content-end">
          <a
            @click="markAsRead"
            class="me-3 btn btn-primary rounded"
            >Marquer comme lu</a
          >
        </div>
      </div>
    </div>
  </template>
  
  <script>
  import { mapMutations } from 'vuex'
  import axios from "axios";
  
  export default {
    name: "NewMessage",
    props: {
      message: {type: Object, default: () => {
        return {}
      }},
      index: {type: Number}
    },
    methods: {
      ...mapMutations({
        removeMessage: "REMOVE_MESSAGE"
      }),
  
      async markAsRead() {
        const response = await axios.get('/api/allchats', { params: { id: this.message.authorId }, withCredentials: true } );
  
        this.parseResponse(response);
      },
  
      parseResponse(response) {
        if (response.data.ok === false) {
          this.$toast.open({
            message: response.data.message,
            type: 'error',
          });
          return;
        }
  
        this.$toast.open({
          message: response.data.message,
          type: 'success',
        });
  
        this.removeMessage(this.index);
      }
    }
  }
  </script>
  