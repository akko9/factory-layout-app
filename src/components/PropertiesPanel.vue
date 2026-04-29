<template>
  <div class="properties-panel">
    <div class="panel-header">
      <h3>属性编辑</h3>
      <button class="close-btn" @click="$emit('close')">&times;</button>
    </div>

    <div v-if="localComponent" class="panel-content">
      <div class="form-group">
        <label>名称</label>
        <input type="text" v-model="localComponent.name" @change="emitUpdate" />
      </div>

      <div class="form-row-group">
        <div class="form-group">
          <label>X</label>
          <input type="number" v-model.number="localComponent.position.x" step="0.1" @change="emitUpdate" />
        </div>
        <div class="form-group">
          <label>Y</label>
          <input type="number" v-model.number="localComponent.position.y" step="0.1" @change="emitUpdate" />
        </div>
        <div class="form-group">
          <label>Z</label>
          <input type="number" v-model.number="localComponent.position.z" step="0.1" @change="emitUpdate" />
        </div>
      </div>

      <div class="form-group">
        <label>旋转 Y (度)</label>
        <input type="number" v-model.number="rotationDegrees" step="15" @change="emitRotationUpdate" />
      </div>

      <div v-if="isGlb" class="form-group">
        <label>缩放比例</label>
        <input type="number" v-model.number="uniformScale" step="0.1" min="0.1" @change="emitUniformScaleUpdate" />
      </div>

      <div v-else class="form-row-group">
        <div class="form-group">
          <label>缩放 X</label>
          <input type="number" v-model.number="localComponent.scale.x" step="0.1" min="0.1" @change="emitUpdate" />
        </div>
        <div class="form-group">
          <label>缩放 Y</label>
          <input type="number" v-model.number="localComponent.scale.y" step="0.1" min="0.1" @change="emitUpdate" />
        </div>
        <div class="form-group">
          <label>缩放 Z</label>
          <input type="number" v-model.number="localComponent.scale.z" step="0.1" min="0.1" @change="emitUpdate" />
        </div>
      </div>

      <div class="form-group">
        <label>功能</label>
        <input type="text" v-model="localComponent.function" @change="emitUpdate" />
      </div>

      <div class="form-group">
        <label>分组</label>
        <select v-model="localComponent.group" @change="emitUpdate">
          <option value="生产设备">生产设备</option>
          <option value="仓储货架">仓储货架</option>
          <option value="办公设施">办公设施</option>
          <option value="其他">其他</option>
        </select>
      </div>

      <div v-if="!isGlb" class="form-group">
        <label>颜色</label>
        <input type="color" v-model="localComponent.color" @change="emitUpdate" />
      </div>

      <div class="panel-actions">
        <button class="btn btn-delete" @click="handleDelete">删除设备</button>
      </div>
    </div>

    <div v-else class="panel-empty">
      <p>未选中设备</p>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed } from 'vue'

const props = defineProps({
  component: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['update', 'delete', 'close'])

const localComponent = ref(null)

const isGlb = computed(() => localComponent.value?.shape === 'glb')

const uniformScale = computed({
  get: () => {
    if (!localComponent.value) return 1
    const { scale } = localComponent.value
    return Math.round(((scale.x + scale.y + scale.z) / 3) * 100) / 100
  },
  set: (val) => {
    if (localComponent.value) {
      localComponent.value.scale.x = val
      localComponent.value.scale.y = val
      localComponent.value.scale.z = val
    }
  }
})

function emitUniformScaleUpdate() {
  if (localComponent.value) {
    localComponent.value.scale.x = uniformScale.value
    localComponent.value.scale.y = uniformScale.value
    localComponent.value.scale.z = uniformScale.value
    emit('update', localComponent.value.id, localComponent.value)
  }
}

watch(() => props.component, (newComp) => {
  if (newComp) {
    localComponent.value = JSON.parse(JSON.stringify(newComp))
  } else {
    localComponent.value = null
  }
}, { immediate: true, deep: true })

const rotationDegrees = computed({
  get: () => {
    if (!localComponent.value) return 0
    return Math.round((localComponent.value.rotation.y * 180 / Math.PI) * 100) / 100
  },
  set: (val) => {
    if (localComponent.value) {
      localComponent.value.rotation.y = val * Math.PI / 180
    }
  }
})

function emitUpdate() {
  if (localComponent.value) {
    emit('update', localComponent.value.id, localComponent.value)
  }
}

function emitRotationUpdate() {
  if (localComponent.value) {
    localComponent.value.rotation.y = rotationDegrees.value * Math.PI / 180
    emit('update', localComponent.value.id, localComponent.value)
  }
}

function handleDelete() {
  if (localComponent.value) {
    emit('delete', localComponent.value.id)
  }
}
</script>

<style scoped>
.properties-panel {
  width: 280px;
  background: rgba(30, 30, 30, 0.98);
  border-left: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color);
  background: linear-gradient(90deg, var(--primary-color) 0%, #0052a3 100%);
}

.panel-header h3 {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
}

.close-btn {
  background: none;
  border: none;
  color: #fff;
  font-size: 22px;
  cursor: pointer;
  padding: 0;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background 0.2s;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.2);
}

.panel-content {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.panel-content::-webkit-scrollbar {
  width: 4px;
}

.panel-content::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 2px;
}

.form-group {
  margin-bottom: 14px;
}

.form-group label {
  display: block;
  font-size: 12px;
  margin-bottom: 6px;
  color: var(--text-secondary);
  font-weight: 500;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 8px 10px;
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  color: var(--text-primary);
  font-size: 13px;
  transition: border-color 0.2s;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--primary-color);
}

.form-group input[type="number"] {
  font-family: 'Roboto Mono', monospace;
}

.form-group input[type="color"] {
  height: 36px;
  padding: 2px;
  cursor: pointer;
}

.form-row-group {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 8px;
  margin-bottom: 14px;
}

.form-row-group .form-group {
  margin-bottom: 0;
}

.panel-actions {
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
  margin-top: 8px;
}

.btn {
  width: 100%;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-delete {
  background: linear-gradient(135deg, #ff4a4a, #e63a3a);
  color: #fff;
}

.btn-delete:hover {
  box-shadow: 0 4px 12px rgba(255, 74, 74, 0.4);
  transform: translateY(-1px);
}

.panel-empty {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  font-size: 14px;
}
</style>
