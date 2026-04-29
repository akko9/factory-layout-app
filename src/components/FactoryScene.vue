<template>
  <div 
    ref="container"
    class="viewport-canvas"
    @dragover.prevent
    @drop="handleDrop"
  >
    <div v-if="selectedId" class="selected-info">
      <p>已选中: {{ selectedComponent?.name }}</p>
      <button class="btn delete-btn" @click="removeSelected">删除选中</button>
    </div>
    
    <div 
      v-if="hoveredComponent" 
      class="component-info-card"
      :style="cardStyle"
      @mouseenter="isCardHovered = true"
      @mouseleave="isCardHovered = false"
    >
      <div class="card-header">
        <span class="card-name">{{ hoveredComponent.name }}</span>
        <span class="card-shape">{{ getShapeLabel(hoveredComponent.shape) }}</span>
      </div>
      <div class="card-content">
        <p><strong>功能:</strong> {{ hoveredComponent.function }}</p>
        <p><strong>分组:</strong> {{ hoveredComponent.group }}</p>
        <p><strong>尺寸:</strong> {{ hoveredComponent.size.x }}×{{ hoveredComponent.size.y }}×{{ hoveredComponent.size.z }} m</p>
        <p><strong>位置:</strong> ({{ hoveredComponent.position.x.toFixed(2) }}, {{ hoveredComponent.position.y.toFixed(2) }}, {{ hoveredComponent.position.z.toFixed(2) }})</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, inject, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { TransformControls } from 'three/examples/jsm/controls/TransformControls.js'
import { CSS2DRenderer, CSS2DObject } from 'three/examples/jsm/renderers/CSS2DRenderer.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

const props = defineProps({
  factorySize: {
    type: Object,
    required: true
  },
  placedComponents: {
    type: Array,
    required: true
  },
  draggingComponent: {
    type: Object,
    default: null
  },
  zones: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['place-component', 'update-component', 'remove-placed-component', 'request-delete'])

const container = ref(null)
const transformMode = inject('transformMode', ref('translate'))
const selectedId = inject('selectedId', ref(null))
const hoveredComponent = ref(null)
const cardStyle = ref({})
const isCardHovered = ref(false)

let scene, perspectiveCamera, orthographicCamera, renderer, controls, transformControls
let currentCamera = 'perspective'
let meshes = new Map()
let labelRenderer, labelScene
let labels = new Map()
let collisionMeshes = new Set()
let zoneMeshes = new Map()
let isAnimatingCamera = false
let cameraAnimProgress = 0
let cameraAnimStart = null
let cameraAnimDuration = 600 // ms
let cameraAnimFromPos = null
let cameraAnimToPos = null
let cameraAnimFromTgt = null
let cameraAnimToTgt = null
let gltfLoader = new GLTFLoader()
let glbCache = new Map() // modelPath -> loaded GLTF scene
let glbLoading = new Set() // comp.id -> true for GLBs currently being loaded
let axisHelper = null
let gridSnapSize = ref(1)
let mouseWorldPos = ref({ x: 0, z: 0 })

onMounted(() => {
  initScene()
  animate()
})

onUnmounted(() => {
  if (renderer) {
    renderer.dispose()
  }
  window.removeEventListener('resize', onWindowResize)
})

watch(() => props.placedComponents, (newComponents) => {
  // Clean up glbLoading for components that were removed
  const newIds = new Set(newComponents.map(c => c.id))
  glbLoading.forEach((_, id) => {
    if (!newIds.has(id)) {
      glbLoading.delete(id)
    }
  })

  updateScene(newComponents)
  // 碰撞检测
  clearAllCollisionStates()
  meshes.forEach((mesh, id) => {
    const colliding = checkCollision(id)
    if (colliding.length > 0) {
      updateMeshCollisionState(id, true)
      colliding.forEach(cid => updateMeshCollisionState(cid, true))
    }
  })
}, { deep: true })

watch(() => props.zones, (newZones) => {
  updateZones(newZones)
}, { deep: true })

watch(() => props.factorySize, () => {
  updateFactory()
}, { deep: true })

watch(transformMode, (newMode) => {
  if (transformControls) {
    transformControls.setMode(newMode)
  }
})


function initScene() {
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x1a1a2e)
  
  perspectiveCamera = new THREE.PerspectiveCamera(
    45,
    container.value.clientWidth / container.value.clientHeight,
    0.1,
    1000
  )
  perspectiveCamera.position.set(props.factorySize.width, props.factorySize.depth, props.factorySize.height)
  
  const aspect = container.value.clientWidth / container.value.clientHeight
  const size = Math.max(props.factorySize.width, props.factorySize.depth)
  orthographicCamera = new THREE.OrthographicCamera(
    -size * aspect, size * aspect, size, -size, 0.1, 1000
  )
  orthographicCamera.position.set(0, size * 2, 0)
  orthographicCamera.lookAt(0, 0, 0)
  
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(container.value.clientWidth, container.value.clientHeight)
  renderer.shadowMap.enabled = true
  container.value.appendChild(renderer.domElement)
  
  labelScene = new THREE.Scene()
  labelRenderer = new CSS2DRenderer()
  labelRenderer.setSize(container.value.clientWidth, container.value.clientHeight)
  labelRenderer.domElement.style.position = 'absolute'
  labelRenderer.domElement.style.top = '0'
  labelRenderer.domElement.style.left = '0'
  labelRenderer.domElement.style.pointerEvents = 'none'
  container.value.appendChild(labelRenderer.domElement)
  
  controls = new OrbitControls(perspectiveCamera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 5
  controls.maxDistance = 100
  
  transformControls = new TransformControls(perspectiveCamera, renderer.domElement)
  transformControls.setRotationSnap(Math.PI / 12) // 15度步进
  transformControls.setTranslationSnap(1)          // 1米位置吸附
  transformControls.addEventListener('dragging-changed', (event) => {
    controls.enabled = !event.value
  })
  transformControls.addEventListener('objectChange', handleTransformChange)
  scene.add(transformControls)
  
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
  scene.add(ambientLight)
  
  const directionalLight = new THREE.DirectionalLight(0xffffff, 1)
  directionalLight.position.set(10, 20, 10)
  directionalLight.castShadow = true
  scene.add(directionalLight)
  
  createFactory()
  
  window.addEventListener('resize', onWindowResize)
  
  renderer.domElement.addEventListener('click', handleCanvasClick)
  renderer.domElement.addEventListener('mousemove', handleCanvasHover)
  renderer.domElement.addEventListener('mouseleave', () => {
    hoveredComponent.value = null
  })
}

function createFactory() {
  const floorGeometry = new THREE.PlaneGeometry(props.factorySize.width, props.factorySize.depth)
  floorGeometry.rotateX(-Math.PI / 2)
  const floorMaterial = new THREE.MeshStandardMaterial({ color: 0x2a2a3a })
  const floor = new THREE.Mesh(floorGeometry, floorMaterial)
  floor.receiveShadow = true
  scene.add(floor)
  
  const gridHelper = new THREE.GridHelper(
    Math.max(props.factorySize.width, props.factorySize.depth),
    Math.max(props.factorySize.width, props.factorySize.depth) / 2,
    0x444444,
    0x333333
  )
  gridHelper.position.y = 0.01
  scene.add(gridHelper)

  // Axis helper at corner
  const axisSize = Math.max(props.factorySize.width, props.factorySize.depth) * 0.12
  axisHelper = new THREE.AxesHelper(axisSize)
  axisHelper.position.set(-props.factorySize.width / 2 + 1.5, 0.05, -props.factorySize.depth / 2 + 1.5)
  scene.add(axisHelper)

  addSizeMarkers()
  
  const wallMaterial = new THREE.MeshStandardMaterial({ 
    color: 0x1a1a2a, 
    transparent: true, 
    opacity: 0.5 
  })
  
  const backWallGeometry = new THREE.BoxGeometry(props.factorySize.width, props.factorySize.height, 0.1)
  const backWall = new THREE.Mesh(backWallGeometry, wallMaterial)
  backWall.position.set(0, props.factorySize.height / 2, -props.factorySize.depth / 2)
  scene.add(backWall)
  
  const leftWallGeometry = new THREE.BoxGeometry(0.1, props.factorySize.height, props.factorySize.depth)
  const leftWall = new THREE.Mesh(leftWallGeometry, wallMaterial)
  leftWall.position.set(-props.factorySize.width / 2, props.factorySize.height / 2, 0)
  scene.add(leftWall)
  
  const edgesGeometry = new THREE.EdgesGeometry(
    new THREE.BoxGeometry(props.factorySize.width, props.factorySize.height, props.factorySize.depth)
  )
  const edgesMaterial = new THREE.LineBasicMaterial({ color: 0x4a9eff })
  const edges = new THREE.LineSegments(edgesGeometry, edgesMaterial)
  edges.position.y = props.factorySize.height / 2
  scene.add(edges)
}

function addSizeMarkers() {
  const markerGroup = new THREE.Group()
  
  const lineMaterial = new THREE.LineBasicMaterial({ color: 0xffffff })
  
  for (let i = -Math.floor(props.factorySize.width / 2); i <= Math.floor(props.factorySize.width / 2); i++) {
    if (i % 2 === 0) {
      const geometry = new THREE.BufferGeometry().setFromPoints([
        new THREE.Vector3(i, 0.02, -props.factorySize.depth / 2),
        new THREE.Vector3(i, 0.02, props.factorySize.depth / 2)
      ])
      const line = new THREE.Line(geometry, lineMaterial)
      markerGroup.add(line)
    }
  }
  
  for (let i = -Math.floor(props.factorySize.depth / 2); i <= Math.floor(props.factorySize.depth / 2); i++) {
    if (i % 2 === 0) {
      const geometry = new THREE.BufferGeometry().setFromPoints([
        new THREE.Vector3(-props.factorySize.width / 2, 0.02, i),
        new THREE.Vector3(props.factorySize.width / 2, 0.02, i)
      ])
      const line = new THREE.Line(geometry, lineMaterial)
      markerGroup.add(line)
    }
  }
  
  scene.add(markerGroup)
}

function updateFactory() {
  scene.children = scene.children.filter(child =>
    child.type === 'AmbientLight' ||
    child.type === 'DirectionalLight' ||
    child.type === 'TransformControls' ||
    meshes.has(child.userData?.componentId)
  )
  createFactory()
}

function createZoneMesh(zone) {
  const geometry = new THREE.PlaneGeometry(zone.bounds.width, zone.bounds.depth)
  geometry.rotateX(-Math.PI / 2)
  const material = new THREE.MeshStandardMaterial({
    color: zone.color,
    transparent: true,
    opacity: 0.25,
    side: THREE.DoubleSide
  })
  const mesh = new THREE.Mesh(geometry, material)
  mesh.position.set(zone.bounds.x, 0.015, zone.bounds.z)
  mesh.userData.zoneId = zone.id

  const edgesGeometry = new THREE.EdgesGeometry(geometry)
  const edgesMaterial = new THREE.LineBasicMaterial({ color: zone.color, transparent: true, opacity: 0.8 })
  const edges = new THREE.LineSegments(edgesGeometry, edgesMaterial)
  mesh.add(edges)

  return mesh
}

function updateZones(zones) {
  const currentZoneIds = new Set(zones.map(z => z.id))

  zoneMeshes.forEach((mesh, id) => {
    if (!currentZoneIds.has(id)) {
      scene.remove(mesh)
      zoneMeshes.delete(id)
    }
  })

  zones.forEach(zone => {
    if (zoneMeshes.has(zone.id)) {
      const existingMesh = zoneMeshes.get(zone.id)
      existingMesh.position.set(zone.bounds.x, 0.015, zone.bounds.z)
      existingMesh.material.color.set(zone.color)
      const edges = existingMesh.children[0]
      if (edges) edges.material.color.set(zone.color)
    } else {
      const mesh = createZoneMesh(zone)
      scene.add(mesh)
      zoneMeshes.set(zone.id, mesh)
    }
  })
}

function getZoneBounds(zone) {
  return {
    minX: zone.bounds.x - zone.bounds.width / 2,
    maxX: zone.bounds.x + zone.bounds.width / 2,
    minZ: zone.bounds.z - zone.bounds.depth / 2,
    maxZ: zone.bounds.z + zone.bounds.depth / 2
  }
}

function isPositionInZone(x, z, zone) {
  const b = getZoneBounds(zone)
  return x >= b.minX && x <= b.maxX && z >= b.minZ && z <= b.maxZ
}

function isPositionInLockedZone(x, z) {
  return props.zones.some(zone => zone.locked && isPositionInZone(x, z, zone))
}

function updateScene(components) {
  const currentIds = new Set(components.map(c => c.id))
  
  meshes.forEach((mesh, id) => {
    if (!currentIds.has(id)) {
      scene.remove(mesh)
      meshes.delete(id)
      glbLoading.delete(id)

      const label = labels.get(id)
      if (label) {
        labelScene.remove(label)
        labels.delete(id)
      }
    }
  })
  
  components.forEach(comp => {
    // Skip GLB components that are being loaded async or already have a mesh
    if (comp.shape === 'glb' && comp.modelPath) {
      if (glbLoading.has(comp.id) || meshes.has(comp.id)) {
        return // GLB is loading or already registered, skip
      }
      // Not yet loading - start loading
      loadGlbModel(comp)
      glbLoading.add(comp.id)
      return
    }

    if (meshes.has(comp.id)) {
      const mesh = meshes.get(comp.id)
      const oldComp = mesh.userData.component
      
      // 更新位置、旋转、缩放
      mesh.position.set(comp.position.x, comp.position.y, comp.position.z)
      mesh.rotation.set(comp.rotation.x, comp.rotation.y, comp.rotation.z)
      mesh.scale.set(comp.scale.x, comp.scale.y, comp.scale.z)
      
      // 检查属性是否发生变化
      const hasChanged = 
        oldComp.color !== comp.color ||
        oldComp.size.x !== comp.size.x ||
        oldComp.size.y !== comp.size.y ||
        oldComp.size.z !== comp.size.z ||
        oldComp.shape !== comp.shape
      
      if (hasChanged) {
        // 如果属性发生变化，重新创建网格
        // 但如果已存在mesh且是GLB（异步加载），不能通过createMesh重建
        if (comp.shape === 'glb' && comp.modelPath) {
          // GLB属性变化 - 如果是已加载的GLB且只改变了scale，直接更新mesh即可
          if (meshes.has(comp.id)) {
            // GLB已加载，只更新mesh属性（位置/旋转/缩放已在上面更新）
            // 标签已在上面更新位置
            mesh.userData.component = comp
          } else {
            // GLB尚未加载完成，触发重新加载
            scene.remove(mesh)
            meshes.delete(comp.id)

            const label = labels.get(comp.id)
            if (label) {
              labelScene.remove(label)
              labels.delete(comp.id)
            }

            loadGlbModel(comp)
            glbLoading.add(comp.id)
          }
        } else {
          scene.remove(mesh)
          meshes.delete(comp.id)

          const label = labels.get(comp.id)
          if (label) {
            labelScene.remove(label)
            labels.delete(comp.id)
          }

          const newMesh = createMesh(comp)
          if (newMesh) {
            scene.add(newMesh)
            meshes.set(comp.id, newMesh)
          }
        }
      } else {
        // 更新标签
        updateLabel(comp)
        // 更新标签位置
        const label = labels.get(comp.id)
        if (label) {
          label.position.set(comp.position.x, comp.position.y + comp.size.y + 0.5, comp.position.z)
        }
        // 更新用户数据
        mesh.userData.component = comp
      }
    } else {
      const mesh = createMesh(comp)
      if (mesh) {
        scene.add(mesh)
        meshes.set(comp.id, mesh)
      }
    }
  })
}

function createMesh(comp) {
  // Handle GLB model loading asynchronously
  if (comp.shape === 'glb' && comp.modelPath) {
    loadGlbModel(comp)
    return null
  }

  let geometry

  switch (comp.shape) {
    case 'box':
      geometry = new THREE.BoxGeometry(comp.size.x, comp.size.y, comp.size.z)
      break
    case 'cube':
      const cubeSize = Math.max(comp.size.x, comp.size.y, comp.size.z)
      geometry = new THREE.BoxGeometry(cubeSize, cubeSize, cubeSize)
      break
    case 'cylinder':
      const radius = Math.max(comp.size.x, comp.size.z) / 2
      geometry = new THREE.CylinderGeometry(radius, radius, comp.size.y, 32)
      break
    case 'sphere':
      const sphereRadius = Math.max(comp.size.x, comp.size.y, comp.size.z) / 2
      geometry = new THREE.SphereGeometry(sphereRadius, 32, 32)
      break
    case 'cone':
      const coneRadius = Math.max(comp.size.x, comp.size.z) / 2
      geometry = new THREE.ConeGeometry(coneRadius, comp.size.y, 32)
      break
    case 'torus':
      const torusRadius = Math.max(comp.size.x, comp.size.z) / 3
      geometry = new THREE.TorusGeometry(torusRadius, torusRadius / 2, 16, 100)
      break
    default:
      geometry = new THREE.BoxGeometry(comp.size.x, comp.size.y, comp.size.z)
  }

  const material = new THREE.MeshStandardMaterial({ color: new THREE.Color(comp.color) })
  const mesh = new THREE.Mesh(geometry, material)
  mesh.position.set(comp.position.x, comp.position.y, comp.position.z)
  mesh.rotation.set(comp.rotation.x, comp.rotation.y, comp.rotation.z)
  mesh.scale.set(comp.scale.x, comp.scale.y, comp.scale.z)
  mesh.castShadow = true
  mesh.receiveShadow = true
  mesh.userData.componentId = comp.id
  mesh.userData.component = comp
  mesh.userData.originalColor = new THREE.Color(comp.color)

  addLabelToMesh(mesh, comp)

  return mesh
}

function loadGlbModel(comp) {
  // Check cache first
  if (glbCache.has(comp.modelPath)) {
    // Only register if component is still in placedComponents
    const currentIds = new Set(props.placedComponents.map(c => c.id))
    if (!currentIds.has(comp.id)) {
      glbLoading.delete(comp.id)
      return
    }
    const cachedScene = glbCache.get(comp.modelPath)
    registerGlbMesh(comp, cachedScene.clone())
    return
  }

  gltfLoader.load(comp.modelPath, (gltf) => {
    glbCache.set(comp.modelPath, gltf.scene)
    // Only register if component is still in placedComponents
    const currentIds = new Set(props.placedComponents.map(c => c.id))
    if (!currentIds.has(comp.id)) {
      glbLoading.delete(comp.id)
      return
    }
    registerGlbMesh(comp, gltf.scene.clone())
  }, undefined, (error) => {
    console.error('GLB load error:', error)
    glbLoading.delete(comp.id)
    // Fallback to box on error
    const fallbackComp = { ...comp, shape: 'box' }
    const mesh = createMesh(fallbackComp)
    if (mesh) {
      scene.add(mesh)
      meshes.set(comp.id, mesh)
    }
  })
}

function registerGlbMesh(comp, model) {
  model.traverse((child) => {
    if (child.isMesh) {
      child.castShadow = true
      child.receiveShadow = true
      // Propagate userData to all children for raycasting
      child.userData.componentId = comp.id
      child.userData.component = comp
      child.userData.originalColor = new THREE.Color(comp.color)
    }
  })

  // Compute bounding box and scale to match target size
  const box = new THREE.Box3().setFromObject(model)
  const size = box.getSize(new THREE.Vector3())
  const scaleX = size.x > 0 ? comp.size.x / size.x : 1
  const scaleY = size.y > 0 ? comp.size.y / size.y : 1
  const scaleZ = size.z > 0 ? comp.size.z / size.z : 1

  model.scale.set(scaleX, scaleY, scaleZ)
  model.position.set(comp.position.x, comp.position.y, comp.position.z)
  model.rotation.set(comp.rotation.x, comp.rotation.y, comp.rotation.z)
  model.userData = {
    componentId: comp.id,
    component: comp,
    originalColor: new THREE.Color(comp.color)
  }

  scene.add(model)
  meshes.set(comp.id, model)
  glbLoading.delete(comp.id)
  addLabelToMesh(model, comp)
}

function addLabelToMesh(mesh, comp) {
  const div = document.createElement('div')
  div.className = 'object-label'
  div.textContent = comp.name
  div.style.color = '#ffffff'
  div.style.backgroundColor = 'rgba(0, 0, 0, 0.7)'
  div.style.padding = '4px 8px'
  div.style.borderRadius = '4px'
  div.style.fontSize = '12px'
  div.style.fontWeight = '600'
  div.style.textAlign = 'center'
  div.style.whiteSpace = 'nowrap'
  
  const label = new CSS2DObject(div)
  // 标签位置应该相对于物体位置
  label.position.set(comp.position.x, comp.position.y + comp.size.y + 0.5, comp.position.z)
  // 只添加到labelScene中，不添加到mesh上
  labelScene.add(label)
  
  labels.set(comp.id, label)
}

function updateLabel(comp) {
  const label = labels.get(comp.id)
  if (label) {
    label.element.textContent = comp.name
  }
}

function handleCanvasClick(event) {
  const rect = renderer.domElement.getBoundingClientRect()
  const mouse = new THREE.Vector2(
    ((event.clientX - rect.left) / rect.width) * 2 - 1,
    -((event.clientY - rect.top) / rect.height) * 2 + 1
  )

  const raycaster = new THREE.Raycaster()
  const camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
  raycaster.setFromCamera(mouse, camera)

  const meshArray = Array.from(meshes.values())
  const intersects = raycaster.intersectObjects(meshArray, true) // recursive = true for Groups

  if (intersects.length > 0) {
    let clickedMesh = intersects[0].object
    // For GLB groups, userData is on the parent Group, not child meshes
    let componentId = clickedMesh.userData.componentId
    if (!componentId && clickedMesh.parent) {
      componentId = clickedMesh.parent.userData.componentId
    }
    if (!componentId && clickedMesh.parent && clickedMesh.parent.parent) {
      componentId = clickedMesh.parent.parent.userData.componentId
    }
    selectComponent(componentId)
  } else {
    selectComponent(null)
  }
}

function handleCanvasHover(event) {
  // 如果卡片被悬停，则保持卡片显示
  if (isCardHovered.value) {
    return
  }

  const rect = renderer.domElement.getBoundingClientRect()
  const mouse = new THREE.Vector2(
    ((event.clientX - rect.left) / rect.width) * 2 - 1,
    -((event.clientY - rect.top) / rect.height) * 2 + 1
  )

  const raycaster = new THREE.Raycaster()
  const camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
  raycaster.setFromCamera(mouse, camera)

  // 计算鼠标在地面上的世界坐标
  const groundPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0)
  const worldPos = new THREE.Vector3()
  raycaster.ray.intersectPlane(groundPlane, worldPos)
  if (worldPos) {
    mouseWorldPos.value = {
      x: parseFloat(worldPos.x.toFixed(2)),
      z: parseFloat(worldPos.z.toFixed(2))
    }
  }

  const meshArray = Array.from(meshes.values())
  const intersects = raycaster.intersectObjects(meshArray, true) // recursive = true for Groups

  if (intersects.length > 0) {
    let hoveredMesh = intersects[0].object
    // For GLB groups, userData is on the parent Group, not child meshes
    let component = hoveredMesh.userData.component
    if (!component && hoveredMesh.parent) {
      component = hoveredMesh.parent.userData.component
    }
    if (!component && hoveredMesh.parent && hoveredMesh.parent.parent) {
      component = hoveredMesh.parent.parent.userData.component
    }
    hoveredComponent.value = component
    cardStyle.value = {
      left: `${event.clientX + 10}px`,
      top: `${event.clientY + 10}px`
    }
  } else {
    hoveredComponent.value = null
  }
}

function selectComponent(id) {
  selectedId.value = id

  if (id && meshes.has(id)) {
    const object = meshes.get(id)
    // For THREE.Group, compute bounding sphere for TransformControls
    if (object.isGroup) {
      const box = new THREE.Box3().setFromObject(object)
      const sphere = new THREE.Sphere()
      box.getBoundingSphere(sphere)
      object.boundingSphere = sphere
    }
    transformControls.attach(object)
  } else {
    transformControls.detach()
  }
}

function handleTransformChange() {
  if (selectedId.value && meshes.has(selectedId.value)) {
    const mesh = meshes.get(selectedId.value)
    const snappedPosition = snapToGrid(mesh.position)
    mesh.position.set(snappedPosition.x, snappedPosition.y, snappedPosition.z)
    clampPositionToFactory(mesh.position)

    // 区域锁定检测
    if (isPositionInLockedZone(mesh.position.x, mesh.position.z)) {
      transformControls.detach()
      return
    }

    // GLB强制等比缩放 - 取平均scale
    const comp = mesh.userData.component
    if (comp && comp.shape === 'glb') {
      const avgScale = (mesh.scale.x + mesh.scale.y + mesh.scale.z) / 3
      mesh.scale.set(avgScale, avgScale, avgScale)
    }

    // 实时更新标签位置
    const label = labels.get(selectedId.value)
    if (label) {
      label.position.set(mesh.position.x, mesh.position.y + comp.size.y + 0.5, mesh.position.z)
    }

    // 碰撞检测
    clearAllCollisionStates()
    const colliding = checkCollision(selectedId.value)
    colliding.forEach(id => {
      updateMeshCollisionState(id, true)
    })
    if (colliding.length > 0) {
      updateMeshCollisionState(selectedId.value, true)
    }

    emit('update-component', selectedId.value, {
      position: {
        x: mesh.position.x,
        y: mesh.position.y,
        z: mesh.position.z
      },
      rotation: {
        x: mesh.rotation.x,
        y: mesh.rotation.y,
        z: mesh.rotation.z
      },
      scale: {
        x: mesh.scale.x,
        y: mesh.scale.y,
        z: mesh.scale.z
      }
    })
  }
}

function clampPositionToFactory(position) {
  const halfWidth = props.factorySize.width / 2 - 1
  const halfDepth = props.factorySize.depth / 2 - 1
  position.x = Math.max(-halfWidth, Math.min(halfWidth, position.x))
  position.z = Math.max(-halfDepth, Math.min(halfDepth, position.z))
  if (position.y < 0) position.y = 0
}

function checkCollision(meshId) {
  const mesh = meshes.get(meshId)
  if (!mesh) return []
  const box = new THREE.Box3().setFromObject(mesh)
  const colliding = []
  meshes.forEach((m, id) => {
    if (id === meshId) return
    if (box.intersectsBox(new THREE.Box3().setFromObject(m))) {
      colliding.push(id)
    }
  })
  return colliding
}

function updateMeshCollisionState(meshId, isColliding) {
  const mesh = meshes.get(meshId)
  if (!mesh) return
  if (isColliding) {
    collisionMeshes.add(meshId)
  } else {
    collisionMeshes.delete(meshId)
  }

  const applyColor = (m) => {
    if (m.isMesh && m.material) {
      if (isColliding) {
        m.material.color.set(0xff0000)
        m.material.emissive.set(0xff0000)
        m.material.emissiveIntensity = 0.3
      } else {
        m.material.color.copy(m.userData.originalColor || new THREE.Color(0xffffff))
        m.material.emissive.set(0x000000)
        m.material.emissiveIntensity = 0
      }
    }
  }

  if (mesh.isGroup) {
    mesh.traverse(applyColor)
  } else if (mesh.material) {
    applyColor(mesh)
  }
}

function clearAllCollisionStates() {
  collisionMeshes.forEach(id => updateMeshCollisionState(id, false))
  collisionMeshes.clear()
}

function snapToGrid(position, gridSize = 1) {
  return {
    x: Math.round(position.x / gridSize) * gridSize,
    y: position.y,
    z: Math.round(position.z / gridSize) * gridSize
  }
}

const selectedComponent = computed(() => 
  props.placedComponents.find(c => c.id === selectedId.value)
)

function handleDrop(event) {
  event.preventDefault()
  if (props.draggingComponent) {
    const rect = renderer.domElement.getBoundingClientRect()
    const mouse = new THREE.Vector2(
      ((event.clientX - rect.left) / rect.width) * 2 - 1,
      -((event.clientY - rect.top) / rect.height) * 2 + 1
    )
    
    const raycaster = new THREE.Raycaster()
    const camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
    raycaster.setFromCamera(mouse, camera)
    
    const plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0)
    const intersectionPoint = new THREE.Vector3()
    raycaster.ray.intersectPlane(plane, intersectionPoint)
    
    let position = {
      x: intersectionPoint.x || (Math.random() - 0.5) * (props.factorySize.width - 4),
      y: props.draggingComponent.size.y / 2,
      z: intersectionPoint.z || (Math.random() - 0.5) * (props.factorySize.depth - 4)
    }
    
    position = snapToGrid(position)
    clampPositionToFactory(position)
    emit('place-component', props.draggingComponent, position)
  }
}

function removeSelected() {
  if (selectedId.value) {
    emit('request-delete', selectedId.value)
  }
}

function onWindowResize() {
  const camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
  camera.aspect = container.value.clientWidth / container.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(container.value.clientWidth, container.value.clientHeight)
  labelRenderer.setSize(container.value.clientWidth, container.value.clientHeight)
}

function animate() {
  requestAnimationFrame(animate)

  if (isAnimatingCamera) {
    const elapsed = Date.now() - cameraAnimStart
    cameraAnimProgress = Math.min(elapsed / cameraAnimDuration, 1)
    const t = 1 - Math.pow(1 - cameraAnimProgress, 3) // ease-out cubic

    const activeCamera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
    activeCamera.position.lerpVectors(cameraAnimFromPos, cameraAnimToPos, t)
    controls.target.lerpVectors(cameraAnimFromTgt, cameraAnimToTgt, t)
    activeCamera.lookAt(controls.target)

    if (cameraAnimProgress >= 1) {
      isAnimatingCamera = false
      controls.object = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
      transformControls.camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
    }
  }

  controls.update()
  const camera = currentCamera === 'perspective' ? perspectiveCamera : orthographicCamera
  renderer.render(scene, camera)
  labelRenderer.render(labelScene, camera)
}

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



function toggleCamera() {
  if (isAnimatingCamera) return
  isAnimatingCamera = true
  cameraAnimProgress = 0
  cameraAnimStart = Date.now()

  const fromPerspective = currentCamera === 'perspective'
  const size = Math.max(props.factorySize.width, props.factorySize.depth)

  if (fromPerspective) {
    cameraAnimFromPos = perspectiveCamera.position.clone()
    cameraAnimFromTgt = controls.target.clone()
    cameraAnimToPos = new THREE.Vector3(0, size * 2, 0)
    cameraAnimToTgt = new THREE.Vector3(0, 0, 0)
    currentCamera = 'orthographic'
  } else {
    cameraAnimFromPos = orthographicCamera.position.clone()
    cameraAnimFromTgt = controls.target.clone()
    cameraAnimToPos = new THREE.Vector3(props.factorySize.width, props.factorySize.depth, props.factorySize.height)
    cameraAnimToTgt = new THREE.Vector3(0, 0, 0)
    currentCamera = 'perspective'
  }
}

function updateGridSnap(size) {
  gridSnapSize.value = size
  if (transformControls) {
    transformControls.setTranslationSnap(size)
  }
}

defineExpose({
  toggleCamera,
  mouseWorldPos,
  gridSnapSize,
  updateGridSnap
})
</script>

<style scoped>
.selected-info {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(30, 30, 30, 0.9);
  padding: 12px 16px;
  border-radius: 8px;
  color: #fff;
  font-size: 13px;
}

.selected-info p {
  margin-bottom: 8px;
}

.selected-info .btn {
  padding: 8px 16px;
  font-size: 12px;
}

.component-info-card {
  position: fixed;
  background: rgba(30, 30, 30, 0.95);
  padding: 16px;
  border-radius: 8px;
  color: #fff;
  font-size: 13px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  z-index: 1000;
  min-width: 200px;
  border: 1px solid #444;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid #444;
}

.card-name {
  font-weight: 600;
  font-size: 14px;
}

.card-shape {
  font-size: 11px;
  color: #888;
  background: #3d3d3d;
  padding: 2px 8px;
  border-radius: 4px;
}

.card-content p {
  margin: 6px 0;
  color: #aaa;
}

.card-content strong {
  color: #fff;
  font-weight: 500;
}

.card-actions {
  display: flex;
  gap: 8px;
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid #444;
}

.card-actions .btn {
  padding: 6px 12px;
  font-size: 11px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.edit-btn {
  background-color: #4a9eff;
  color: white;
}

.save-btn {
  background-color: #4caf50;
  color: white;
}

.cancel-btn {
  background-color: #666;
  color: white;
}

.form-row {
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.form-row label {
  font-size: 11px;
  color: #aaa;
  min-width: 40px;
}

.form-row input,
.form-row select {
  flex: 1;
  padding: 4px 8px;
  border: 1px solid #444;
  border-radius: 4px;
  background-color: #333;
  color: #fff;
  font-size: 11px;
}

.card-name-input {
  flex: 1;
  padding: 4px 8px;
  border: 1px solid #444;
  border-radius: 4px;
  background-color: #333;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
}
</style>
