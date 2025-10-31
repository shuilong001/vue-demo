<script setup lang="ts">
const items = ref(Array.from({ length: 12 }, (_, i) => ({
  id: i + 1,
  title: `Item ${i + 1}`,
  color: `hsl(${(i * 30) % 360}, 70%, 60%)`,
})))

const scrollContainerRef = ref<HTMLDivElement>()
const scrollLeft = ref(0)
onBeforeRouteLeave(() => {
  if (scrollContainerRef.value) {
    scrollLeft.value = scrollContainerRef.value.scrollLeft
  }
})

onActivated(() => {
  if (scrollContainerRef.value) {
    scrollContainerRef.value.scrollLeft = scrollLeft.value
  }
})
</script>

<template>
  <div class="horizontal-scroll-page">
    <div class="page-content">
      <div ref="scrollContainerRef" class="scroll-container">
        <div
          v-for="item in items"
          :key="item.id"
          class="scroll-item"
          :style="{ backgroundColor: item.color }"
        >
          <div class="item-content">
            <div class="item-title">
              {{ item.title }}
            </div>
            <div class="item-size">
              120×160
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped lang="less">
.horizontal-scroll-page {
  background-color: var(--van-background-2);
}

.page-content {
  padding: 16px 0;
}

.scroll-container {
  display: flex;
  gap: 12px;
  padding: 0 16px;
  overflow-x: auto;
  overflow-y: hidden;
  -webkit-overflow-scrolling: touch;

  /* 隐藏滚动条但保持滚动功能 */
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE and Edge */

  &::-webkit-scrollbar {
    display: none; /* Chrome, Safari, Opera */
  }
}

.scroll-item {
  flex-shrink: 0;
  width: 120px;
  height: 160px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;

  &:active {
    transform: scale(0.95);
  }
}

.item-content {
  text-align: center;
  color: white;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.item-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
}

.item-size {
  font-size: 12px;
  opacity: 0.9;
}
</style>

<route lang="json5">
{
  name: 'HorizontalScroll',
  meta: {
    title: '横向滚动'
  }
}
</route>
