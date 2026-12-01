<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';

interface LightboxProject {
    project_title: string;
    image?: string;
}

const props = defineProps<{
    projects: LightboxProject[];
}>();

const activeIndex = defineModel<number | null>({ default: null });

const zoom = ref(1);
const panX = ref(0);
const panY = ref(0);
const dragging = ref(false);
const dragStartX = ref(0);
const dragStartY = ref(0);
const panStartX = ref(0);
const panStartY = ref(0);

const activeProject = computed(() =>
    activeIndex.value === null ? null : props.projects[activeIndex.value]
);

let previousBodyOverflow = '';
let bodyLocked = false;

watch(activeIndex, (index) => {
    if (index === null) {
        if (bodyLocked) {
            document.body.style.overflow = previousBodyOverflow;
            bodyLocked = false;
        }
        return;
    }

    if (!bodyLocked) {
        previousBodyOverflow = document.body.style.overflow;
        document.body.style.overflow = 'hidden';
        bodyLocked = true;
    }
    resetView();
});

function resetView() {
    zoom.value = 1;
    panX.value = 0;
    panY.value = 0;
}

function close() {
    activeIndex.value = null;
    resetView();
}

function setZoom(nextZoom: number) {
    zoom.value = Math.min(4, Math.max(1, nextZoom));
    if (zoom.value === 1) {
        panX.value = 0;
        panY.value = 0;
    }
}

function zoomFromWheel(event: WheelEvent) {
    setZoom(zoom.value + (event.deltaY < 0 ? 0.25 : -0.25));
}

function startDrag(event: PointerEvent) {
    if (zoom.value <= 1) return;
    dragging.value = true;
    dragStartX.value = event.clientX;
    dragStartY.value = event.clientY;
    panStartX.value = panX.value;
    panStartY.value = panY.value;
    (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
}

function moveDrag(event: PointerEvent) {
    if (!dragging.value) return;
    panX.value = panStartX.value + event.clientX - dragStartX.value;
    panY.value = panStartY.value + event.clientY - dragStartY.value;
}

function stopDrag() {
    dragging.value = false;
}

function previousProject() {
    if (activeIndex.value === null) return;
    activeIndex.value =
        (activeIndex.value - 1 + props.projects.length) % props.projects.length;
    resetView();
}

function nextProject() {
    if (activeIndex.value === null) return;
    activeIndex.value = (activeIndex.value + 1) % props.projects.length;
    resetView();
}

function handleKeydown(event: KeyboardEvent) {
    if (activeIndex.value === null) return;
    if (event.key === 'Escape') close();
    if (event.key === 'ArrowLeft') previousProject();
    if (event.key === 'ArrowRight') nextProject();
    if (event.key === '+' || event.key === '=') setZoom(zoom.value + 0.25);
    if (event.key === '-') setZoom(zoom.value - 0.25);
    if (event.key === '0') resetView();
}

onMounted(() => window.addEventListener('keydown', handleKeydown));
onBeforeUnmount(() => {
    window.removeEventListener('keydown', handleKeydown);
    if (bodyLocked) {
        document.body.style.overflow = previousBodyOverflow;
        bodyLocked = false;
    }
});
</script>

<template>
    <Teleport to="body">
        <div
            v-if="activeProject"
            class="fixed inset-0 z-[9999] flex h-[100dvh] w-screen items-center justify-center overflow-hidden overscroll-contain bg-black/95 backdrop-blur"
            role="dialog"
            aria-modal="true"
            :aria-label="activeProject.project_title"
            @click.self="close"
        >
        <button
            type="button"
            class="absolute right-6 top-5 z-[2] h-11 w-11 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-[32px] leading-[40px] text-white"
            aria-label="Close image viewer"
            @click="close"
        >
            &times;
        </button>

        <button
            type="button"
            class="absolute bottom-20 left-5 z-[2] h-12 w-12 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-[38px] leading-[40px] text-white md:bottom-auto md:left-5 md:top-1/2 md:-translate-y-1/2"
            aria-label="Previous project"
            @click="previousProject"
        >
            &#8249;
        </button>

        <div
            class="flex h-[calc(100dvh-150px)] w-[calc(100vw-24px)] select-none items-center justify-center overflow-hidden touch-none md:h-[calc(100dvh-130px)] md:w-[calc(100vw-180px)]"
            :class="dragging ? 'cursor-grabbing' : 'cursor-zoom-in'"
            @wheel.prevent="zoomFromWheel"
            @pointerdown="startDrag"
            @pointermove="moveDrag"
            @pointerup="stopDrag"
            @pointercancel="stopDrag"
            @dblclick="resetView"
        >
            <img
                v-if="activeProject.image"
                class="pointer-events-none max-h-full max-w-full origin-center object-contain transition-transform duration-100 ease-out"
                :src="activeProject.image"
                :alt="activeProject.project_title"
                :style="{ transform: `translate(${panX}px, ${panY}px) scale(${zoom})` }"
                draggable="false"
            >
        </div>

        <button
            type="button"
            class="absolute bottom-20 right-5 z-[2] h-12 w-12 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-[38px] leading-[40px] text-white md:bottom-auto md:right-5 md:top-1/2 md:-translate-y-1/2"
            aria-label="Next project"
            @click="nextProject"
        >
            &#8250;
        </button>

        <div
            class="absolute bottom-6 left-1/2 z-[2] flex -translate-x-1/2 items-center gap-2.5 rounded-full bg-[#0C2C18]/95 px-3 py-2 text-white md:bottom-5"
            @click.stop
        >
            <button type="button" class="min-h-9 min-w-9 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-white" aria-label="Zoom out" @click="setZoom(zoom - 0.25)">-</button>
            <span class="min-w-[52px] text-center text-sm">{{ Math.round(zoom * 100) }}%</span>
            <button type="button" class="min-h-9 min-w-9 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-white" aria-label="Zoom in" @click="setZoom(zoom + 0.25)">+</button>
            <button type="button" class="min-h-9 min-w-14 cursor-pointer rounded-full border-0 bg-[#0C2C18]/95 text-white" aria-label="Reset zoom" @click="resetView">Reset</button>
        </div>
        </div>
    </Teleport>
</template>
