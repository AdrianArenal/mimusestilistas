<script setup lang="ts">
const { data: page } = await useAsyncData('index', () => {
  return queryCollection('index').first()
})
if (!page.value) {
  throw createError({
    statusCode: 404,
    statusMessage: 'Page not found',
    fatal: true
  })
}

useSeoMeta({
  title: page.value?.seo.title || page.value?.title,
  ogTitle: page.value?.seo.title || page.value?.title,
  description: page.value?.seo.description || page.value?.description,
  ogDescription: page.value?.seo.description || page.value?.description
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HairSalon',
    'name': 'Mimus',
    'alternateName': 'Mimu\'s Estilistas',
    'description': page.value.seo.description,
    'url': 'https://mimusestilistas.com/',
    'logo': '/logo.png',
    'image': '/web-app-manifest-512x512.png',
    'telephone': '+34604812695',
    'address': {
      streetAddress: 'Calle Enrique II, 5, bajo 2',
      addressLocality: 'Pola de Siero',
      addressRegion: 'Asturias',
      postalCode: '33510',
      addressCountry: 'ES'
    },
    'openingHoursSpecification': [
      { dayOfWeek: ['Monday', 'Tuesday'], opens: '09:30', closes: '13:30' },
      { dayOfWeek: ['Monday', 'Tuesday'], opens: '15:30', closes: '19:00' },
      { dayOfWeek: ['Thursday', 'Friday'], opens: '09:30', closes: '19:00' },
      { dayOfWeek: 'Saturday', opens: '09:30', closes: '13:30' }
    ],
    'sameAs': ['https://www.instagram.com/mimus.beauty/']
  })
])
</script>

<template>
  <UPage v-if="page">
    <LandingHero :page />
    <LandingQuickNav />
    <UPageSection
      :ui="{
        container: '!pt-0'
      }"
    >
      <LandingAbout :page />
    </UPageSection>
    <LandingFAQ :page />
  </UPage>
</template>
