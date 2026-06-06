<script setup lang="ts">
import gsap from "gsap";
import { SplitText } from "gsap/SplitText";

gsap.registerPlugin(SplitText);

const STORAGE_KEY = "hero_seen_cards_v1";

const isClientReady = ref(false);

const hasSecondSceneInitialized = ref(false);

const heroReveal2El = ref<HTMLElement | null>(null);
const isHeroReveal2Visible = ref(false);
const isHeroReveal2Clickable = computed(
  () => isHeroReveal2Visible.value && !hasSecondSceneInitialized.value
);

let hintTween: GSAPTween | null = null;
let ctx: gsap.Context | null = null;

const hasCheckpoint = () => localStorage.getItem(STORAGE_KEY) === "1";
const saveCheckpoint = () => localStorage.setItem(STORAGE_KEY, "1");
const resetCheckpoint = () => localStorage.removeItem(STORAGE_KEY);

const pauseHint = () => hintTween?.pause();
const resumeHint = () => hintTween?.resume();

const stopInteractiveHint = () => {
  if (!heroReveal2El.value) return;
  hintTween?.kill();
  hintTween = null;
  gsap.set(heroReveal2El.value, { clearProps: "transform,filter" });
  heroReveal2El.value.removeEventListener("mouseenter", pauseHint);
  heroReveal2El.value.removeEventListener("mouseleave", resumeHint);
};

const startInteractiveHint = () => {
  if (!heroReveal2El.value || !isHeroReveal2Clickable.value) return;

  hintTween?.kill();
  hintTween = gsap.to(heroReveal2El.value, {
    keyframes: [
      { scale: 1.03, y: -2, filter: "drop-shadow(0 0 10px rgba(255,255,255,.35))", duration: 0.18 },
      { rotation: -1.2, duration: 0.08 },
      { rotation: 1.2, duration: 0.08 },
      { rotation: 0, scale: 1, y: 0, filter: "drop-shadow(0 0 0 rgba(0,0,0,0))", duration: 0.22 },
    ],
    repeat: -1,
    repeatDelay: 1.2,
    ease: "power2.out",
    overwrite: "auto",
    transformOrigin: "50% 50%",
  });

  heroReveal2El.value.addEventListener("mouseenter", pauseHint);
  heroReveal2El.value.addEventListener("mouseleave", resumeHint);
};

const applyCheckpointState = () => {
  stopInteractiveHint();

  hasSecondSceneInitialized.value = true;
  isHeroReveal2Visible.value = false;

  gsap.set(".hero-1, .hero-2, .hero-3", { opacity: 0, yPercent: 0, clearProps: "transform" });
  gsap.set(".hero-reveal-1", { opacity: 0, yPercent: 0 });
  gsap.set(".hero-reveal-2", { opacity: 0, yPercent: 0, clearProps: "transform,filter" });

  gsap.set(".hero-bg-1", { xPercent: -100 });
  gsap.set(".hero-bg-2", { xPercent: 0 });

  gsap.set(".hero-cards", { opacity: 1, pointerEvents: "auto" });
  gsap.set(".hero-cards > *", { yPercent: 0, opacity: 1 });

  gsap.set(".hero-after", { opacity: 1, yPercent: 0 });
};

const applyInitialState = () => {
  hasSecondSceneInitialized.value = false;
  isHeroReveal2Visible.value = false;
  stopInteractiveHint();

  gsap.set(".hero-1, .hero-2, .hero-3", { opacity: 0, clearProps: "transform" });
  gsap.set(".hero-reveal-1", { opacity: 0, yPercent: 0 });
  gsap.set(".hero-reveal-2", { opacity: 0, yPercent: 0, clearProps: "transform,filter" });

  gsap.set(".hero-bg-1", { xPercent: 0 });
  gsap.set(".hero-bg-2", { xPercent: -100 });

  gsap.set(".hero-cards > *", { yPercent: 20, opacity: 0 });
  gsap.set(".hero-cards", { opacity: 0, pointerEvents: "none" });

  gsap.set(".hero-after", { opacity: 0, yPercent: 10 });
};

const revealHeroText = (tl: GSAPTimeline, split: SplitText) => {
  tl.set(".hero-reveal-1", { opacity: 1 });
  tl.from(split.words, {
    duration: 0.6,
    yPercent: 100,
    opacity: 0,
    stagger: 0.1,
    ease: "expo.out",
  });
};

const removeFirstScene = (tl: GSAPTimeline, split: SplitText) => {
  tl.to(
    split.words,
    { yPercent: -100, opacity: 0, stagger: 0.06, ease: "expo.in" },
    "+=0.3"
  );

  tl.to(".hero-1, .hero-2, .hero-3", { opacity: 0, ease: "power3.in" }, "-=0.3");
};

const letsGetToBussiness = (tl: GSAPTimeline) => {
  tl.to(".hero-reveal-1", { yPercent: -100, opacity: 0, ease: "expo.in" }, "+=0.3");

  tl.to(
    ".hero-reveal-2",
    {
      opacity: 1,
      duration: 0.3,
      onStart: () => {
        isHeroReveal2Visible.value = true;
      },
    },
    "-=0.3"
  );
};

const slideToNewBackground = (tl: GSAPTimeline) => {
  tl.to(".hero-bg-1", {
    xPercent: -100,
    ease: "expo.inOut",
    onStart: () => {
      gsap.fromTo(".hero-bg-2", { xPercent: -100 }, { xPercent: 0, duration: 0.6, ease: "expo.inOut" });
    },
  });

  tl.to(".hero-main", { zIndex: 0 }, "-=0.3");
};

const shakeWords = (tl: GSAPTimeline) => {
  const split = SplitText.create(".hero-reveal-2", { type: "chars" });
  tl.fromTo(
    split.chars,
    { x: 0, y: 0 },
    {
      x: () => Math.random() * 20 - 10,
      y: () => Math.random() * 20 - 10,
      duration: 0.3,
      ease: "power2.inOut",
      stagger: 0.05,
      onComplete: () => {
        tl.to(split.chars, {
          yPercent: 100,
          duration: 0.3,
          opacity: 0,
          ease: "power2.inOut",
          stagger: 0.05,
        });
      },
    }
  );
};

const revealCards = (tl: GSAPTimeline) => {
  tl.to(".hero-reveal-2", { yPercent: -100, opacity: 0, ease: "expo.in" });

  tl.to(".hero-cards", { opacity: 1, duration: 0.2 }, "<");

  tl.to(".hero-cards > *", {
    yPercent: 0,
    opacity: 1,
    stagger: 0.15,
    duration: 0.6,
    ease: "power3.out",
    onStart: () => {
      gsap.set(".hero-cards", { pointerEvents: "auto" });
    },
  });
};

const showSecondScene = () => {
  if (!isHeroReveal2Clickable.value) return;

  saveCheckpoint();

  hasSecondSceneInitialized.value = true;
  stopInteractiveHint();

  const tl = gsap.timeline({ defaults: { ease: "power3.in", duration: 0.6 } });
  shakeWords(tl);
  revealCards(tl);
  tl.to(".hero-after", { opacity: 1, yPercent: 0, duration: 0.45, ease: "power3.out" }, "<0.15");
};

const cardEnter = (r: any) => {
  const el = r?.$el ?? r;
  if (!el) return;
  gsap.to(el, { scale: 1.05, y: -10, duration: 0.6, ease: "power3.out", overwrite: "auto" });
  gsap.to(el, { filter: "drop-shadow(0 20px 30px rgba(0,0,0,.55))", duration: 0.8, ease: "power2.out", overwrite: "auto" });
};

const cardLeave = (r: any) => {
  const el = r?.$el ?? r;
  if (!el) return;
  gsap.to(el, { scale: 1, y: 0, duration: 0.6, ease: "power3.out", overwrite: "auto" });
  gsap.to(el, { filter: "drop-shadow(0 10px 20px rgba(0,0,0,.35))", duration: 0.8, ease: "power2.out", overwrite: "auto" });
};

onMounted(() => {
  isClientReady.value = true;

  nextTick(() => {
    ctx = gsap.context(() => {
      if (hasCheckpoint()) {
        applyCheckpointState();
        return;
      }

      applyInitialState();

      const tl = gsap.timeline({ defaults: { ease: "power3.out", duration: 0.6 } });
      const heroRevealTxt = SplitText.create(".hero-reveal-1", { type: "words", mask: "words" });

      tl.from(".hero-1", {
        yPercent: 100,
        onStart: () => gsap.to(".hero-1", { opacity: 1, duration: 0.3 }),
      });

      SplitText.create(".hero-2", {
        type: "chars",
        mask: "chars",
        onSplit: (self) => {
          tl.to(".hero-2", { opacity: 1, duration: 0.1 });
          return tl.from(
            self.chars,
            { duration: 0.6, yPercent: 100, opacity: 0, stagger: 0.1, ease: "expo.out" },
            "-=0.3"
          );
        },
      });

      tl.from(".hero-3", { yPercent: 100, onStart: () => gsap.to(".hero-3", { opacity: 1, duration: 0.1 }) }, "-=0.3");

      revealHeroText(tl, heroRevealTxt);
      removeFirstScene(tl, heroRevealTxt);
      letsGetToBussiness(tl);
      tl.add(() => startInteractiveHint());
      slideToNewBackground(tl);
    });
  });
});

onBeforeUnmount(() => {
  stopInteractiveHint();
  ctx?.revert();
  ctx = null;
});
</script>

<template>
  <ClientOnly>
    <div v-show="isClientReady" class="hero-main z-50 w-screen h-screen relative overflow-hidden">
      <div class="hero-bg-1 bg-indigo-700 w-full top-0 left-0 h-full absolute z-0"></div>
      <div class="hero-bg-2 bg-neutral-800 w-full top-0 left-0 h-full absolute z-0 -translate-x-full"></div>

      <span class="hero-txt hero-1 bottom-6 left-6">Hello</span>
      <span class="hero-txt hero-2 top-6 right-6">It's</span>
      <span class="hero-txt hero-3 top-24 lg:top-36 right-6">Me</span>

      <div 
        :class="hasSecondSceneInitialized ? 'pointer-events-none' : 'pointer-events-auto'"
        class="absolute top-0 left-0 w-full h-full flex flex-col items-center justify-center"
      >
        <span class="text-black hero-reveal-1 opacity-0 font-bold text-2xl lg:text-5xl">
          It's nice to meet you finally..
        </span>

        <span
          ref="heroReveal2El"
          @click="showSecondScene"
          :class="isHeroReveal2Clickable ? 'cursor-pointer pointer-events-auto' : 'cursor-default pointer-events-none'"
          class="hero-reveal-2 text-2xl lg:text-6xl opacity-0 cursor-pointer select-none"
        >
          Let's get to business, right?
        </span>
      </div>

      <div
        class="hero-cards opacity-0 absolute-center pointer-events-none flex flex-col gap-4 lg:flex-row lg:gap-10 flex-nowrap items-center justify-center w-full lg:w-fit *:h-52 lg:*:h-72 px-6"
      >
        <HoverCard link="/about" label="About Me" />
        <HoverCard link="/work" label="Projects & Work" />
      </div>

      <div class="hero-after absolute left-1/2 -translate-x-1/2 bottom-10 opacity-0">
        <span class="text-neutral-200 text-sm lg:text-base">
          Welcome back — we’ll put a better post-intro scene here later.
        </span>
        <button class="mt-2 text-xs text-neutral-300 underline" @click="resetCheckpoint(); location.reload()">
          Reset intro
        </button>
      </div>
    </div>
  </ClientOnly>
</template>

<style scoped>
@reference "~assets/css/tailwind.css";

.hero-txt {
  @apply opacity-0 absolute text-black font-bold uppercase text-6xl lg:text-9xl;
}
</style>
