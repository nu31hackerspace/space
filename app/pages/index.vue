<template>
    <div class="landing-page">
        <div class="container">
            <header class="top">
                <div class="header-bar">
                    <NuxtLink
                        to="/"
                        class="logo"
                    >
                        <img
                            src="/img/logo.svg"
                            alt="NU31HACKERSPACE logo"
                        />
                    </NuxtLink>

                    <div class="statuses">
                        <div
                            :class="['status', electricityClass]"
                            :title="lastSeenTitle"
                        >
                            {{ electricityLabel }}
                        </div>
                    </div>
                </div>

                <nav>
                    <ul>
                        <li>
                            <a
                                href="https://events.nu31.space/"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'nav_events',
                                    })
                                "
                            >
                                Події
                            </a>
                        </li>
                        <li>
                            <a
                                href="#Donate"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'nav_donate',
                                    })
                                "
                            >
                                Підтримати
                            </a>
                        </li>
                        <li class="active">
                            <NuxtLink
                                to="/merch"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'nav_merch',
                                    })
                                "
                            >
                                Мерч
                            </NuxtLink>
                        </li>
                        <li>
                            <a
                                href="https://discord.gg/X93qAG2jH6"
                                target="_blank"
                                rel="noopener noreferrer"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'nav_discord',
                                    })
                                "
                            >
                                Discord
                            </a>
                        </li>
                        <li>
                            <a
                                href="https://www.instagram.com/nu31hackerspace/"
                                target="_blank"
                                rel="noopener noreferrer"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'nav_instagram',
                                    })
                                "
                            >
                                Instagram
                            </a>
                        </li>
                    </ul>
                </nav>
            </header>

            <main class="content">
                <h2>Хто ми?</h2>
                <p class="margin-bottom-l">
                    <strong>NU31HackerSpace</strong>
                    - простір і майстерня в Києві де перетинаються технології,
                    культура і мистецтво. Це місце підтримується спільнотою
                    творчих людей, інноваторів та ентузіастів технологій. Ми
                    створюємо середовище, де можна експериментувати, навчатися
                    та реалізовувати свої найсміливіші ідеї. Важливим аспектом
                    спільноти є обмін досвідом і навчання, тому в NU31 часто
                    відбуваються воркшопи, майстер-класи та проходять курси на
                    різні тематики. Обладнання майстерні (3Д принтер, фрезер,
                    інструменти для роботи з деревом і металом та навіть музичне
                    і студійне обладнання) доступне для витілення як спільних
                    так і особистих проектів. Простір відкритий для всіх членів
                    спільноти та просто для зустрічей з однодумцями, тож
                    заходьте в гості :)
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
                        NU31HackerSpace є некомерційною громадською організацією
                        і існує завдяки підтримці всіх небайдужих.
                    </p>
                    <p>
                        Ваша підтримка допомагає нам розвивати хакерспейс та
                        створювати нові можливості для спільноти.
                    </p>
                    <div class="donate-options">
                        <div
                            class="half-w align-center float-l margin-bottom-m"
                        >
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

                        <div
                            class="half-w align-center float-l margin-bottom-m"
                        >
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
        </div>

        <footer class="footer">
            <div class="container">
                <div class="footer-cols">
                    <div class="col">
                        <img
                            src="/img/logo.svg"
                            alt="NU31HACKERSPACE logo"
                            class="logo"
                        />
                        <p>EDRPOU / ЄДРПОУ: 46237412</p>
                        <p>Registered nonprofit organization in Ukraine</p>
                        <div class="footer-address">
                            <address>
                                HACKERSPACE NU31
                                <br />
                                Nyzhnoiurkivska Kyiv;
                                <br />
                                Kyiv 04080
                            </address>
                            <a
                                href="https://maps.app.goo.gl/HyjnMv37owj5GYHm8"
                                target="_blank"
                                rel="noopener noreferrer"
                            >
                                View on Google Maps
                            </a>
                        </div>
                        <p>
                            Email:
                            <a href="mailto:root@nu31.space">root@nu31.space</a>
                        </p>
                    </div>

                    <div class="col">
                        <h3>Сторінки</h3>
                        <ul>
                            <li>
                                <NuxtLink to="/about">About</NuxtLink>
                            </li>
                            <li>
                                <NuxtLink to="/projects">Projects</NuxtLink>
                            </li>
                            <li>
                                <NuxtLink to="/links">Links</NuxtLink>
                            </li>
                            <li>
                                <NuxtLink to="/contact">Contact</NuxtLink>
                            </li>
                        </ul>
                    </div>

                    <div class="col">
                        <h3>Юридична інформація</h3>
                        <ul>
                            <li>
                                <NuxtLink to="/privacy-policy">
                                    Privacy Policy
                                </NuxtLink>
                            </li>
                            <li>
                                <NuxtLink to="/terms-of-service">
                                    Terms of Service
                                </NuxtLink>
                            </li>
                            <li>
                                <NuxtLink to="/legal-docs">Документи</NuxtLink>
                            </li>
                        </ul>
                    </div>

                    <div class="col">
                        <h3>NU31HACKERSPACE на інших платформах</h3>
                        <div class="social-links">
                            <a
                                class="icon"
                                href="https://github.com/nu31hackerspace"
                                target="_blank"
                                rel="noopener noreferrer"
                                aria-label="GitHub"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'footer_github',
                                    })
                                "
                            >
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    aria-hidden="true"
                                    role="img"
                                    width="1em"
                                    height="1em"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        fill="currentColor"
                                        d="M12 2A10 10 0 0 0 2 12c0 4.42 2.87 8.17 6.84 9.5c.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34c-.46-1.16-1.11-1.47-1.11-1.47c-.91-.62.07-.6.07-.6c1 .07 1.53 1.03 1.53 1.03c.87 1.52 2.34 1.07 2.91.83c.09-.65.35-1.09.63-1.34c-2.22-.25-4.55-1.11-4.55-4.92c0-1.11.38-2 1.03-2.71c-.1-.25-.45-1.29.1-2.64c0 0 .84-.27 2.75 1.02c.79-.22 1.65-.33 2.5-.33s1.71.11 2.5.33c1.91-1.29 2.75-1.02 2.75-1.02c.55 1.35.2 2.39.1 2.64c.65.71 1.03 1.6 1.03 2.71c0 3.82-2.34 4.66-4.57 4.91c.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2"
                                    />
                                </svg>
                            </a>

                            <a
                                class="icon"
                                href="https://www.instagram.com/nu31hackerspace/"
                                target="_blank"
                                rel="noopener noreferrer"
                                aria-label="Instagram"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'footer_instagram',
                                    })
                                "
                            >
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    aria-hidden="true"
                                    role="img"
                                    width="1em"
                                    height="1em"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        fill="currentColor"
                                        d="M7.8 2h8.4C19.4 2 22 4.6 22 7.8v8.4a5.8 5.8 0 0 1-5.8 5.8H7.8C4.6 22 2 19.4 2 16.2V7.8A5.8 5.8 0 0 1 7.8 2m-.2 2A3.6 3.6 0 0 0 4 7.6v8.8C4 18.39 5.61 20 7.6 20h8.8a3.6 3.6 0 0 0 3.6-3.6V7.6C20 5.61 18.39 4 16.4 4zm9.65 1.5a1.25 1.25 0 0 1 1.25 1.25A1.25 1.25 0 0 1 17.25 8A1.25 1.25 0 0 1 16 6.75a1.25 1.25 0 0 1 1.25-1.25M12 7a5 5 0 0 1 5 5a5 5 0 0 1-5 5a5 5 0 0 1-5-5a5 5 0 0 1 5-5m0 2a3 3 0 0 0-3 3a3 3 0 0 0 3 3a3 3 0 0 0 3-3a3 3 0 0 0-3-3"
                                    />
                                </svg>
                            </a>

                            <a
                                class="icon"
                                href="https://discord.gg/X93qAG2jH6"
                                target="_blank"
                                rel="noopener noreferrer"
                                aria-label="Discord"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'footer_discord',
                                    })
                                "
                            >
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    aria-hidden="true"
                                    role="img"
                                    width="1em"
                                    height="1em"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        fill="currentColor"
                                        d="M19.27 5.33C17.94 4.71 16.5 4.26 15 4a.1.1 0 0 0-.07.03c-.18.33-.39.76-.53 1.09a16.1 16.1 0 0 0-4.8 0c-.14-.34-.35-.76-.54-1.09c-.01-.02-.04-.03-.07-.03c-1.5.26-2.93.71-4.27 1.33c-.01 0-.02.01-.03.02c-2.72 4.07-3.47 8.03-3.1 11.95c0 .02.01.04.03.05c1.8 1.32 3.53 2.12 5.24 2.65c.03.01.06 0 .07-.02c.4-.55.76-1.13 1.07-1.74c.02-.04 0-.08-.04-.09c-.57-.22-1.11-.48-1.64-.78c-.04-.02-.04-.08-.01-.11c.11-.08.22-.17.33-.25c.02-.02.05-.02.07-.01c3.44 1.57 7.15 1.57 10.55 0c.02-.01.05-.01.07.01c.11.09.22.17.33.26c.04.03.04.09-.01.11c-.52.31-1.07.56-1.64.78c-.04.01-.05.06-.04.09c.32.61.68 1.19 1.07 1.74c.03.01.06.02.09.01c1.72-.53 3.45-1.33 5.25-2.65c.02-.01.03-.03.03-.05c.44-4.53-.73-8.46-3.1-11.95c-.01-.01-.02-.02-.04-.02M8.52 14.91c-1.03 0-1.89-.95-1.89-2.12s.84-2.12 1.89-2.12c1.06 0 1.9.96 1.89 2.12c0 1.17-.84 2.12-1.89 2.12m6.97 0c-1.03 0-1.89-.95-1.89-2.12s.84-2.12 1.89-2.12c1.06 0 1.9.96 1.89 2.12c0 1.17-.83 2.12-1.89 2.12"
                                    />
                                </svg>
                            </a>

                            <a
                                class="icon"
                                href="https://www.patreon.com/cw/NU31"
                                target="_blank"
                                rel="noopener noreferrer"
                                aria-label="Patreon"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'footer_patreon',
                                    })
                                "
                            >
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    aria-hidden="true"
                                    role="img"
                                    width="1em"
                                    height="1em"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        fill="currentColor"
                                        d="M14.82 2.41c3.96 0 7.18 3.24 7.18 7.21c0 3.96-3.22 7.18-7.18 7.18c-3.97 0-7.21-3.22-7.21-7.18c0-3.97 3.24-7.21 7.21-7.21M2 21.6h3.5V2.41H2z"
                                    />
                                </svg>
                            </a>

                            <a
                                class="icon"
                                href="https://www.linkedin.com/company/nu31/"
                                target="_blank"
                                rel="noopener noreferrer"
                                aria-label="LinkedIn"
                                @click="
                                    trackEvent('button_click', {
                                        button: 'footer_linkedin',
                                    })
                                "
                            >
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    aria-hidden="true"
                                    role="img"
                                    width="1em"
                                    height="1em"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        fill="currentColor"
                                        d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2zm-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.32 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93zM6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37z"
                                    />
                                </svg>
                            </a>
                        </div>
                    </div>

                    <div class="clearfix"></div>
                </div>

                <div class="copyright">
                    © {{ currentYear }} HACKER SPACE NU31. All rights reserved.
                </div>
            </div>
        </footer>
    </div>
</template>

<script setup lang="ts">
import { definePageMeta, useHead } from '#imports'
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { trackEvent } from '~~/app/utils/track'
import { MEDIA_POSTS as mediaPosts } from '~~/shared/media'
import { MERCH_PRODUCTS as merchProducts } from '~~/shared/merch'
import type { LastElectricityResponse } from '~~/shared/types/electricity'

type PowerState = 'on' | 'off' | 'unknown'

const OFFLINE_AFTER_MS = 3 * 60 * 1000
const REFRESH_INTERVAL_MS = 60 * 1000

definePageMeta({
    layout: false,
})

useHead({
    htmlAttrs: {
        lang: 'uk-UA',
    },
    bodyAttrs: {
        style: 'background-color: #0f0d1e; color: #ddd; margin: 0;',
    },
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

const currentYear = new Date().getFullYear()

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

const powerLabels: Record<PowerState, string> = {
    on: '💡 Світло є',
    off: '🕯️ Світла немає',
    unknown: '❔ Стан світла невідомий',
}

const powerState = ref<PowerState>('unknown')
const lastSeenAt = ref<Date | null>(null)

const electricityClass = computed(() => {
    if (powerState.value === 'on') return 'electricity-on'
    if (powerState.value === 'off') return 'electricity-off'
    return ''
})

const electricityLabel = computed(() => {
    if (powerState.value === 'off' && lastSeenAt.value) {
        return `${powerLabels.off} з ${formatSince(lastSeenAt.value)}`
    }
    return powerLabels[powerState.value]
})

const lastSeenTitle = computed(() =>
    lastSeenAt.value
        ? `Останній сигнал: ${lastSeenAt.value.toLocaleString('uk-UA')}`
        : undefined
)

function formatSince(date: Date): string {
    const time = date.toLocaleTimeString('uk-UA', {
        hour: '2-digit',
        minute: '2-digit',
    })
    if (date.toDateString() === new Date().toDateString()) {
        return time
    }
    const day = date.toLocaleDateString('uk-UA', {
        day: '2-digit',
        month: '2-digit',
    })
    return `${day} ${time}`
}

async function refreshElectricity() {
    try {
        const res = await fetch('/api/nu31electricity/last')
        if (!res.ok) {
            throw new Error(`HTTP ${res.status}`)
        }
        const data = (await res.json()) as LastElectricityResponse
        lastSeenAt.value = data.lastSeenAt ? new Date(data.lastSeenAt) : null
        const isFresh =
            lastSeenAt.value !== null &&
            Date.now() - lastSeenAt.value.getTime() < OFFLINE_AFTER_MS
        powerState.value = isFresh ? 'on' : 'off'
    } catch (error) {
        console.warn('Failed to load electricity status:', error)
        lastSeenAt.value = null
        powerState.value = 'unknown'
    }
}

let timer: ReturnType<typeof setInterval> | undefined

onMounted(() => {
    trackEvent('page_view', { page: 'landing' })
    refreshElectricity()
    timer = setInterval(refreshElectricity, REFRESH_INTERVAL_MS)
})

onUnmounted(() => {
    clearInterval(timer)
})
</script>

<style scoped>
.landing-page {
    --system-ui:
        system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif,
        'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol';
    --bg: #0f0d1e;
    --fg: #ddd;
    --accent: #ffb013;
    --tone1: #14131d;
    --tone2: #282735;
    --dark: #0f0d1e;

    min-height: 100vh;
    font-family: var(--system-ui);
    font-size: 16px;
    line-height: 1.3;
    color: var(--fg);
    background: linear-gradient(180deg, var(--tone1) 0, var(--bg) 320px)
        no-repeat fixed;
    background-color: var(--bg);
}

.landing-page strong {
    font-weight: bold;
}

.landing-page a {
    color: var(--accent);
    cursor: pointer;
    text-decoration: underline;
}

.landing-page img {
    max-width: 100%;
}

.landing-page h1 {
    font-size: 48px;
    font-weight: bold;
    margin: 0.67em 0;
}

.landing-page h2 {
    font-size: 36px;
    font-weight: bold;
    margin: 0.83em 0;
}

.landing-page p {
    margin: 1em 0;
}

.landing-page address {
    font-style: normal;
}

.clearfix {
    float: none !important;
    clear: both !important;
}

.margin-bottom-m {
    margin-bottom: 32px !important;
}

.margin-bottom-l {
    margin-bottom: 80px !important;
}

.align-center {
    text-align: center;
}

.half-w {
    width: 50%;
}

.float-l {
    float: left;
}

.text-l {
    font-size: 24px;
}

.img-container {
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
}

.img-container img {
    min-width: 100%;
    width: 100%;
    height: auto;
    object-fit: cover;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
}

/* Header */
header.top {
    height: 180px;
    border-bottom: var(--fg) solid 4px;
}

header.top .header-bar {
    display: contents;
}

header.top .logo {
    float: left;
    margin-top: 32px;
    text-decoration: none;
}

header.top .statuses {
    text-align: right;
    min-height: 36px;
}

header.top .status {
    display: inline-block;
    background: #3a3a3c;
    color: white;
    padding: 4px;
    border-radius: 4px;
    font-size: 12px;
    text-transform: uppercase;
    font-weight: bold;
    margin: 16px 0 0 8px;
}

header.top .status.electricity-on {
    background: #07bf07;
}

header.top .status.electricity-off {
    background: #bf072a;
}

header.top nav {
    float: left;
    margin-top: 26px;
}

header.top nav ul {
    float: left;
    margin: 0;
    line-height: 32px;
    padding-left: 40px;
    padding-right: 40px;
}

header.top nav ul li {
    margin: 0 16px 0 0;
    padding: 0 16px;
    list-style: none;
    display: inline-block;
}

header.top nav ul li a {
    text-transform: uppercase;
    font-weight: bold;
    color: var(--fg);
    text-decoration: none;
}

header.top nav ul li.active {
    border-bottom: 4px var(--accent) solid;
}

/* Buttons */
.landing-page .button {
    display: inline-block;
    box-sizing: border-box;
    border-radius: 8px;
    text-decoration: none;
    line-height: 40px;
    height: 40px;
    padding: 0 16px;
    text-transform: uppercase;
    font-weight: bold;
}

.landing-page .button svg {
    display: inline;
}

.landing-page .button.primary {
    color: var(--dark);
    background: var(--accent);
}

.landing-page .button.outline {
    border: 1px solid var(--fg);
    color: var(--fg);
}

.button-icon {
    position: relative;
    top: 2px;
}

.patreon-icon {
    fill: var(--dark);
    height: 16px;
    width: 16px;
    position: relative;
    top: 2px;
}

/* Main content */
main p,
main h1,
main h2,
main .contain,
main .grey-block {
    padding: 0 160px;
}

main.content h2 {
    text-align: center;
}

main .grey-block {
    background: var(--tone1);
    padding: 24px;
    border: var(--tone2) solid 1px;
    border-radius: 8px;
}

.community-logo {
    display: inline-block;
}

/* Merch & Media tiles */
.landing-page .tile {
    display: block;
    border-radius: 8px;
    overflow: hidden;
    float: left;
    box-sizing: border-box;
    width: calc((100% / 3) - 16px);
    height: 340px;
    margin: 0 16px 16px 0;
    background: var(--tone1);
    border: var(--tone2) solid 1px;
    text-decoration: none;
    color: var(--fg);
}

.tile .img-container img {
    height: 230px;
}

.tile .title-container {
    padding: 16px;
}

.tile .title-container h3 {
    margin: 0;
    font-size: 18px;
    font-weight: bold;
}

.tile .title-container p {
    margin: 0;
    padding: 0;
}

/* Donate block */
.landing-page .donate-link {
    text-decoration: none;
    display: inline-block;
}

.donate-img {
    max-height: 240px;
    display: block;
    margin: 0 auto 16px;
}

/* Gallery */
.gallery-container {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
}

.gallery-container img {
    max-width: 100%;
    width: 100%;
    height: auto;
    object-fit: cover;
    aspect-ratio: 1;
    display: block;
}

/* Map */
.map-buttons {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px;
}

.map-iframe {
    border: 1px solid black;
    display: block;
    width: 100%;
}

/* Footer */
footer.footer {
    background: linear-gradient(180deg, var(--tone1) 0, var(--bg) 320px)
        no-repeat;
    color: var(--fg);
    margin: 0;
    padding: 64px;
}

footer h3 {
    font-size: 1.17em;
    font-weight: bold;
    margin: 0 0 1em 0;
}

footer ul {
    margin: 1em 0;
    padding: 0;
}

footer li {
    list-style: none;
    margin-bottom: 0.5em;
}

footer .footer-address {
    margin: 1em 0;
}

footer .col {
    width: 25%;
    float: left;
    box-sizing: border-box;
    padding-right: 48px;
}

.landing-page footer a.icon {
    display: inline-block;
    text-decoration: none;
    font-size: 24px;
    margin-right: 12px;
}

.landing-page footer a.icon svg {
    display: inline-block;
}

footer .copyright {
    border-top: 1px solid var(--fg);
    margin-top: 40px;
    padding-top: 12px;
}

/* Laptop edge padding so 1200px container doesn't touch screen borders */
@media (max-width: 1240px) {
    .landing-page > .container {
        padding: 0 20px;
    }
}

/* Tablet & smaller laptop (<= 1024px) */
@media (max-width: 1024px) {
    header.top {
        height: auto;
        padding: 20px 0;
    }

    header.top .header-bar {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 12px;
    }

    header.top .logo {
        float: none;
        margin-top: 0;
    }

    header.top .logo img {
        width: 190px;
        height: auto;
    }

    header.top .statuses {
        min-height: 0;
        flex-shrink: 0;
    }

    header.top .status {
        margin: 0;
    }

    header.top nav {
        float: none;
        margin-top: 20px;
    }

    header.top nav ul {
        float: none;
        display: flex;
        flex-wrap: wrap;
        gap: 8px 24px;
        padding: 0;
        line-height: 28px;
    }

    header.top nav ul li {
        margin: 0;
        padding: 0;
    }

    main p,
    main h1,
    main h2,
    main .contain {
        padding: 0 32px;
    }

    .tiles-list {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 16px;
    }

    .landing-page .tile {
        float: none;
        width: 100%;
        height: auto;
        min-height: 340px;
        margin: 0;
    }

    .gallery-container {
        grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    footer.footer {
        padding: 48px 24px;
    }

    .footer-cols {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 32px;
    }

    .footer-cols .clearfix {
        display: none;
    }

    footer .col {
        float: none;
        width: 100%;
        padding-right: 0;
    }
}

/* Mobile (<= 640px) */
@media (max-width: 640px) {
    .landing-page > .container {
        padding: 0 16px;
    }

    .landing-page h1 {
        font-size: 32px;
    }

    .landing-page h2 {
        font-size: 28px;
        margin: 0.75em 0;
    }

    .text-l {
        font-size: 18px;
    }

    .margin-bottom-l {
        margin-bottom: 48px !important;
    }

    .margin-bottom-m {
        margin-bottom: 24px !important;
    }

    header.top {
        padding: 16px 0;
        border-bottom-width: 3px;
    }

    header.top .header-bar {
        align-items: center;
        flex-wrap: wrap;
    }

    header.top .logo img {
        width: 144px;
    }

    header.top .status {
        font-size: 11px;
        padding: 4px 6px;
    }

    header.top nav {
        margin-top: 16px;
    }

    header.top nav ul {
        gap: 8px 12px;
        justify-content: space-between;
    }

    header.top nav ul li a {
        font-size: 13px;
    }

    header.top nav ul li.active {
        border-bottom-width: 3px;
    }

    main p,
    main h1,
    main h2,
    main .contain {
        padding: 0;
    }

    main .grey-block {
        padding: 20px 16px;
    }

    .community-logo {
        width: 128px;
        height: auto;
    }

    .tiles-list {
        grid-template-columns: 1fr;
    }

    .landing-page .tile {
        min-height: 0;
    }

    .tile .img-container img {
        height: 210px;
    }

    .donate-options {
        display: flex;
        flex-direction: column;
        gap: 28px;
    }

    .donate-options .clearfix {
        display: none;
    }

    .half-w {
        width: 100%;
    }

    .float-l {
        float: none;
    }

    .donate-options .margin-bottom-m {
        margin-bottom: 0 !important;
    }

    .donate-img {
        max-height: 200px;
    }

    .landing-page .button {
        height: auto;
        min-height: 40px;
        line-height: 1.3;
        padding: 10px 16px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 6px;
    }

    .button-icon,
    .patreon-icon {
        top: 0;
        flex-shrink: 0;
    }

    .map-buttons {
        flex-direction: column;
        align-items: stretch;
    }

    .map-buttons .button {
        width: 100%;
    }

    .map-iframe {
        height: 300px;
    }

    .gallery-container {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    footer.footer {
        padding: 40px 16px;
    }

    .footer-cols {
        grid-template-columns: 1fr;
        gap: 28px;
    }

    footer .col .logo {
        width: 170px;
        height: auto;
    }

    footer .copyright {
        margin-top: 28px;
        font-size: 14px;
    }
}
</style>
