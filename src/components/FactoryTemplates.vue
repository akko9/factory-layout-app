<template>
  <div class="section">
    <h3 class="section-title">厂房模板</h3>
    <div class="template-list">
      <div 
        v-for="template in factoryTemplates" 
        :key="template.id"
        class="template-item"
        :class="{ active: currentTemplate === template.id }"
        @click="$emit('select-template', template)"
      >
        <span class="template-name">{{ template.name }}</span>
        <span class="template-size">
          {{ template.size.width }}×{{ template.size.depth }}×{{ template.size.height }}
        </span>
      </div>
    </div>
    <div class="save-template">
      <input 
        type="text" 
        v-model="templateName" 
        placeholder="输入模板名称"
        @keyup.enter="saveCurrentAsTemplate"
      />
      <button class="btn btn-secondary" @click="saveCurrentAsTemplate" style="text-align: center;">
        保存模板
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  factoryTemplates: {
    type: Array,
    required: true
  },
  currentTemplate: {
    type: Number,
    default: null
  },
  placedComponents: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['select-template', 'save-template'])

const templateName = ref('')

function saveCurrentAsTemplate() {
  if (!templateName.value.trim()) {
    alert('请输入模板名称')
    return
  }
  emit('save-template', templateName.value, props.placedComponents)
  templateName.value = ''
}
</script>

<style scoped>
.template-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 12px;
}

.template-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  background: #2d2d2d;
  border: 1px solid #444;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.template-item:hover {
  border-color: #666;
  background: #3d3d3d;
}

.template-item.active {
  border-color: #4a9eff;
  background: #2a3a4a;
}

.template-name {
  font-size: 13px;
  font-weight: 500;
}

.template-size {
  font-size: 11px;
  color: #888;
}

.save-template {
  display: flex;
  gap: 8px;
}

.save-template input {
  flex: 1;
  padding: 8px 10px;
  background: #2d2d2d;
  border: 1px solid #444;
  border-radius: 6px;
  color: #fff;
  font-size: 13px;
}

.save-template input:focus {
  outline: none;
  border-color: #4a9eff;
}

.save-template .btn {
  padding: 8px 16px;
  font-size: 13px;
}
</style>
