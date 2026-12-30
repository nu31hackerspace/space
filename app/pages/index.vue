<template>
    <main class="content">
        <h2>Хто ми?</h2>
        <p class="margin-bottom-l">
            <strong>NU31HackerSpace</strong>
            - простір і майстерня в Києві де перетинаються технології, культура
            і мистецтво. Це місце підтримується спільнотою творчих людей,
            інноваторів та ентузіастів технологій. Ми створюємо середовище, де
            можна експериментувати, навчатися та реалізовувати свої найсміливіші
            ідеї. Важливим аспектом спільноти є обмін досвідом і навчання, тому
            в NU31 часто відбуваються воркшопи, майстер-класи та проходять курси
            на різні тематики. Обладнання майстерні (3Д принтер, фрезер,
            інструменти для роботи з деревом і металом та навіть музичне і
            студійне обладнання) доступне для витілення як спільних так і
            особистих проектів. Простір відкритий для всіх членів спільноти та
            просто для зустрічей з однодумцями, тож заходьте в гості :)
        </p>

        <h2>Найближчі події</h2>
        <div class="contain margin-bottom-l">
            <ClientOnly>
                <gancio-events
                    baseurl="https://events.nu31.space"
                    show_recurrent="true"
                    sidebar="false"
                    theme="dark"
                />
            </ClientOnly>

            <div class="button-container align-center">
                <a
                    class="button primary align-center"
                    href="https://events.nu31.space/"
                    @click="
                        trackEvent('button_click', {
                            button: 'landing_all_events',
                        })
                    "
                >
                    Всі події
                </a>
            </div>
        </div>

        <div class="grey-block align-center margin-bottom-l">
            <h2>Доєднуйтесь до спільноти</h2>
            <img
                src="/img/kyivhs.svg"
                alt="Kyiv HackerSpace Community"
                class="community-logo"
            />
            <!-- prettier-ignore -->
            <p class="text-l">Ми тусимо на <a href="https://discord.gg/BffGr2tpub" target="_blank" rel="noopener noreferrer" @click="trackEvent('button_click', { button: 'landing_join_discord' })">Discord сервері Kyiv HackerSpace Community</a>, доєднуйтесь, домовляйтесь і заходьте в гості :)</p>
        </div>

        <div v-if="merchProducts.length > 0">
            <h2>Мерч</h2>
            <div class="tiles-list">
                <NuxtLink
                    v-for="product in merchProducts"
                    :key="product.slug"
                    :to="`/merch/${product.slug}`"
                    class="tile"
                    @click="
                        trackEvent('button_click', {
                            button: 'landing_merch_tile',
                            slug: product.slug,
                        })
                    "
                >
                    <div class="img-container">
                        <img
                            v-if="product.cover"
                            :src="product.cover"
                            :alt="product.name"
                            loading="lazy"
                        />
                    </div>
                    <div class="title-container">
                        <h3>{{ product.name }}</h3>
                        <p>Донат ₴{{ product.priceUah }}</p>
                    </div>
                </NuxtLink>
            </div>
            <div class="clearfix margin-bottom-l"></div>
        </div>

        <div>
            <h2>Медіа про нас</h2>
            <div class="tiles-list">
                <a
                    v-for="post in mediaPosts"
                    :key="post.sourceUrl"
                    :href="post.sourceUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="tile"
                    @click="
                        trackEvent('button_click', {
                            button: 'landing_media_tile',
                            url: post.sourceUrl,
                        })
                    "
                >
                    <div class="img-container">
                        <img
                            :src="post.imageUrl"
                            :alt="post.title"
                            loading="lazy"
                        />
                    </div>
                    <div class="title-container">
                        <h3>{{ post.title }}</h3>
                    </div>
                </a>
            </div>
            <div class="clearfix margin-bottom-l"></div>
        </div>

        <div
            id="Donate"
            class="grey-block align-center margin-bottom-l"
        >
            <h2>Підтримайте нас</h2>
            <p>
                NU31HackerSpace є некомерційною громадською організацією і існує
                завдяки підтримці всіх небайдужих.
            </p>
            <p>
                Ваша підтримка допомагає нам розвивати хакерспейс та створювати
                нові можливості для спільноти.
            </p>
            <div class="donate-options">
                <div class="half-w align-center float-l margin-bottom-m">
                    <a
                        href="https://send.monobank.ua/jar/99aDNpRkWL"
                        rel="noopener noreferrer"
                        target="_blank"
                        class="donate-link"
                        @click="
                            trackEvent('button_click', {
                                button: 'landing_support_monobank',
                            })
                        "
                    >
                        <img
                            src="/img/monobank_qr.png"
                            alt="Monobank QR Code"
                            class="donate-img"
                        />
                        <span class="button primary">
                            <svg
                                xmlns="http://www.w3.org/2000/svg"
                                aria-hidden="true"
                                role="img"
                                class="button-icon"
                                width="1em"
                                height="1em"
                                viewBox="0 0 24 24"
                            >
                                <path
                                    fill="currentColor"
                                    d="M11.5 1L2 6v2h19V6m-5 4v7h3v-7M2 22h19v-3H2m8-9v7h3v-7m-9 0v7h3v-7z"
                                />
                            </svg>
                            Підтримати на Monobank
                        </span>
                    </a>
                </div>

                <div class="half-w align-center float-l margin-bottom-m">
                    <a
                        href="https://www.patreon.com/cw/NU31"
                        rel="noopener noreferrer"
                        target="_blank"
                        class="donate-link"
                        @click="
                            trackEvent('button_click', {
                                button: 'landing_support_patreon',
                            })
                        "
                    >
                        <img
                            src="/img/patr.png"
                            alt="NU31 x PATREON"
                            class="donate-img"
                        />
                        <span class="button primary">
                            <svg
                                xmlns="http://www.w3.org/2000/svg"
                                aria-hidden="true"
                                role="img"
                                viewBox="0 0 436 476"
                                class="patreon-icon"
                            >
                                <path
                                    d="M436 143c-.084-60.778-47.57-110.591-103.285-128.565C263.528-7.884 172.279-4.649 106.214 26.424 26.142 64.089.988 146.596.051 228.883c-.77 67.653 6.004 245.841 106.83 247.11 74.917.948 86.072-95.279 120.737-141.623 24.662-32.972 56.417-42.285 95.507-51.929C390.309 265.865 436.097 213.011 436 143Z"
                                />
                            </svg>
                            Підтримати на Patreon
                        </span>
                    </a>
                </div>
                <div class="clearfix"></div>
            </div>
        </div>

        <div class="gallery">
            <h2>Галерея</h2>
            <div class="gallery-container">
                <img
                    v-for="src in galleryImages"
                    :key="src"
                    :src="src"
                    alt="Фото з простору NU31"
                    loading="lazy"
                />
            </div>
        </div>
        <div class="clearfix margin-bottom-l"></div>

        <div class="margin-bottom-l">
            <h2>Як нас знайти</h2>
            <p class="align-center">
                Київ, вул. Нижньоюрківська 31, Корпус Б, 3 поверх
            </p>
            <div class="map-buttons align-center margin-bottom-m">
                <a
                    href="https://www.openstreetmap.org/?mlat=50.466540&mlon=30.500021#map=18/50.466540/30.500021"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="button outline"
                    @click="
                        trackEvent('button_click', {
                            button: 'landing_map_osm',
                        })
                    "
                >
                    Відкрити в OpenStreetMaps
                </a>
                <a
                    href="https://maps.app.goo.gl/HyjnMv37owj5GYHm8"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="button outline"
                    @click="
                        trackEvent('button_click', {
                            button: 'landing_map_google',
                        })
                    "
                >
                    Відкрити в Google Maps
                </a>
            </div>
            <iframe
                width="100%"
                height="400"
                title="Мапа розташування NU31"
                src="https://www.openstreetmap.org/export/embed?bbox=30.495885014533997%2C50.46490772167171%2C30.50415694713593%2C50.468172085203&layer=mapnik&marker=50.4665398958695%2C30.50002098083496"
                class="map-iframe"
            />
        </div>
    </main>
</template>

<script setup lang="ts">
import { definePageMeta, useHead } from '#imports'
import { onMounted } from 'vue'
import { trackEvent } from '~~/app/utils/track'
import { MEDIA_POSTS as mediaPosts } from '~~/shared/media'
import { MERCH_PRODUCTS as merchProducts } from '~~/shared/merch'
definePageMeta({
    layout: 'landing',
})

useHead({
    title: 'Київський хакерспейс - NU31HACKERSPACE',
    meta: [
        {
            name: 'description',
            content: 'NU31HACKERSPACE - ХакерСпейс в Києві',
        },
    ],
    script: [
        {
            src: 'https://events.nu31.space/gancio-events.es.js',
            async: true,
        },
    ],
})

// Curated photo order matching ref/index.html.
const galleryOrder = [
    '01',
    '08',
    '18',
    '04',
    '05',
    '06',
    '07',
    '26',
    '13',
    '09',
    '10',
    '11',
    '12',
    '21',
    '14',
    '15',
    '16',
    '19',
    '20',
    '22',
    '02',
    '23',
    '24',
    '17',
    '25',
    '27',
]
const galleryImages = galleryOrder.map((num) => `/img/gallery/${num}.jpg`)

onMounted(() => {
    trackEvent('page_view', { page: 'landing' })
})
</script>
