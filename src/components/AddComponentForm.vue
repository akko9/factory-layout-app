<template>
  <div class="section">
    <h3 class="section-title">添加物体</h3>
    
    <div class="form-group">
      <label>预设设备</label>
      <div class="preset-options">
        <div
          v-for="preset in customPresets"
          :key="preset.id"
          class="preset-option"
          @click="selectPreset(preset)"
          @dblclick="addPresetDirectly(preset)"
        >
          <div class="preset-color" :style="{ backgroundColor: preset.color }"></div>
          <div class="preset-info">
            <div class="preset-name">{{ preset.name }}</div>
            <div class="preset-desc">{{ preset.function }}</div>
          </div>
        </div>
      </div>
    </div>
    
    <div class="form-group">
      <label>选择形状</label>
      <div class="shape-options">
        <div 
          v-for="shape in shapes" 
          :key="shape.type"
          class="shape-option"
          :class="{ selected: selectedShape === shape.type }"
          @click="selectedShape = shape.type"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path :d="shape.path" />
          </svg>
          <span>{{ shape.label }}</span>
        </div>
      </div>
    </div>
    
    <div class="form-group">
      <label>物体尺寸 (m)</label>
      <div class="size-inputs">
        <div class="form-group">
          <input type="number" v-model.number="componentForm.size.x" min="0.5" max="20" placeholder="长" />
        </div>
        <div class="form-group">
          <input type="number" v-model.number="componentForm.size.y" min="0.5" max="20" placeholder="高" />
        </div>
        <div class="form-group">
          <input type="number" v-model.number="componentForm.size.z" min="0.5" max="20" placeholder="宽" />
        </div>
      </div>
    </div>
    
    <div class="form-group">
      <label>名称</label>
      <input type="text" v-model="componentForm.name" placeholder="输入物体名称" />
    </div>
    
    <div class="form-group">
      <label>功能作用</label>
      <textarea v-model="componentForm.function" placeholder="描述物体功能" rows="3"></textarea>
    </div>
    
    <div class="form-group">
      <label>分组</label>
      <select v-model="componentForm.group">
        <option value="生产设备">生产设备</option>
        <option value="仓储货架">仓储货架</option>
        <option value="办公设施">办公设施</option>
        <option value="其他">其他</option>
      </select>
    </div>
    
    <div class="form-group">
      <label>颜色</label>
      <input type="color" v-model="componentForm.color" />
    </div>
    
    <div class="form-group">
      <label>个数</label>
      <input type="number" v-model.number="componentForm.quantity" min="1" max="100" placeholder="输入个数" />
    </div>
    
    <button class="btn" @click="submitComponent">添加到组件池</button>
  </div>
</template>

<script setup>
import { ref, inject } from 'vue'

const emit = defineEmits(['add-component'])

const customPresets = inject('customPresets', ref([]))

const shapes = [
  { type: 'box',      label: '长方体', path: 'M3 8h18v12H3zM3 8l3-5h12l3 5' },
  { type: 'cube',     label: '正方体', path: 'M6 6h12v12H6zM6 6l3-4h6l3 4' },
  { type: 'cylinder', label: '圆柱',   path: 'M12 7a7 3 0 1 1 0 6M5 7v10M19 7v10' },
  { type: 'sphere',   label: '球体',  path: 'M12 4a8 8 0 1 0 0 16 8 8 0 0 0 0-16zM12 4v16M4 12h16' },
  { type: 'cone',     label: '圆锥',   path: 'M12 4l-8 16h16z' },
  { type: 'torus',    label: '圆环',  path: 'M12 6a6 6 0 0 1 6 6 6 6 0 0 1-6 6 6 6 0 0 1-6-6 6 6 0 0 1 6-6z' }
]

const selectedShape = ref('box')

const componentForm = ref({
  name: '',
  function: '',
  group: '生产设备',
  color: '#4a9eff',
  size: { x: 2, y: 2, z: 2 },
  quantity: 1
})

function selectPreset(preset) {
  selectedShape.value = preset.shape
  componentForm.value = {
    name: preset.name,
    function: preset.function,
    group: preset.group,
    shape: preset.shape,
    color: preset.color,
    size: { ...preset.size },
    modelPath: preset.modelPath || null,
    quantity: 1
  }
}

function addPresetDirectly(preset) {
  emit('add-component', {
    shape: preset.shape,
    name: preset.name,
    function: preset.function,
    group: preset.group,
    color: preset.color,
    size: { ...preset.size },
    modelPath: preset.modelPath || null,
    id: Date.now()
  })
}

function submitComponent() {
  if (!componentForm.value.name) {
    alert('请输入物体名称')
    return
  }
  
  const quantity = componentForm.value.quantity || 1
  for (let i = 0; i < quantity; i++) {
    emit('add-component', {
      shape: selectedShape.value,
      ...componentForm.value,
      id: Date.now() + i
    })
  }
  
  componentForm.value = {
    name: '',
    function: '',
    group: '生产设备',
    color: '#4a9eff',
    size: { x: 2, y: 2, z: 2 },
    quantity: 1
  }
}
</script>

<style scoped>
.preset-options {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
  margin-top: 10px;
}

.preset-option {
  display: flex;
  align-items: center;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.preset-option:hover {
  border-color: #4a9eff;
  background-color: #f5f9ff;
}

.preset-color {
  width: 32px;
  height: 32px;
  border-radius: 4px;
  margin-right: 12px;
  flex-shrink: 0;
}

.preset-info {
  flex: 1;
}

.preset-name {
  font-weight: 600;
  font-size: 14px;
  margin-bottom: 4px;
}

.preset-desc {
  font-size: 12px;
  color: #666;
}
</style>
