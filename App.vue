<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { GLTFExporter } from 'three/examples/jsm/exporters/GLTFExporter.js'

const canvasHost = ref(null)
const fileInput = ref(null)
const busy = ref(false)
const status = ref('选择模型文件以开始')
const sourceFile = ref(null)
const gltf = ref(null)
const jsonText = ref('')
const showJson = ref(true)
const sceneStats = ref([])
const isFullscreen = ref(false)
let renderer, scene, camera, controls, animationFrame, loadedRoot, previewRoot, mixer, clock

const fileType = computed(() => sourceFile.value?.name.toLowerCase().endsWith('.glb') ? 'GLB（二进制）' : 'GLTF（JSON）')
const canConvert = computed(() => !!gltf.value && !busy.value)

function initThree() {
  scene = new THREE.Scene()
  scene.background = new THREE.Color('#0a1020')
  camera = new THREE.PerspectiveCamera(45, 1, 0.01, 5000)
  camera.position.set(2.8, 2, 3.8)
  renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })
  renderer.setPixelRatio(Math.min(devicePixelRatio, 2))
  renderer.outputColorSpace = THREE.SRGBColorSpace
  canvasHost.value.appendChild(renderer.domElement)
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.target.set(0, 0.6, 0)
  scene.add(new THREE.HemisphereLight(0xdbeafe, 0x172554, 2.4))
  const keyLight = new THREE.DirectionalLight(0xffffff, 3)
  keyLight.position.set(4, 6, 3)
  scene.add(keyLight)
  const grid = new THREE.GridHelper(12, 24, 0x344264, 0x1b2744)
  scene.add(grid)
  clock = new THREE.Clock()
  const resize = () => {
    const { clientWidth: width, clientHeight: height } = canvasHost.value
    if (!width || !height) return
    camera.aspect = width / height
    camera.updateProjectionMatrix()
    renderer.setSize(width, height, false)
  }
  new ResizeObserver(resize).observe(canvasHost.value)
  resize()
  const animate = () => {
    animationFrame = requestAnimationFrame(animate)
    const delta = clock.getDelta()
    mixer?.update(delta)
    controls.update()
    renderer.render(scene, camera)
  }
  animate()
}

function objectUrlMap(files) {
  const urls = new Map()
  for (const file of files) urls.set(file.name, URL.createObjectURL(file))
  return urls
}

async function handleFiles(event) {
  const files = [...event.target.files]
  const model = files.find(file => /\.(glb|gltf)$/i.test(file.name))
  if (!model) { status.value = '请至少选择一个 .glb 或 .gltf 文件'; return }
  busy.value = true
  status.value = `正在加载 ${model.name}…`
  try {
    const urls = objectUrlMap(files)
    const manager = new THREE.LoadingManager()
    manager.setURLModifier(url => {
      const name = decodeURIComponent(url.split('/').pop().split('?')[0])
      return urls.get(name) || url
    })
    const loader = new GLTFLoader(manager)
    const data = await model.arrayBuffer()
    const result = await new Promise((resolve, reject) => loader.parse(data, '', resolve, reject))
    for (const url of urls.values()) URL.revokeObjectURL(url)
    setModel(result, model)
    status.value = `已加载：${model.name}`
  } catch (error) {
    console.error(error)
    status.value = `加载失败：${error.message || '请确认 glTF 及其外部资源均已选择'}`
  } finally { busy.value = false }
}

function setModel(result, file) {
  if (previewRoot) scene.remove(previewRoot)
  mixer?.stopAllAction()
  gltf.value = result
  sourceFile.value = file
  loadedRoot = result.scene
  // Keep the imported scene untouched: preview-only placement belongs to its parent.
  previewRoot = new THREE.Group()
  previewRoot.name = '__previewPlacement__'
  previewRoot.add(loadedRoot)
  placePreviewOnGrid(previewRoot)
  scene.add(previewRoot)
  if (result.animations.length) {
    mixer = new THREE.AnimationMixer(loadedRoot)
    result.animations.forEach(clip => mixer.clipAction(clip).play())
  }
  frameModel(previewRoot)
  const metadata = result.parser.json
  jsonText.value = JSON.stringify(metadata, null, 2)
  sceneStats.value = getStats(loadedRoot, result, metadata)
}

function placePreviewOnGrid(root) {
  root.updateWorldMatrix(true, true)
  const box = new THREE.Box3().setFromObject(root)
  if (box.isEmpty()) return
  const center = box.getCenter(new THREE.Vector3())
  // GridHelper is on XZ (Y = 0): center horizontally and put the lowest point on it.
  root.position.set(-center.x, -box.min.y, -center.z)
  root.updateWorldMatrix(true, true)
}

function frameModel(root) {
  const box = new THREE.Box3().setFromObject(root)
  if (box.isEmpty()) return
  const center = box.getCenter(new THREE.Vector3())
  const size = box.getSize(new THREE.Vector3())
  const distance = Math.max(size.length() * 1.35, 1)
  camera.position.copy(center).add(new THREE.Vector3(distance * 0.75, distance * 0.5, distance * 0.75))
  controls.target.copy(center)
  camera.near = Math.max(distance / 1000, 0.001)
  camera.far = distance * 100
  camera.updateProjectionMatrix()
  controls.update()
}

function getStats(root, result, metadata) {
  let meshes = 0, vertices = 0, triangles = 0, materials = new Set(), textures = new Set()
  root.traverse(object => {
    if (!object.isMesh) return
    meshes++
    const geometry = object.geometry
    vertices += geometry.attributes.position?.count || 0
    triangles += geometry.index ? geometry.index.count / 3 : (geometry.attributes.position?.count || 0) / 3
    const list = Array.isArray(object.material) ? object.material : [object.material]
    list.filter(Boolean).forEach(material => {
      materials.add(material.uuid)
      Object.values(material).forEach(v => { if (v?.isTexture) textures.add(v.uuid) })
    })
  })
  return [
    ['格式', sourceFile.value.name.split('.').pop().toUpperCase()], ['节点', root.children.length], ['网格', meshes],
    ['顶点', vertices.toLocaleString()], ['三角面', Math.round(triangles).toLocaleString()], ['材质', materials.size],
    ['纹理', textures.size], ['动画', result.animations.length], ['JSON meshes', metadata.meshes?.length || 0]
  ]
}

async function exportModel(binary) {
  if (!gltf.value) return
  busy.value = true
  const extension = binary ? 'glb' : 'gltf'
  status.value = `正在导出 ${extension.toUpperCase()}…`
  try {
    const exporter = new GLTFExporter()
    const result = await exporter.parseAsync(gltf.value.scene, { binary, trs: false, onlyVisible: false, includeCustomExtensions: true, animations: gltf.value.animations })
    const baseName = sourceFile.value.name.replace(/\.(glb|gltf)$/i, '')
    download(result, `${baseName}-converted.${extension}`, binary ? 'model/gltf-binary' : 'model/gltf+json')
    status.value = `导出完成：${baseName}-converted.${extension}`
  } catch (error) { console.error(error); status.value = `导出失败：${error.message}` }
  finally { busy.value = false }
}

function download(data, filename, type) {
  const blob = data instanceof ArrayBuffer ? new Blob([data], { type }) : new Blob([JSON.stringify(data, null, 2)], { type })
  const link = document.createElement('a')
  link.href = URL.createObjectURL(blob); link.download = filename; link.click()
  setTimeout(() => URL.revokeObjectURL(link.href), 1000)
}
function downloadJson() { if (jsonText.value) download(JSON.parse(jsonText.value), `${sourceFile.value.name}-structure.gltf.json`, 'application/json') }
function resetView() { if (previewRoot) frameModel(previewRoot) }
function toggleFullscreen() { isFullscreen.value = !isFullscreen.value; nextTick(() => window.dispatchEvent(new Event('resize'))) }

onMounted(initThree)
onBeforeUnmount(() => { cancelAnimationFrame(animationFrame); controls?.dispose(); renderer?.dispose() })
</script>

<template>
  <main class="app-shell" :class="{ fullscreen: isFullscreen }">
    <header>
      <div><p class="eyebrow">THREE.JS · GLTF WORKBENCH</p><h1>GLTF Studio</h1></div>
      <label class="upload-button"><input ref="fileInput" type="file" accept=".glb,.gltf,.bin,image/*" multiple @change="handleFiles" />导入模型 <span>＋</span></label>
    </header>
    <section class="workspace">
      <section class="viewer-card">
        <div class="viewer-toolbar"><span class="dot"></span><span>{{ status }}</span><div class="toolbar-actions"><button @click="resetView" :disabled="!gltf">重置视角</button><button @click="toggleFullscreen">{{ isFullscreen ? '退出全屏' : '沉浸预览' }}</button></div></div>
        <div ref="canvasHost" class="canvas-host"><div v-if="!gltf" class="empty-state"><div class="cube">◇</div><strong>拖入或选择 3D 模型</strong><small>支持 GLB、GLTF，以及关联的 BIN / 纹理文件</small><button @click="fileInput.click()">选择文件</button></div></div>
      </section>
      <aside class="sidebar">
        <section class="panel"><h2>模型信息</h2><template v-if="gltf"><div class="file-name">{{ sourceFile.name }}<span>{{ fileType }}</span></div><dl><template v-for="([key, value]) in sceneStats" :key="key"><dt>{{ key }}</dt><dd>{{ value }}</dd></template></dl></template><p v-else class="muted">导入后将在此显示场景统计。</p></section>
        <section class="panel convert"><h2>格式转换</h2><p>基于当前场景重新编码模型及其资源。</p><div><button class="primary" :disabled="!canConvert" @click="exportModel(false)">导出 GLTF</button><button :disabled="!canConvert" @click="exportModel(true)">导出 GLB</button></div></section>
      </aside>
    </section>
    <section class="json-panel panel"><div class="json-head"><div><h2>glTF JSON 结构</h2><p v-if="gltf">读取自源模型的 JSON 描述</p></div><div><button @click="showJson = !showJson" :disabled="!gltf">{{ showJson ? '收起' : '展开' }}</button><button class="primary" @click="downloadJson" :disabled="!gltf">下载 JSON</button></div></div><pre v-if="showJson && jsonText">{{ jsonText }}</pre><p v-else-if="showJson" class="muted">暂无 JSON 数据</p></section>
  </main>
</template>
