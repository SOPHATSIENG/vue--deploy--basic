<template>
    <div>
        <PostCard
            v-for="post in posts"
            :key="post.id"
            :id="post.id"
            :title="post.title"
            :nblike="post.nblike"
            @like="increasNblike"
        />
    </div>
</template>

<script setup>

    import { ref } from 'vue'
    import PostCard from './PostCard.vue';


    const increasNblike = (payload) => {
        posts.value.forEach(post => {
            if (post.id === payload.id){
                post.nblike++;
            }
        })
    }
    const posts = ref ([
        {
            id:1, 
            title: "Bong Slanh oun",
            nblike: 2
        },
        {
            id:2, 
            title: "Bong min slanh oun",
            nblike: 2
        },
        {
            id:3, 
            title: "Welcome cambodai",
            nblike: 2
        },
    ])
</script>

<style lang="scss" scoped>

</style>