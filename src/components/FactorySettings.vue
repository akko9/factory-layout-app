<template>
  <div class="section">
    <h3 class="section-title">厂房设置</h3>
    <div class="size-inputs">
      <div class="form-group">
        <label>宽度 (m)</label>
        <input type="number" v-model.number="localSize.width" min="5" max="100" @change="updateSize" />
      </div>
      <div class="form-group">
        <label>深度 (m)</label>
        <input type="number" v-model.number="localSize.depth" min="5" max="100" @change="updateSize" />
      </div>
      <div class="form-group">
        <label>高度 (m)</label>
        <input type="number" v-model.number="localSize.height" min="3" max="30" @change="updateSize" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  factorySize: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['update:factorySize'])

const localSize = ref({ ...props.factorySize })

watch(() => props.factorySize, (newSize) => {
  localSize.value = { ...newSize }
}, { deep: true })

function updateSize() {
  emit('update:factorySize', { ...localSize.value })
}
</script>
