<script setup>
import { ref, nextTick } from 'vue'
import { SeatMapDesignerVue } from 'seatmap-designer'
import 'seatmap-designer/style.css'
import { DEMO_AREA_LIST } from './demo-area-seats.js'

const emit = defineEmits(['dirty', 'save', 'ready'])

const designerRef = ref(null)

const { saveVenue, uploadImage } = useApi()

/**
 * 保存回调
 * 把 saveVenue 包装一层：保存成功（契约：返回 true）后复刻旧版 save 事件，
 * 携带本次保存的请求载荷通知父级（用于首存后更新地址栏 venue_id、刷新列表）。
 */
async function handleSave(payload) {
  const ok = await saveVenue(payload)
  if (ok === true) emit('save', payload)
  return ok
}

// 演示：后台预建区域列表（真实场景由后端接口返回；此处硬编码演示「绑定区域」交互）
// 三个区域都带老系统座位表（数据见 ./demo-area-seats.js）：绑定任意一个都会把该区域的座位
// 转换后铺进当前分区（与 app 演示壳 src/shell/EditorArea.vue 完全同一份数据与用法）
const demoAreaList = DEMO_AREA_LIST

const designerOptions = {
  zoom: { max: 100 },
}

/**
 * 喂入数据：已有场馆调用 setData，新建调用 newVenue
 * @param {Object|null} venue  场馆主体（含 sections），null = 空白新建
 * @param {Array}      seatlist 座位列表
 */
function initVenue(venue, seatlist) {
  const designer = designerRef.value
  if (!designer) return
  if (venue?.sections) {
    designer.setData(venue, seatlist)
  } else {
    designer.newVenue(venue || undefined)
  }
}

async function handleReady() {
  await nextTick()
  emit('ready')
}

defineExpose({ initVenue })
</script>

<template>
  <main class="editor">
    <SeatMapDesignerVue
      ref="designerRef"
      class="designer-container"
      :save-handler="handleSave"
      :upload-handler="uploadImage"
      :options="designerOptions"
      :area-list="demoAreaList"
      @dirty="emit('dirty', $event)"
      @ready="handleReady"
    />
  </main>
</template>

<style scoped>
.editor {
  flex: 1;
  display: flex;
  overflow: hidden;
  min-width: 0;
}

.designer-container {
  width: 100%;
  height: 100%;
}
</style>
