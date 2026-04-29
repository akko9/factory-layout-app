<template>
  <div class="section preset-manager">
    <div class="section-header" @click="isExpanded = !isExpanded">
      <h3 class="section-title">设备预设</h3>
      <span class="expand-icon" :class="{ expanded: isExpanded }">▼</span>
    </div>

    <div v-show="isExpanded" class="preset-content">
      <div class="preset-actions">
        <button class="btn" @click="startAdd">
          <span>+</span> 添加预设
        </button>
        <button class="btn btn-secondary" @click="showModelLibrary = !showModelLibrary">
          📦 模型库
        </button>
      </div>

      <!-- 模型库面板 -->
      <div v-if="showModelLibrary" class="model-library">
        <div class="library-header">
          <span>已导入的 GLB 模型</span>
          <div class="library-header-actions">
            <button class="upload-lib-btn" @click="triggerLibFileInput" title="导入GLB模型">
              + 导入模型
            </button>
            <input
              ref="libFileInput"
              type="file"
              accept=".glb,.gltf"
              style="display: none"
              @change="handleLibFileSelect"
            />
            <button class="close-lib-btn" @click="showModelLibrary = false">×</button>
          </div>
        </div>
        <div v-if="importedModels.length === 0" class="library-empty">
          暂无导入的模型<br/>点击上方「导入模型」上传 GLB 文件
        </div>
        <div v-for="model in importedModels" :key="model.id" class="library-item">
          <span class="model-name">📦 {{ model.name }}</span>
          <button class="delete-model-btn" @click="deleteModel(model.id)" title="删除">×</button>
        </div>
      </div>

      <!-- 预设列表 -->
      <div class="preset-list">
        <div
          v-for="preset in localPresets"
          :key="preset.id"
          class="preset-item"
          :class="{ selected: selectedPresetId === preset.id }"
          @click="selectPreset(preset)"
        >
          <div class="preset-color" :style="{ backgroundColor: preset.color }"></div>
          <div class="preset-info">
            <div class="preset-name">{{ preset.name }}</div>
            <div class="preset-meta">
              <span class="preset-shape">{{ getShapeLabel(preset.shape) }}</span>
              <span class="preset-size">{{ preset.size.x }}×{{ preset.size.y }}×{{ preset.size.z }}</span>
              <span v-if="preset.shape === 'glb'" class="preset-glb-badge">GLB</span>
            </div>
          </div>
          <div class="preset-actions-btns">
            <button class="edit-btn" @click.stop="startEdit(preset)" title="编辑">✎</button>
            <button class="delete-btn" @click.stop="deletePreset(preset.id)" title="删除">×</button>
          </div>
        </div>
        <div v-if="localPresets.length === 0" class="preset-empty">
          暂无预设，请添加
        </div>
      </div>

      <!-- 编辑/添加表单 -->
      <div v-if="isEditing" class="preset-form">
        <div class="form-title">{{ editingPreset ? '编辑预设' : '添加预设' }}</div>

        <div class="form-group">
          <label>名称</label>
          <input type="text" v-model="form.name" placeholder="输入设备名称" />
        </div>

        <div class="form-group">
          <label>功能</label>
          <input type="text" v-model="form.function" placeholder="描述设备功能" />
        </div>

        <div class="form-group">
          <label>分组</label>
          <select v-model="form.group">
            <option value="生产设备">生产设备</option>
            <option value="仓储货架">仓储货架</option>
            <option value="搬运设备">搬运设备</option>
            <option value="输送设备">输送设备</option>
            <option value="电气设备">电气设备</option>
            <option value="其他">其他</option>
          </select>
        </div>

        <div class="form-group">
          <label>形状</label>
          <div class="shape-select">
            <div
              v-for="shape in shapeOptions"
              :key="shape.type"
              class="shape-option"
              :class="{ selected: form.shape === shape.type }"
              @click="selectShape(shape.type)"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path :d="shape.path" />
              </svg>
              <span>{{ shape.label }}</span>
            </div>
          </div>
        </div>

        <!-- GLB 上传（shape 为 glb 时显示） -->
        <div v-if="form.shape === 'glb'" class="form-group">
          <label>选择模型</label>
          <input
            ref="fileInput"
            type="file"
            accept=".glb,.gltf"
            style="display: none"
            @change="handleFileSelect"
          />
          <!-- 已有模型列表 -->
          <div v-if="importedModels.length > 0" class="glb-model-list">
            <div
              v-for="model in importedModels"
              :key="model.id"
              class="glb-model-item"
              :class="{ selected: form.modelPath === model.objectUrl }"
              @click="selectGlbModel(model)"
            >
              <span>📦 {{ model.name }}</span>
            </div>
            <div class="glb-divider">
              <span>— 或上传新模型 —</span>
              <button class="upload-new-btn" @click.stop="triggerFileInput">+ 选择文件</button>
            </div>
          </div>
          <!-- 无模型时直接显示上传 -->
          <div v-else class="glb-upload-area" @click="triggerFileInput">
            <div class="glb-placeholder">
              点击选择 .glb / .gltf 文件
            </div>
          </div>
          <!-- 已选模型显示 -->
          <div v-if="form.modelName && form.shape === 'glb'" class="glb-selected-display">
            <span>已选: 📦 {{ form.modelName }}</span>
            <button class="clear-glb-btn" @click.stop="clearGlb">× 清除</button>
          </div>
        </div>

        <!-- 尺寸输入（非 GLB 时显示） -->
        <div v-if="form.shape !== 'glb'" class="form-group">
          <label>尺寸 (m)</label>
          <div class="size-inputs">
            <div class="size-field">
              <span class="size-label">长(X)</span>
              <input type="number" v-model.number="form.size.x" min="0.1" step="0.1" />
            </div>
            <div class="size-field">
              <span class="size-label">高(Y)</span>
              <input type="number" v-model.number="form.size.y" min="0.1" step="0.1" />
            </div>
            <div class="size-field">
              <span class="size-label">宽(Z)</span>
              <input type="number" v-model.number="form.size.z" min="0.1" step="0.1" />
            </div>
          </div>
        </div>

        <div class="form-group">
          <label>颜色</label>
          <input type="color" v-model="form.color" />
        </div>

        <div class="form-group">
          <label>添加到组件池数量</label>
          <input type="number" v-model.number="form.quantity" min="1" max="100" />
        </div>

        <div class="form-actions">
          <button class="btn btn-secondary" @click="cancelEdit">取消</button>
          <button class="btn" @click="savePreset">
            {{ editingPreset ? '保存修改' : '确认添加' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  presets: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:presets', 'add-preset'])

const STORAGE_KEY = 'factory-device-presets'
const MODELS_KEY = 'factory-imported-models'

const isExpanded = ref(true)
const isEditing = ref(false)
const editingPreset = ref(null)
const selectedPresetId = ref(null)
const showModelLibrary = ref(false)
const fileInput = ref(null)
const libFileInput = ref(null)

const shapeOptions = [
  { type: 'box',      label: '长方体', path: 'M3 8h18v12H3z' },
  { type: 'cube',     label: '正方体', path: 'M6 6h12v12H6z' },
  { type: 'cylinder', label: '圆柱',   path: 'M12 7a7 3 0 1 1 0 6M5 7v10M19 7v10' },
  { type: 'sphere',   label: '球体',  path: 'M12 4a8 8 0 1 0 0 16 8 8 0 0 0 0-16z' },
  { type: 'cone',     label: '圆锥',   path: 'M12 4l-8 16h16z' },
  { type: 'torus',    label: '圆环',  path: 'M12 6a6 6 0 0 1 6 6 6 6 0 0 1-6 6 6 6 0 0 1-6-6 6 6 0 0 1 6-6z' },
  { type: 'glb',      label: 'GLB模型', path: 'M3 7l9-4 9 4v10l-9 4-9-4zM12 3v18M3 7l9 4 9-4M3 17l9-4 9 4' }
]

const defaultForm = () => ({
  name: '',
  function: '',
  group: '生产设备',
  shape: 'box',
  color: '#4a9eff',
  size: { x: 2, y: 2, z: 2 },
  modelPath: null,
  modelName: null,
  quantity: 1
})

const form = ref(defaultForm())

const localPresets = ref([...props.presets])
const importedModels = ref(
  JSON.parse(localStorage.getItem(MODELS_KEY) || '[]')
)

watch(() => props.presets, (newPresets) => {
  localPresets.value = [...newPresets]
}, { deep: true })

function getShapeLabel(shape) {
  const labels = {
    box: '长方体', cube: '正方体', cylinder: '圆柱',
    sphere: '球体', cone: '圆锥', torus: '圆环', glb: 'GLB模型'
  }
  return labels[shape] || shape
}

function selectShape(type) {
  form.value.shape = type
  if (type !== 'glb') {
    form.value.modelPath = null
    form.value.modelName = null
  }
}

function startAdd() {
  editingPreset.value = null
  form.value = defaultForm()
  isEditing.value = true
}

function startEdit(preset) {
  editingPreset.value = preset
  form.value = {
    name: preset.name,
    function: preset.function,
    group: preset.group,
    shape: preset.shape,
    color: preset.color,
    size: { ...preset.size },
    modelPath: preset.modelPath || null,
    modelName: preset.modelName || null,
    quantity: 1
  }
  isEditing.value = true
}

function cancelEdit() {
  isEditing.value = false
  editingPreset.value = null
  form.value = defaultForm()
}

function savePreset() {
  if (!form.value.name.trim()) {
    alert('请输入预设名称')
    return
  }

  if (form.value.shape === 'glb' && !form.value.modelPath) {
    alert('请先选择一个 GLB 模型文件')
    return
  }

  if (editingPreset.value) {
    const idx = localPresets.value.findIndex(p => p.id === editingPreset.value.id)
    if (idx !== -1) {
      localPresets.value[idx] = {
        ...editingPreset.value,
        name: form.value.name,
        function: form.value.function,
        group: form.value.group,
        shape: form.value.shape,
        color: form.value.color,
        size: { ...form.value.size },
        modelPath: form.value.modelPath,
        modelName: form.value.modelName
      }
    }
  } else {
    const newPreset = {
      id: Date.now(),
      name: form.value.name,
      function: form.value.function,
      group: form.value.group,
      shape: form.value.shape,
      color: form.value.color,
      size: { ...form.value.size },
      modelPath: form.value.modelPath,
      modelName: form.value.modelName
    }
    localPresets.value.push(newPreset)

    // 如果有数量，自动添加到组件池
    if (form.value.quantity > 0) {
      for (let i = 0; i < form.value.quantity; i++) {
        emit('add-preset', { ...newPreset, id: Date.now() + i })
      }
    }
  }

  emit('update:presets', localPresets.value)
  savePresetsToStorage()
  cancelEdit()
}

function deletePreset(id) {
  if (confirm('确定要删除这个预设吗？')) {
    localPresets.value = localPresets.value.filter(p => p.id !== id)
    emit('update:presets', localPresets.value)
    savePresetsToStorage()
    if (selectedPresetId.value === id) {
      selectedPresetId.value = null
    }
  }
}

function selectPreset(preset) {
  selectedPresetId.value = preset.id
}

function savePresetsToStorage() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(localPresets.value))
}

function triggerFileInput() {
  fileInput.value?.click()
}

function handleFileSelect(event) {
  const file = event.target.files[0]
  if (!file) return

  const objectUrl = URL.createObjectURL(file)
  const model = {
    id: Date.now(),
    name: file.name.replace(/\.(glb|gltf)$/i, ''),
    fileName: file.name,
    objectUrl
  }

  importedModels.value.push(model)
  localStorage.setItem(MODELS_KEY, JSON.stringify(importedModels.value))

  form.value.modelPath = objectUrl
  form.value.modelName = file.name

  event.target.value = ''
}

function selectGlbModel(model) {
  form.value.modelPath = model.objectUrl
  form.value.modelName = model.name
}

function clearGlb() {
  form.value.modelPath = null
  form.value.modelName = null
}

function triggerLibFileInput() {
  libFileInput.value?.click()
}

function handleLibFileSelect(event) {
  const file = event.target.files[0]
  if (!file) return

  const objectUrl = URL.createObjectURL(file)
  const model = {
    id: Date.now(),
    name: file.name.replace(/\.(glb|gltf)$/i, ''),
    fileName: file.name,
    objectUrl
  }

  importedModels.value.push(model)
  localStorage.setItem(MODELS_KEY, JSON.stringify(importedModels.value))
  event.target.value = ''
}

function deleteModel(id) {
  const model = importedModels.value.find(m => m.id === id)
  if (model && model.objectUrl) {
    URL.revokeObjectURL(model.objectUrl)
  }
  importedModels.value = importedModels.value.filter(m => m.id !== id)
  localStorage.setItem(MODELS_KEY, JSON.stringify(importedModels.value))
}

</script>

<style scoped>
.preset-manager {
  border-top: 1px solid var(--border-color);
  padding-top: 16px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: pointer;
  margin-bottom: 12px;
}

.expand-icon {
  font-size: 10px;
  color: var(--text-muted);
  transition: transform 0.2s;
}

.expand-icon.expanded {
  transform: rotate(0deg);
}

.section-header .expand-icon:not(.expanded) {
  transform: rotate(-90deg);
}

.preset-actions {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.preset-actions .btn {
  flex: 1;
  padding: 10px 12px;
  font-size: 12px;
}

.model-library {
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 12px;
}

.library-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  font-size: 12px;
  color: var(--text-secondary);
  font-weight: 600;
}

.library-header-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.upload-lib-btn {
  background: linear-gradient(135deg, #9b59b6, #8e44ad);
  color: #fff;
  border: none;
  border-radius: 4px;
  padding: 5px 10px;
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.upload-lib-btn:hover {
  box-shadow: 0 3px 10px rgba(155, 89, 182, 0.4);
  transform: translateY(-1px);
}

.close-lib-btn {
  background: none;
  border: none;
  color: var(--text-muted);
  font-size: 16px;
  cursor: pointer;
  padding: 0 4px;
}

.library-empty {
  text-align: center;
  color: var(--text-muted);
  font-size: 12px;
  padding: 8px 0;
}

.library-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 8px;
  background: var(--background-medium);
  border-radius: 4px;
  margin-bottom: 4px;
}

.model-name {
  font-size: 12px;
  color: var(--text-primary);
}

.delete-model-btn {
  background: none;
  border: none;
  color: #ff4a4a;
  font-size: 14px;
  cursor: pointer;
  padding: 0 4px;
}

.preset-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

.preset-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.preset-item:hover {
  border-color: var(--primary-color);
}

.preset-item.selected {
  border-color: var(--primary-color);
  background: rgba(0, 102, 204, 0.1);
}

.preset-color {
  width: 14px;
  height: 14px;
  border-radius: 3px;
  flex-shrink: 0;
}

.preset-info {
  flex: 1;
  min-width: 0;
}

.preset-name {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.preset-meta {
  display: flex;
  gap: 6px;
  font-size: 11px;
  color: var(--text-muted);
  margin-top: 2px;
}

.preset-shape {
  background: var(--background-medium);
  padding: 1px 6px;
  border-radius: 3px;
}

.preset-size {
  font-family: 'Roboto Mono', monospace;
}

.preset-glb-badge {
  background: #9b59b6;
  color: #fff;
  padding: 1px 6px;
  border-radius: 3px;
}

.preset-actions-btns {
  display: flex;
  gap: 4px;
}

.edit-btn,
.delete-btn {
  background: none;
  border: none;
  font-size: 13px;
  cursor: pointer;
  padding: 2px 6px;
  opacity: 0.5;
  transition: opacity 0.2s;
}

.edit-btn {
  color: #4a9eff;
}

.delete-btn {
  color: #ff4a4a;
}

.edit-btn:hover,
.delete-btn:hover {
  opacity: 1;
}

.preset-empty {
  text-align: center;
  color: var(--text-muted);
  font-size: 12px;
  padding: 16px;
  border: 1px dashed var(--border-color);
  border-radius: 6px;
}

.preset-form {
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 16px;
}

.form-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 14px;
}

.form-group {
  margin-bottom: 12px;
}

.form-group label {
  display: block;
  font-size: 11px;
  color: var(--text-secondary);
  margin-bottom: 5px;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 8px 10px;
  background: var(--background-medium);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-primary);
  font-size: 13px;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--primary-color);
}

.form-group input[type="color"] {
  height: 32px;
  padding: 2px;
  cursor: pointer;
}

.shape-select {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
}

.shape-option {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 8px 4px;
  background: var(--background-medium);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.shape-option svg {
  width: 24px;
  height: 24px;
  margin-bottom: 2px;
}

.shape-option span {
  font-size: 10px;
  color: var(--text-secondary);
}

.shape-option.selected {
  border-color: var(--primary-color);
  background: rgba(0, 102, 204, 0.15);
}

.shape-option:hover {
  border-color: #666;
}

.size-inputs {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 8px;
}

.size-field {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.size-label {
  font-size: 10px;
  color: var(--text-muted);
}

.glb-upload-area {
  border: 2px dashed var(--border-color);
  border-radius: 6px;
  padding: 16px;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
}

.glb-upload-area:hover {
  border-color: var(--primary-color);
}

.glb-placeholder {
  font-size: 12px;
  color: var(--text-muted);
}

.glb-selected {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 12px;
  color: var(--text-primary);
}

.glb-model-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-bottom: 8px;
}

.glb-model-item {
  display: flex;
  align-items: center;
  padding: 8px 12px;
  background: var(--background-medium);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  cursor: pointer;
  font-size: 12px;
  color: var(--text-primary);
  transition: all 0.2s;
}

.glb-model-item:hover {
  border-color: #9b59b6;
  background: rgba(155, 89, 182, 0.1);
}

.glb-model-item.selected {
  border-color: #9b59b6;
  background: rgba(155, 89, 182, 0.2);
}

.glb-divider {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 8px 0;
  font-size: 11px;
  color: var(--text-muted);
}

.upload-new-btn {
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  padding: 6px 12px;
  font-size: 12px;
  color: #9b59b6;
  cursor: pointer;
  transition: all 0.2s;
}

.upload-new-btn:hover {
  border-color: #9b59b6;
  background: rgba(155, 89, 182, 0.1);
}

.glb-selected-display {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 12px;
  background: rgba(155, 89, 182, 0.15);
  border: 1px solid #9b59b6;
  border-radius: 6px;
  font-size: 12px;
  color: var(--text-primary);
  margin-top: 8px;
}

.clear-glb-btn {
  background: none;
  border: none;
  color: #ff4a4a;
  font-size: 16px;
  cursor: pointer;
}

.form-actions {
  display: flex;
  gap: 8px;
  margin-top: 16px;
}

.form-actions .btn {
  flex: 1;
  padding: 10px;
  font-size: 13px;
}
</style>
