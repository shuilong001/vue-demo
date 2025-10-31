<script setup lang="ts">
import type { PickerColumn } from 'vant'
import { languageColumns, locale } from '@/utils/i18n'
import HorizontalScroll from '@/pages/horizontal-scroll/index.vue'

defineOptions({
  name: 'Home',
  meta: {
    keepAlive: true,
  },
})

const { t } = useI18n()

// const checked = computed({
//   get: () => isDark.value,
//   set: () => toggleDark(),
// })

const menuItems = computed(() => ([
  { title: t('navbar.Mock'), route: 'scroll-cache' },
  { title: t('navbar.Charts'), route: 'scroll-cache' },
  { title: t('navbar.UnoCSS'), route: 'scroll-cache' },
  { title: t('navbar.Counter'), route: 'scroll-cache' },
  { title: t('navbar.KeepAlive'), route: 'scroll-cache' },
  { title: t('navbar.ScrollCache'), route: 'scroll-cache' },
  { title: t('navbar.HorizontalScroll'), route: 'horizontal-scroll' },
  { title: t('navbar.404'), route: 'scroll-cache' },
]))

const showLanguagePicker = ref(false)
const languageValues = ref<Array<string>>([locale.value])
// const language = computed(() => languageColumns.find(l => l.value === locale.value).text)

function onLanguageConfirm(event: { selectedOptions: PickerColumn }) {
  locale.value = event.selectedOptions[0].value as string
  showLanguagePicker.value = false
}
</script>

<template>
  <HorizontalScroll />
  <van-cell-group :title="$t('home.examples')" :border="false" :inset="true">
    <template v-for="item in menuItems" :key="item.route">
      <van-cell :title="item.title" :to="item.route" is-link />
    </template>
  </van-cell-group>
  <HorizontalScroll />
  <HorizontalScroll />
  <van-popup v-model:show="showLanguagePicker" position="bottom">
    <van-picker
      v-model="languageValues"
      :columns="languageColumns"
      @confirm="onLanguageConfirm"
      @cancel="showLanguagePicker = false"
    />
  </van-popup>
</template>

<route lang="json5">
{
  name: 'Home',
  meta: {
    keepAlive: true,
  },
}
</route>
