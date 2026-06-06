<script setup lang="ts">
import gsap from "gsap";
import Dither from "./Effects/Dither.vue";

const props = defineProps({
  label: { type: String, required: true },
  link: { type: String, required: true },
  shadow: { type: Boolean, default: true },
  hoverScale: { type: Number, default: 1.05 },
  hoverLift: { type: Number, default: -10 },
  hoverDuration: { type: Number, default: 0.6 },
  shadowDuration: { type: Number, default: 0.8 },
  baseShadow: { type: Number, default: 0.5 },
  hoverShadow: { type: Number, default: 0.9 },
});

const emit = defineEmits<{
  (e: "click"): void;
  (e: "hover", isHovering: boolean): void;
}>();

const cardRef = ref<any>(null);
const el = () => (cardRef.value?.$el as HTMLElement) ?? (cardRef.value as HTMLElement) ?? null;

let setScale: ((v: number) => void) | null = null;
let setY: ((v: number) => void) | null = null;
let setShadow: ((v: number) => void) | null = null;

const applyFilter = (target: HTMLElement) => {
  target.style.filter =
    "drop-shadow(0 14px 28px rgba(0,0,0,var(--sh))) drop-shadow(0 2px 0 rgba(255,255,255,.10))";
};

onMounted(() => {
  const target = el();
  if (!target) return;

  gsap.set(target, {
    transformOrigin: "50% 50%",
    willChange: "transform,filter",
  });

  setScale = gsap.quickTo(target, "scale", {
    duration: props.hoverDuration,
    ease: "power3.out",
    overwrite: "auto",
  });

  setY = gsap.quickTo(target, "y", {
    duration: props.hoverDuration,
    ease: "power3.out",
    overwrite: "auto",
  });

  if (props.shadow) {
    gsap.set(target, { "--sh": props.baseShadow } as any);
    applyFilter(target);

    setShadow = gsap.quickTo(target, "--sh", {
      duration: props.shadowDuration,
      ease: "power2.out",
      overwrite: "auto",
    }) as any;
  }
});

onBeforeUnmount(() => {
  const target = el();
  if (target) gsap.killTweensOf(target);
});

const mouseEnter = () => {
  emit("hover", true);
  const target = el();
  if (!target) return;

  setScale?.(props.hoverScale);
  setY?.(props.hoverLift);
  setShadow?.(props.hoverShadow);
};

const mouseLeave = () => {
  emit("hover", false);
  const target = el();
  if (!target) return;

  setScale?.(1);
  setY?.(0);
  setShadow?.(props.baseShadow);
};

const mouseDown = () => {
  const target = el();
  if (!target) return;

  setScale?.(Math.max(1, props.hoverScale - 0.02));
  setY?.(props.hoverLift + 2);
  setShadow?.(Math.max(props.baseShadow, props.hoverShadow - 0.1));
};

const mouseUp = () => {
  setScale?.(props.hoverScale);
  setY?.(props.hoverLift);
  setShadow?.(props.hoverShadow);
};

const onClick = () => emit("click");
</script>

<template>
  <NuxtLink
    :to="props.link"
    ref="cardRef"
    class="relative w-full h-full rounded-[60px] squircle overflow-hidden aspect-[4/3] select-none"
    @mouseenter="mouseEnter"
    @mouseleave="mouseLeave"
    @pointerdown="mouseDown"
    @pointerup="mouseUp"
    @pointercancel="mouseLeave"
    @click="onClick"
  >
    <Dither
      :wave-speed="0.05"
      :wave-frequency="3"
      :wave-amplitude="0.3"
      :wave-color="[0.5, 0.5, 0.5]"
      :color-num="4"
      :pixel-size="2"
      :disable-animation="false"
      :enable-mouse-interaction="true"
      :mouse-radius="1"
    />

    <span :style="`view-transition-name: header-${props.label.toLowerCase().replace(/ & /g, '-').replace(/ /g, '-')};`" class="absolute-center z-10 text-neutral-100 rounded-xl px-4 py-2 font-semibold whitespace-nowrap">
      {{ props.label }}
    </span>
  </NuxtLink>
</template>
