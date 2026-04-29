<template>
  <div class="app-container">
    <div class="sidebar">
      <div class="sidebar-header">
        <h1>厂房布置系统</h1>
      </div>
      <div class="sidebar-content">
        <FactoryTemplates 
          :factory-templates="factoryTemplates" 
          :current-template="currentTemplate"
          :placed-components="placedComponents"
          @select-template="selectTemplate"
          @save-template="saveTemplate"
        />
        
        <FactorySettings :factory-size="factorySize" @update:factory-size="updateFactorySize" />

        <PresetManager
          :presets="customPresets"
          @update:presets="handlePresetUpdate"
          @add-preset="addPresetToPool"
        />

        <AddComponentForm @add-component="addComponent" />
        
        <ComponentPool
          :components="aggregatedComponents"
          @drag-component="dragComponentFromPool"
          @delete-component="handlePoolDelete"
        />

        <ZoneManager
          :zones="zones"
          :placed-components="placedComponents"
          :factory-size="factorySize"
          @update:zones="zones = $event"
        />
      </div>
    </div>
    
    <div class="viewport">
      <FactoryScene 
        :factory-size="factorySize"
        :placed-components="placedComponents"
        :dragging-component="draggingComponent"
        @place-component="placeComponent"
        @update-component="updateComponent"
        @remove-placed-component="removePlacedComponent"
        @request-delete="handlePropertyDelete"
        ref="factoryScene"
      />
      
      <div class="viewport-toolbar">
        <button 
          class="tool-btn" 
          @click="undo"
          title="撤销 (Ctrl+Z)"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 7v6h6"/>
            <path d="M21 17a9 9 0 0 0-9-9 9 9 0 0 0-6 2.3L3 13"/>
          </svg>
        </button>
        <button 
          class="tool-btn" 
          @click="redo"
          title="重做 (Ctrl+Y)"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 7v6h-6"/>
            <path d="M3 17a9 9 0 0 1 9-9 9 9 0 0 1 6 2.3l3 2.7"/>
          </svg>
        </button>
        <button 
          class="tool-btn" 
          :class="{ active: transformMode === 'translate' }"
          @click="transformMode = 'translate'"
          title="移动"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 9l-3 3 3 3M9 5l3-3 3 3M15 19l-3 3-3-3M19 9l3 3-3 3M2 12h20M12 2v20"/>
          </svg>
        </button>
        <button 
          class="tool-btn" 
          :class="{ active: transformMode === 'rotate' }"
          @click="transformMode = 'rotate'"
          title="旋转"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21.5 2v6h-6M2.5 22v-6h6M2 11.5a10 10 0 0 1 18.8-4.3M22 12.5a10 10 0 0 1-18.8 4.2"/>
          </svg>
        </button>
        <button 
          class="tool-btn" 
          :class="{ active: transformMode === 'scale' }"
          @click="transformMode = 'scale'"
          title="缩放"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM17 8v6M14 11h6"/>
          </svg>
        </button>
        <button 
          class="tool-btn"
          @click="toggleCamera"
          title="切换视图"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 3h18v18H3z"/>
            <path d="M3 9h18M9 3v18"/>
          </svg>
        </button>
        <div class="grid-snap-control">
          <button
            class="tool-btn"
            :class="{ active: gridSnapEnabled }"
            @click="toggleGridSnap"
            title="网格吸附"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M3 3v18M21 3v18M3 9h18M3 15h18M9 3v18M15 3v18"/>
            </svg>
          </button>
          <select v-model="gridSnapSize" class="grid-snap-select" @change="updateGridSnap">
            <option :value="0.5">0.5m</option>
            <option :value="1">1m</option>
            <option :value="2">2m</option>
          </select>
        </div>
        <button
          class="tool-btn"
          @click="openEditDialog"
          :disabled="!selectedId"
          title="编辑选中设备"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
            <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
          </svg>
        </button>
      </div>
      
      <!-- 编辑弹窗 -->
      <div v-if="showEditDialog" class="edit-dialog-overlay">
        <div class="edit-dialog">
          <div class="edit-dialog-header">
            <h3>编辑设备</h3>
            <button class="close-btn" @click="showEditDialog = false">&times;</button>
          </div>
          <div class="edit-dialog-content">
            <div class="form-row">
              <label>名称:</label>
              <input v-model="editForm.name" />
            </div>
            <div class="form-row">
              <label>功能:</label>
              <input v-model="editForm.function" />
            </div>
            <div class="form-row">
              <label>分组:</label>
              <select v-model="editForm.group">
                <option value="生产设备">生产设备</option>
                <option value="仓储货架">仓储货架</option>
                <option value="办公设施">办公设施</option>
                <option value="其他">其他</option>
              </select>
            </div>
            <div class="form-row">
              <label>颜色:</label>
              <input type="color" v-model="editForm.color" />
            </div>
          </div>
          <div class="edit-dialog-actions">
            <button class="btn cancel-btn" @click="showEditDialog = false">取消</button>
            <button class="btn save-btn" @click="saveEdit">保存</button>
          </div>
        </div>
      </div>
      
      <div class="viewport-info">
        <div class="factory-info">
          <span>厂房尺寸: <strong>{{ factorySize.width }}m × {{ factorySize.depth }}m × {{ factorySize.height }}m</strong></span>
          <span>已放置物体: <strong>{{ placedComponents.length }}</strong> 个</span>
          <span>鼠标: <strong>({{ factoryScene?.mouseWorldPos?.x ?? 0 }}, {{ factoryScene?.mouseWorldPos?.z ?? 0 }})</strong></span>
        </div>
      </div>
    </div>

    <PropertiesPanel
      v-if="selectedId"
      :component="selectedComponent"
      @update="handlePropertyUpdate"
      @delete="handlePropertyDelete"
      @close="selectedId = null"
    />

    <ConfirmModal
      :show="showDeleteConfirm"
      title="删除设备"
      message="确定要删除这个设备吗？此操作可以通过撤销恢复。"
      @confirm="confirmDelete"
      @cancel="showDeleteConfirm = false"
    />
  </div>
</template>

<script setup>
import { ref, provide, computed } from 'vue'
import FactorySettings from './components/FactorySettings.vue'
import AddComponentForm from './components/AddComponentForm.vue'
import ComponentPool from './components/ComponentPool.vue'
import FactoryScene from './components/FactoryScene.vue'
import FactoryTemplates from './components/FactoryTemplates.vue'
import PropertiesPanel from './components/PropertiesPanel.vue'
import ZoneManager from './components/ZoneManager.vue'
import ConfirmModal from './components/ConfirmModal.vue'
import PresetManager from './components/PresetManager.vue'

const factorySize = ref({
  width: 30,
  depth: 20,
  height: 8
})

const gridSnapEnabled = ref(true)
const gridSnapSize = ref(1)

function toggleGridSnap() {
  gridSnapEnabled.value = !gridSnapEnabled.value
  if (factoryScene.value) {
    factoryScene.value.updateGridSnap(gridSnapEnabled.value ? gridSnapSize.value : 0)
  }
}

function updateGridSnap() {
  if (factoryScene.value && gridSnapEnabled.value) {
    factoryScene.value.updateGridSnap(gridSnapSize.value)
  }
}

const PRESETS_STORAGE_KEY = 'factory-device-presets'

const DEFAULT_PRESETS = [
  { id: 1, name: '叉车', function: '物料搬运', group: '搬运设备', shape: 'box', color: '#ff6b6b', size: { x: 2, y: 2, z: 1.5 }, modelPath: null },
  { id: 2, name: '货架', function: '货物存储', group: '仓储货架', shape: 'box', color: '#4ecdc4', size: { x: 1, y: 3, z: 2 }, modelPath: null },
  { id: 3, name: '机床', function: '金属加工', group: '生产设备', shape: 'box', color: '#45b7d1', size: { x: 3, y: 2, z: 2 }, modelPath: null },
  { id: 4, name: '传送带', function: '物料传输', group: '输送设备', shape: 'box', color: '#96ceb4', size: { x: 5, y: 1, z: 0.5 }, modelPath: null },
  { id: 5, name: '工作台', function: '操作平台', group: '生产设备', shape: 'box', color: '#ffeaa7', size: { x: 2, y: 1, z: 1.5 }, modelPath: null },
  { id: 6, name: '配电箱', function: '电力控制', group: '电气设备', shape: 'box', color: '#dfe6e9', size: { x: 0.8, y: 1.5, z: 0.6 }, modelPath: null }
]

function loadPresets() {
  const stored = localStorage.getItem(PRESETS_STORAGE_KEY)
  return stored ? JSON.parse(stored) : DEFAULT_PRESETS
}

function savePresets(presets) {
  localStorage.setItem(PRESETS_STORAGE_KEY, JSON.stringify(presets))
}

const customPresets = ref(loadPresets())

provide('customPresets', customPresets)

function handlePresetUpdate(presets) {
  customPresets.value = presets
  savePresets(presets)
}

function addPresetToPool(preset) {
  saveHistory()
  const comp = {
    shape: preset.shape,
    name: preset.name,
    function: preset.function,
    group: preset.group,
    color: preset.color,
    size: { ...preset.size },
    modelPath: preset.modelPath,
    id: Date.now()
  }
  componentPool.value.push(comp)
}

const componentPool = ref([])
const placedComponents = ref([])
const draggingComponent = ref(null)
const transformMode = ref('translate')
const factoryScene = ref(null)
const selectedId = ref(null)
const showEditDialog = ref(false)
const editForm = ref({})
const editingComponentId = ref(null)
const zones = ref([])
const showDeleteConfirm = ref(false)
const pendingDeleteId = ref(null)

const history = ref([])
const historyIndex = ref(-1)
const MAX_HISTORY = 50

const factoryTemplates = ref([
  {
    id: 1,
    name: '小型厂房',
    size: { width: 20, depth: 15, height: 6 }
  },
  {
    id: 2,
    name: '中型厂房',
    size: { width: 30, depth: 20, height: 8 }
  },
  {
    id: 3,
    name: '大型厂房',
    size: { width: 50, depth: 30, height: 10 }
  }
])

const currentTemplate = ref(null)

const aggregatedComponents = computed(() => {
  const aggregated = {}
  componentPool.value.forEach(component => {
    const key = `${component.shape}-${component.name}-${component.color}-${component.size.x}-${component.size.y}-${component.size.z}`
    if (!aggregated[key]) {
      aggregated[key] = {
        ...component,
        count: 0
      }
    }
    aggregated[key].count++
  })
  return Object.values(aggregated)
})

provide('transformMode', transformMode)
provide('factorySize', factorySize)
provide('placedComponents', placedComponents)
provide('selectedId', selectedId)
provide('zones', zones)

const selectedComponent = computed(() =>
  placedComponents.value.find(c => c.id === selectedId.value)
)

function handlePropertyUpdate(id, updates) {
  const index = placedComponents.value.findIndex(c => c.id === id)
  if (index !== -1) {
    saveHistory()
    placedComponents.value[index] = { ...placedComponents.value[index], ...updates }
  }
}

function handlePropertyDelete(id) {
  pendingDeleteId.value = id
  showDeleteConfirm.value = true
}

function confirmDelete() {
  if (pendingDeleteId.value) {
    removePlacedComponent(pendingDeleteId.value)
    selectedId.value = null
  }
  showDeleteConfirm.value = false
  pendingDeleteId.value = null
}

function openEditDialog() {
  if (selectedId.value) {
    const component = placedComponents.value.find(c => c.id === selectedId.value)
    if (component) {
      editForm.value = { ...component }
      editingComponentId.value = selectedId.value
      showEditDialog.value = true
    }
  }
}

function saveEdit() {
  if (editingComponentId.value) {
    const index = placedComponents.value.findIndex(c => c.id === editingComponentId.value)
    if (index !== -1) {
      saveHistory()
      placedComponents.value[index] = { ...editForm.value }
      showEditDialog.value = false
    }
  }
}

function updateFactorySize(newSize) {
  factorySize.value = newSize
  currentTemplate.value = null
}

function addComponent(component) {
  componentPool.value.push(component)
}

function dragComponentFromPool(aggregatedComp) {
  const key = `${aggregatedComp.shape}-${aggregatedComp.name}-${aggregatedComp.color}-${aggregatedComp.size.x}-${aggregatedComp.size.y}-${aggregatedComp.size.z}`
  const index = componentPool.value.findIndex(c =>
    `${c.shape}-${c.name}-${c.color}-${c.size.x}-${c.size.y}-${c.size.z}` === key
  )

  if (index !== -1) {
    // Deep clone to avoid reference issues with Vue reactivity
    const component = JSON.parse(JSON.stringify(componentPool.value[index]))
    draggingComponent.value = component
    // 不要从componentPool中移除，因为aggregatedComponents是计算属性，会自动更新
    // 当组件被放置到场景中时，会通过placeComponent函数处理
  }
}

function startDrag(component) {
  // Deep clone to avoid reference issues with Vue reactivity
  draggingComponent.value = JSON.parse(JSON.stringify(component))
}

function handlePoolDelete(aggregatedComp) {
  const key = `${aggregatedComp.shape}-${aggregatedComp.name}-${aggregatedComp.color}-${aggregatedComp.size.x}-${aggregatedComp.size.y}-${aggregatedComp.size.z}`
  const index = componentPool.value.findIndex(c =>
    `${c.shape}-${c.name}-${c.color}-${c.size.x}-${c.size.y}-${c.size.z}` === key
  )
  if (index !== -1) {
    componentPool.value.splice(index, 1)
  }
}

function saveHistory() {
  const state = {
    placedComponents: JSON.parse(JSON.stringify(placedComponents.value)),
    componentPool: JSON.parse(JSON.stringify(componentPool.value))
  }
  
  if (historyIndex.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyIndex.value + 1)
  }
  
  history.value.push(state)
  if (history.value.length > MAX_HISTORY) {
    history.value.shift()
  } else {
    historyIndex.value++
  }
}

function placeComponent(component, position) {
  saveHistory()
  placedComponents.value.push({
    id: Date.now(),
    ...component,
    position,
    rotation: { x: 0, y: 0, z: 0 },
    scale: { x: 1, y: 1, z: 1 }
  })
  
  // 从componentPool中移除被放置的组件
  const key = `${component.shape}-${component.name}-${component.color}-${component.size.x}-${component.size.y}-${component.size.z}`
  const index = componentPool.value.findIndex(c =>
    `${c.shape}-${c.name}-${c.color}-${c.size.x}-${c.size.y}-${c.size.z}` === key
  )
  if (index !== -1) {
    componentPool.value.splice(index, 1)
  }
  
  draggingComponent.value = null
}

function updateComponent(id, updates) {
  saveHistory()
  const index = placedComponents.value.findIndex(c => c.id === id)
  if (index !== -1) {
    placedComponents.value[index] = { ...placedComponents.value[index], ...updates }
  }
}

function removePlacedComponent(id) {
  saveHistory()
  const component = placedComponents.value.find(c => c.id === id)
  if (component) {
    const { id: _, ...compWithoutId } = component
    componentPool.value.push(compWithoutId)
  }
  placedComponents.value = placedComponents.value.filter(c => c.id !== id)
}

function undo() {
  if (historyIndex.value > 0) {
    historyIndex.value--
    const state = history.value[historyIndex.value]
    placedComponents.value = JSON.parse(JSON.stringify(state.placedComponents))
    componentPool.value = JSON.parse(JSON.stringify(state.componentPool))
  }
}

function redo() {
  if (historyIndex.value < history.value.length - 1) {
    historyIndex.value++
    const state = history.value[historyIndex.value]
    placedComponents.value = JSON.parse(JSON.stringify(state.placedComponents))
    componentPool.value = JSON.parse(JSON.stringify(state.componentPool))
  }
}

function toggleCamera() {
  if (factoryScene.value) {
    factoryScene.value.toggleCamera()
  }
}

function selectTemplate(template) {
  currentTemplate.value = template.id
  factorySize.value = { ...template.size }
  
  if (template.components) {
    placedComponents.value = template.components.map((comp, index) => ({
      ...comp,
      id: Date.now() + index
    }))
  } else {
    placedComponents.value = []
  }
}

function saveTemplate(name, components) {
  const newTemplate = {
    id: Date.now(),
    name,
    size: { ...factorySize.value },
    components: components.map(comp => {
      const { id, ...compWithoutId } = comp
      return compWithoutId
    })
  }
  factoryTemplates.value.push(newTemplate)
}

// 添加键盘事件监听
window.addEventListener('keydown', (event) => {
  if ((event.ctrlKey || event.metaKey) && event.key === 'z') {
    event.preventDefault()
    undo()
  } else if ((event.ctrlKey || event.metaKey) && event.key === 'y') {
    event.preventDefault()
    redo()
  } else if (event.key === 'Delete' || event.key === 'Backspace') {
    event.preventDefault()
    if (selectedId.value) {
      removePlacedComponent(selectedId.value)
      selectedId.value = null
    }
  }
})
</script>

<style scoped>
/* 编辑弹窗样式 */
.edit-dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.edit-dialog {
  background: #2c3e50;
  border-radius: 8px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  width: 400px;
  max-width: 90%;
  color: #fff;
}

.edit-dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #34495e;
}

.edit-dialog-header h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.close-btn {
  background: none;
  border: none;
  color: #fff;
  font-size: 24px;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background 0.2s;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.edit-dialog-content {
  padding: 20px;
}

.form-row {
  margin-bottom: 15px;
}

.form-row label {
  display: block;
  margin-bottom: 5px;
  font-size: 14px;
  color: #bdc3c7;
}

.form-row input,
.form-row select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #34495e;
  border-radius: 4px;
  background: #34495e;
  color: #fff;
  font-size: 14px;
}

.form-row input[type="color"] {
  height: 40px;
  padding: 2px;
}

.form-row select {
  cursor: pointer;
}

.edit-dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  padding: 20px;
  border-top: 1px solid #34495e;
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.save-btn {
  background: #3498db;
  color: #fff;
}

.save-btn:hover {
  background: #2980b9;
}

.cancel-btn {
  background: #7f8c8d;
  color: #fff;
}

.cancel-btn:hover {
  background: #95a5a6;
}
</style>
