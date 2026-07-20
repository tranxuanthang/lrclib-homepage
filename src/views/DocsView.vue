<template>
  <div class="min-h-screen py-6 px-2 mx-auto w-full max-w-screen-sm">
    <div class="text-sm mb-8">
      <router-link to="/" class="text-indigo-400 hover:text-indigo-500 active:text-indigo-700 transition flex items-center uppercase gap-2 dark:text-slate-400 dark:hover:text-slate-300 dark:active:text-slate-200">
        <ArrowLeft />
        <span>Back to home</span>
      </router-link>
    </div>

    <div class="prose prose-indigo dark:prose-invert">
      <Suspense>
        <Comark :markdown="content" :components="components" />
      </Suspense>
    </div>
  </div>
</template>

<script setup>
import { ArrowLeft } from 'mdue'
import { Comark } from '@comark/vue'
import ApiBlock from '../components/ApiBlock.vue'
import content from '@/docs/api.md?raw'

const components = { 'api-block': ApiBlock }
</script>
