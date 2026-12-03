<script setup lang="ts">
import { ref } from 'vue'
import BaseIcon from '@/components/base/BaseIcon.vue'
import SectionHeading from '@/components/base/SectionHeading.vue'
import PhotoLightbox from '@/components/gallery/PhotoLightbox.vue'
import { eventConfig } from '@/config/event'
import { vReveal } from '@/directives/reveal'

const { celebrant, gallery } = eventConfig
const activeIndex = ref<number | null>(null)

</script>

<template>
  <section
    v-if="gallery.length"
    id="gallery"
    class="section gallery"
    aria-labelledby="gallery-title"
  >
    <div class="container">
      <SectionHeading
        heading-id="gallery-title"
        eyebrow="Sugar, smiles & little moments"
        :title="`Our Little Sweetheart`"
        :subtitle="`A peek into ${celebrant.name}'s magical first year. Tap any photo to view it larger.`"
      />

      <ul class="gallery__grid" role="list">
        <li v-for="(photo, index) in gallery" :key="photo.src" v-reveal>
          <button
            type="button"
            class="gallery__item"
            :aria-label="`View photo: ${photo.caption ?? photo.alt}`"
            @click="activeIndex = index"
          >
            <img
              :src="photo.src"
              :alt="photo.alt"
              :width="photo.width"
              :height="photo.height"
              :style="{ aspectRatio: `${photo.width} / ${photo.height}` }"
              class="gallery__image"
              loading="lazy"
              decoding="async"
            />
            <span class="gallery__overlay" aria-hidden="true">
              <span class="gallery__expand">
                <BaseIcon name="expand" :size="14" :stroke-width="2.2" />
              </span>
            </span>
          </button>
        </li>
      </ul>
    </div>

    <PhotoLightbox v-model:index="activeIndex" :photos="gallery" />
  </section>
</template>

<style scoped>
.gallery__grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  align-items: start;
  gap: 12px;
  margin: 0;
  padding: 0;
  list-style: none;
}

/* An odd-sized album opens with one full-width portrait, followed by pairs. */
.gallery__grid > li:first-child:nth-last-child(odd) {
  grid-column: 1 / -1;
}

.gallery__item {
  position: relative;
  display: block;
  width: 100%;
  padding: 7px;
  overflow: hidden;
  border: 1px solid #ebd7e7;
  border-radius: 18px;
  background: #fffdf9;
  box-shadow: var(--shadow-card);
  cursor: zoom-in;
  -webkit-tap-highlight-color: transparent;
  transition:
    transform 0.25s var(--ease-out),
    box-shadow 0.25s ease;
}

.gallery__item:active {
  transform: scale(0.97);
}

.gallery__image {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 12px;
  transition: transform 0.6s var(--ease-out);
}

.gallery__overlay {
  position: absolute;
  right: 12px;
  bottom: 12px;
  pointer-events: none;
}

.gallery__expand {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 28px;
  height: 28px;
  margin-left: auto;
  border-radius: 50%;
  color: var(--color-berry-dark);
  background: rgba(255, 255, 255, 0.9);
}

@media (hover: hover) {
  .gallery__item:hover {
    box-shadow: 0 24px 40px -20px rgba(122, 52, 95, 0.6);
    transform: translateY(-3px);
  }

  .gallery__item:hover .gallery__image {
    transform: scale(1.05);
  }
}
</style>
