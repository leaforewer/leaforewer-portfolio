<script setup lang="ts">
import gsap from 'gsap';
import { ScrollSmoother } from 'gsap/ScrollSmoother';
import "~/assets/css/tailwind.css";

gsap.registerPlugin(ScrollSmoother);
</script>
<template>
    <Navigation />
    <slot/>
</template>