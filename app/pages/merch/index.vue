<template>
    <main class="catalog">
        <h1 class="align-center">Мерч</h1>
        <p class="text-l">
            Задонать у банку monobank — і ми надішлемо тобі подарунок Новою
            Поштою.
        </p>
        <p>
            Цей мерч створили резиденти NU31. Ми самі користуємося цими речами
            вдома й у майстерні. Усі донати йдуть на потреби київського
            хакерспейсу.
        </p>
        <div class="products margin-bottom-l">
            <NuxtLink
                v-for="product in products"
                :key="product.slug"
                :to="`/merch/${product.slug}`"
                class="tile"
                @click="
                    trackEvent('button_click', {
                        button: 'merch_get',
                        slug: product.slug,
                    })
                "
            >
                <div class="img-container">
                    <img
                        v-if="product.cover"
                        :src="product.cover"
                        :alt="product.name"
                    />
                </div>
                <div class="title-container">
                    <h2>{{ product.name }}</h2>
                    <div class="offer">
                        <span>Донат {{ formatPrice(product.priceUah) }}</span>
                        <span class="button primary">Отримати</span>
                    </div>
                </div>
            </NuxtLink>
        </div>
    </main>
</template>

<script setup lang="ts">
import { definePageMeta, useRuntimeConfig, useSeoMeta } from '#imports'
import { onMounted } from 'vue'
import { MERCH_PRODUCTS as products, formatPrice } from '~~/shared/merch'
import { trackEvent } from '~~/app/utils/track'

definePageMeta({ layout: 'landing' })

// Link previews in chats; image and url must be absolute.
const baseUrl = useRuntimeConfig().public.baseUrl
const previewDescription =
    'Мерч Київського Хакерспейсу NU31. Донат на банку — і подарунок їде до вас.'
useSeoMeta({
    title: 'Мерч | NU31',
    description: previewDescription,
    ogType: 'website',
    ogSiteName: 'HACKER SPACE NU31',
    ogTitle: 'Мерч NU31',
    ogDescription: previewDescription,
    ogUrl: `${baseUrl}/merch`,
    ogImage: products[0] ? `${baseUrl}${products[0].cover}` : undefined,
    twitterCard: 'summary_large_image',
})

onMounted(() => {
    trackEvent('page_view', { page: 'merch' })
})
</script>

<style scoped>
.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 320px), 1fr));
    max-width: 880px;
    margin: 32px auto;
    gap: 16px;
}

.catalog .products .tile {
    display: flex;
    flex-direction: column;
    width: auto;
    height: auto;
    margin: 0;
}

.catalog .tile:hover {
    border-color: var(--accent);
}

.products .title-container {
    display: flex;
    flex-direction: column;
    flex: 1;
    gap: 16px;
}

.products .title-container h2 {
    font-size: 18px;
    margin: 0;
    padding: 0;
}

.offer {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 8px;
    margin-top: auto;
}
</style>
