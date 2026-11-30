<script setup lang="ts">
import AppContainer from '@/components/primitives/AppContainer.vue'
import AppSection from '@/components/primitives/AppSection.vue'
import type { TestimonialContent } from '@/types/content'

interface Props {
  content: TestimonialContent
  tone?: 'default' | 'raised' | 'ink'
}

const { content, tone = 'raised' } = defineProps<Props>()
</script>

<template>
  <AppSection :tone="tone">
    <AppContainer class="max-w-3xl">
      <figure>
        <blockquote class="border-l-4 border-accent pl-6">
          <p
            v-for="(paragraph, index) in content.paragraphs"
            :key="index"
            class="leading-7 text-ink"
            :class="{ 'mt-4': index > 0 }"
          >
            {{ paragraph }}
          </p>
        </blockquote>
        <figcaption class="mt-6 text-sm text-ink-muted">
          <cite class="not-italic font-semibold text-ink">{{ content.attribution }}</cite>
          <span v-if="content.role">, {{ content.role }}</span>
        </figcaption>
      </figure>
    </AppContainer>
  </AppSection>
</template>
