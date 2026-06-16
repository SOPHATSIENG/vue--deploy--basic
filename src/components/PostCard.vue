<template>
    <div class="py-8 px-12 border">
        <h2>{{ title }}</h2>
        <p>Likes: {{ nblike }}</p>
        <button @click="handlelike()" class="bg-gray-200 px-4 py-2 rounded"> like 
        </button>
    </div>
</template>

<script setup>
    import { defineProps, defineEmits } from 'vue';

    const props = defineProps({
        id: {
            type: Number,
            required: true
        },
        title: {
            type: String,
            required: true
        },
        nblike: {
            type: Number,
            required: true
        },
    })

    const emit = defineEmits(["like"]);
    const handlelike = () => {
        emit("like", {id: props.id});
    }
</script>

<style lang="scss" scoped>

</style>