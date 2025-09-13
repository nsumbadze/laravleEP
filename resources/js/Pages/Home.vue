<script setup>
import { Head } from '@inertiajs/vue3';
import { ref } from 'vue';

defineProps({
    appName: String,
});

const count = ref(0);
</script>

<template>
    <Head :title="appName" />

    <main class="flex min-h-screen flex-col items-center justify-center gap-4">
        <h1 class="text-3xl font-bold">{{ appName }}</h1>

        <button class="rounded border px-4 py-2 hover:bg-gray-100" @click="count++">
            Clicks: {{ count }}
        </button>
    </main>
</template>
