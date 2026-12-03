<script setup lang="ts">
import Post from './components/Post.vue'
import User from './components/User.vue'
import {ref,onMounted} from 'vue'

const posts = ref<{title:string,url:string}[]>([])
const users = ref<{name:string,email:string}[]>([])

onMounted(async () => {
    const res = await fetch('https://jsonplaceholder.typicode.com/photos');
    const data = await res.json();
    posts.value = data;
    
    const res2 = await fetch('https://jsonplaceholder.typicode.com/users');
    const data2 = await res2.json();
    users.value = data2;
})



</script>

<template>
    <div v-for="post in posts" :key="post.id">
        <Post :title="post.title" :image="post.url" />
    </div>
    <div v-for="user in users" :key="user.id">
        <User :name="user.name" :email="user.email" />
    </div>



</template>

