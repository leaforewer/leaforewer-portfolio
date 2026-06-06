<script setup lang="ts">
import gsap from 'gsap';
import Draggable from "gsap/Draggable";
import InertiaPlugin from "gsap/InertiaPlugin";

gsap.registerPlugin(Draggable, InertiaPlugin);

const isOpen = ref(false);
const navigation = ref<HTMLElement | null>(null);
const menuDrawer = ref<HTMLElement | null>(null);

const toggleMenu = () => {
    if (isOpen.value) {
        closeMenu();
    } else {
        openMenu();
    }
    isOpen.value = !isOpen.value;
}

const openMenu = () => {
    if (!navigation.value) return;

    const nav = navigation.value;
    const links = nav.querySelectorAll("a");

    gsap.killTweensOf([nav, links, ".ico-1", ".ico-2"]);

    gsap.set(links, { opacity: 0, scale: 0.7 });

    const tl = gsap.timeline({ defaults: { ease: "power3.inOut" } });

    tl.to(nav, {
        duration: 0.45,
        width: "auto",
    });

    tl.to(".ico-2", { duration: 0.25, rotation: -45, y: -4 }, "<0.05");
    tl.to(".ico-1", { duration: 0.25, rotation: 45, y: 4 }, "<");

    tl.to(links, {
        duration: 0.28,
        stagger: 0.08,
        y: 0,
        opacity: 1,
        scale: 1,
        ease: "power3.out",
    }, ">-0.05");
};

const closeMenu = () => {
    if (!navigation.value) return;

    const nav = navigation.value;
    const links = nav.querySelectorAll("a");

    gsap.killTweensOf([nav, links, ".ico-1", ".ico-2"]);

    const tl = gsap.timeline({ defaults: { ease: "power3.inOut" } });

    tl.to(links, {
        duration: 0.18,
        stagger: { from: "end", each: 0.07 },
        opacity: 0,
        scale: 0.4,
        ease: "power2.inOut",
    });

    tl.to(".ico-2", { duration: 0.25, rotation: 0, y: 0 }, "<0.05");
    tl.to(".ico-1", { duration: 0.25, rotation: 0, y: 0 }, "<");

    tl.to(nav, {
        duration: 0.35,
        width: "0px",
    }, ">-0.05");
};


onMounted(async () => {
    await nextTick();
    if (!menuDrawer.value) return;
    const bounds = menuDrawer.value.getBoundingClientRect();
    const drawerSnapLocation = {
        x: bounds.left,
        y: bounds.top,
        width: bounds.width,
        height: bounds.height,
    };
    const snapThreshold = 250;

    Draggable.create(menuDrawer.value, {
        type: "x,y",
        bounds: window,
        inertia: true,
        cursor: "grab",
        activeCursor: "grabbing",
        onDragStart() {
            closeMenu();
        },

        onDragEnd() {
            const isInSnapRange =
                Math.abs(this.x - drawerSnapLocation.x) < snapThreshold &&
                Math.abs(this.y - drawerSnapLocation.y) < snapThreshold;

            if (isInSnapRange) {
                gsap.to(this.target, {
                    duration: 0.5,
                    x: drawerSnapLocation.x,
                    y: drawerSnapLocation.y,
                    ease: "elastic.out(1, 0.5)",
                });
            }
        },

        onThrowComplete() {
            const isInSnapRange =
                Math.abs(this.x - drawerSnapLocation.x) < snapThreshold &&
                Math.abs(this.y - drawerSnapLocation.y) < snapThreshold;

            if (isInSnapRange) {
                gsap.to(this.target, {
                    duration: 0.5,
                    x: drawerSnapLocation.x,
                    y: drawerSnapLocation.y,
                    ease: "elastic.out(1, 0.5)",
                });
            }
        },
    });
});
</script>
<template>
    <div ref="menuDrawer" class="dragger-wrapper w-max fixed top-4 left-4 z-50">
        <div ref="navContainer" class="nav-container">
            <div
                class="select-none bg-neutral-200 rounded-full pl-6 p-2 h-12 lg:h-16 flex items-center flex-nowrap whitespace-nowrap gap-1">
                <div class="logo max-w-[3ch] text-xl lg:max-w-full overflow-hidden lg:text-4xl font-bold shrink-0 pr-3 lg:pr-2">Leaforewer</div>
                <nav ref="navigation" class="
                    navigation
                    flex items-center flex-nowrap gap-1 h-full flex-1 overflow-hidden
                    *:bg-white *:h-full *:flex *:items-center *:px-2 lg:*:px-4 *:rounded-full *:shrink-0 *:text-sm lg:*:text-base *:font-medium
                    *:transition-colors *:tracking-wide w-0">
                    <a class="hover:bg-neutral-100" href="/work">Work</a>
                    <a class="hover:bg-neutral-100" href="/manifesto">Manifesto</a>
                    <a class="hover:bg-neutral-100" href="/contact">Contact</a>
                </nav>
                <div @click="toggleMenu"
                    class="menu-icon cursor-pointer hover:bg-neutral-400 bg-neutral-300 aspect-square h-full rounded-full relative flex items-center justify-center shrink-0">
                    <div class="ico-1 w-4 lg:w-5 h-0.5 lg:h-[3px] rounded-full bg-black absolute top-3 lg:top-5"></div>
                    <div class="ico-2 w-4 lg:w-5 h-0.5 lg:h-[3px] rounded-full bg-black absolute top-5 lg:top-7"></div>
                </div>
            </div>
        </div>
    </div>
</template>