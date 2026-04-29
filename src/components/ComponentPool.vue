<template>
  <div class="section">
    <h3 class="section-title">组件池 ({{ totalCount }})</h3>
    <div class="component-pool">
      <div v-if="components.length === 0" class="empty-pool">
        暂无组件，请先添加物体到组件池
      </div>
      <div
        v-for="component in components"
        :key="`${component.shape}-${component.name}-${component.color}-${component.size.x}-${component.size.y}-${component.size.z}`"
        class="component-item"
        draggable="true"
        @dragstart="handleDragStart($event, component)"
      >
        <button class="delete-btn" @click.stop="handleDelete(component)" title="删除">×</button>
        <div class="component-item-header">
          <span class="component-item-name">{{ component.name }}</span>
          <span class="component-item-count">× {{ component.count }}</span>
        </div>
        <div class="component-item-info">{{ component.function }}</div>
        <div class="component-item-meta">
          <span class="component-item-shape">{{ getShapeLabel(component.shape) }}</span>
          <span class="component-item-group">{{ component.group }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  components: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['drag-component', 'delete-component'])

const totalCount = computed(() =>
  props.components.reduce((sum, c) => sum + c.count, 0)
)

function getShapeLabel(shape) {
  const labels = {
    box: '长方体',
    cube: '正方体',
    cylinder: '圆柱',
    sphere: '球体',
    cone: '圆锥',
    torus: '圆环',
    glb: 'GLB模型'
  }
  return labels[shape] || shape
}

function handleDelete(component) {
  emit('delete-component', component)
}

function handleDragStart(event, component) {
  event.dataTransfer.setData('text/plain', JSON.stringify(component))
  emit('drag-component', component)
}
</script>

<style scoped>
.component-item {
  position: relative;
}

.delete-btn {
  position: absolute;
  top: 6px;
  right: 6px;
  width: 20px;
  height: 20px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 100, 100, 0.8);
  color: #fff;
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s;
}

.component-item:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background: rgba(255, 60, 60, 1);
}

.component-item-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
  padding-right: 20px;
}

.component-item-count {
  background: #4a9eff;
  color: #fff;
  padding: 2px 10px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: 600;
}

.component-item-meta {
  display: flex;
  gap: 8px;
  margin-top: 6px;
}

.component-item-shape,
.component-item-group {
  font-size: 11px;
  color: #888;
  background: #3d3d3d;
  padding: 2px 8px;
  border-radius: 4px;
}
</style>
