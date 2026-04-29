<template>
  <div class="section zone-manager">
    <h3 class="section-title">区域管理</h3>

    <div v-if="!isCreating" class="zone-actions">
      <button class="btn" @click="startCreateZone">
        <span>+</span> 添加区域
      </button>
    </div>

    <div v-if="isCreating" class="zone-create-form">
      <div class="form-group">
        <label>区域名称</label>
        <input type="text" v-model="newZone.name" placeholder="例如：项目A区" />
      </div>
      <div class="form-row-group">
        <div class="form-group">
          <label>X (中心)</label>
          <input type="number" v-model.number="newZone.bounds.x" step="1" />
        </div>
        <div class="form-group">
          <label>Z (中心)</label>
          <input type="number" v-model.number="newZone.bounds.z" step="1" />
        </div>
      </div>
      <div class="form-row-group">
        <div class="form-group">
          <label>宽度</label>
          <input type="number" v-model.number="newZone.bounds.width" min="1" step="1" />
        </div>
        <div class="form-group">
          <label>深度</label>
          <input type="number" v-model.number="newZone.bounds.depth" min="1" step="1" />
        </div>
      </div>
      <div class="form-group">
        <label>颜色</label>
        <input type="color" v-model="newZone.color" />
      </div>
      <div class="form-actions">
        <button class="btn btn-secondary" @click="cancelCreate">取消</button>
        <button class="btn" @click="confirmCreate">确认创建</button>
      </div>
    </div>

    <div class="zone-list">
      <div
        v-for="zone in localZones"
        :key="zone.id"
        class="zone-item"
        :class="{ locked: zone.locked, selected: selectedZoneId === zone.id }"
        @click="selectZone(zone.id)"
      >
        <div class="zone-color" :style="{ backgroundColor: zone.color }"></div>
        <div class="zone-info">
          <div class="zone-name">{{ zone.name }}</div>
          <div class="zone-meta">
            {{ zone.bounds.width }}×{{ zone.bounds.depth }}m
            <span class="zone-occupancy">{{ getZoneOccupancy(zone) }}</span>
          </div>
        </div>
        <button
          class="lock-btn"
          :class="{ active: zone.locked }"
          @click.stop="toggleLock(zone)"
          :title="zone.locked ? '解锁区域' : '锁定区域'"
        >
          {{ zone.locked ? '🔒' : '🔓' }}
        </button>
        <button
          class="delete-zone-btn"
          @click.stop="deleteZone(zone.id)"
          title="删除区域"
        >
          ×
        </button>
      </div>
      <div v-if="localZones.length === 0 && !isCreating" class="zone-empty">
        暂无区域，请点击"添加区域"创建
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  zones: {
    type: Array,
    default: () => []
  },
  placedComponents: {
    type: Array,
    default: () => []
  },
  factorySize: {
    type: Object,
    default: () => ({ width: 30, depth: 20 })
  }
})

const emit = defineEmits(['update:zones'])

const localZones = ref([...props.zones])
const isCreating = ref(false)
const selectedZoneId = ref(null)

const newZone = ref({
  name: '',
  bounds: { x: 0, z: 0, width: 10, depth: 10 },
  color: '#4ecdc4',
  locked: false
})

watch(() => props.zones, (newZones) => {
  localZones.value = [...newZones]
}, { deep: true })

function startCreateZone() {
  isCreating.value = true
  newZone.value = {
    name: '',
    bounds: { x: 0, z: 0, width: 10, depth: 10 },
    color: '#4ecdc4',
    locked: false
  }
}

function cancelCreate() {
  isCreating.value = false
}

function confirmCreate() {
  if (!newZone.value.name.trim()) {
    alert('请输入区域名称')
    return
  }
  const zone = {
    id: Date.now(),
    name: newZone.value.name,
    bounds: { ...newZone.value.bounds },
    color: newZone.value.color,
    locked: newZone.value.locked
  }
  localZones.value.push(zone)
  emit('update:zones', localZones.value)
  isCreating.value = false
}

function selectZone(id) {
  selectedZoneId.value = selectedZoneId.value === id ? null : id
}

function toggleLock(zone) {
  zone.locked = !zone.locked
  emit('update:zones', localZones.value)
}

function deleteZone(id) {
  if (confirm('确定要删除这个区域吗？')) {
    localZones.value = localZones.value.filter(z => z.id !== id)
    emit('update:zones', localZones.value)
    if (selectedZoneId.value === id) {
      selectedZoneId.value = null
    }
  }
}

function getZoneBounds(zone) {
  return {
    minX: zone.bounds.x - zone.bounds.width / 2,
    maxX: zone.bounds.x + zone.bounds.width / 2,
    minZ: zone.bounds.z - zone.bounds.depth / 2,
    maxZ: zone.bounds.z + zone.bounds.depth / 2
  }
}

function isPointInZone(x, z, zone) {
  const b = getZoneBounds(zone)
  return x >= b.minX && x <= b.maxX && z >= b.minZ && z <= b.maxZ
}

function getZoneOccupancy(zone) {
  const b = getZoneBounds(zone)
  const zoneArea = zone.bounds.width * zone.bounds.depth
  let occupied = 0
  props.placedComponents.forEach(comp => {
    if (isPointInZone(comp.position.x, comp.position.z, zone)) {
      occupied += comp.size.x * comp.size.z
    }
  })
  const pct = zoneArea > 0 ? (occupied / zoneArea * 100) : 0
  return pct.toFixed(1) + '%'
}

defineExpose({ selectedZoneId })
</script>

<style scoped>
.zone-manager {
  border-top: 1px solid var(--border-color);
  padding-top: 16px;
}

.zone-actions {
  margin-bottom: 12px;
}

.zone-create-form {
  background: var(--background-light);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 14px;
  margin-bottom: 12px;
}

.form-group {
  margin-bottom: 10px;
}

.form-group label {
  display: block;
  font-size: 11px;
  color: var(--text-secondary);
  margin-bottom: 4px;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 7px 9px;
  background: var(--background-medium);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-primary);
  font-size: 12px;
}

.form-group input:focus {
  outline: none;
  border-color: var(--primary-color);
}

.form-group input[type="color"] {
  height: 30px;
  padding: 2px;
  cursor: pointer;
}

.form-row-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-bottom: 10px;
}

.form-row-group .form-group {
  margin-bottom: 0;
}

.form-actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  margin-top: 12px;
}

.form-actions .btn {
  padding: 7px 14px;
  font-size: 12px;
}

.zone-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.zone-item {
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

.zone-item:hover {
  border-color: var(--primary-color);
}

.zone-item.selected {
  border-color: var(--primary-color);
  background: rgba(0, 102, 204, 0.1);
}

.zone-item.locked {
  opacity: 0.7;
}

.zone-color {
  width: 16px;
  height: 16px;
  border-radius: 3px;
  flex-shrink: 0;
}

.zone-info {
  flex: 1;
  min-width: 0;
}

.zone-name {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.zone-meta {
  font-size: 11px;
  color: var(--text-muted);
  display: flex;
  gap: 6px;
  align-items: center;
}

.zone-occupancy {
  color: var(--secondary-color);
  font-weight: 600;
}

.lock-btn,
.delete-zone-btn {
  background: none;
  border: none;
  font-size: 14px;
  cursor: pointer;
  padding: 4px;
  opacity: 0.5;
  transition: opacity 0.2s;
}

.lock-btn:hover,
.delete-zone-btn:hover {
  opacity: 1;
}

.delete-zone-btn {
  color: #ff4a4a;
}

.zone-empty {
  text-align: center;
  padding: 16px;
  color: var(--text-muted);
  font-size: 12px;
}
</style>
