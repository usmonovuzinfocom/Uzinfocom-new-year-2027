<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'
import * as BufferGeometryUtils from 'three/addons/utils/BufferGeometryUtils.js'
import { MeshSurfaceSampler } from 'three/addons/math/MeshSurfaceSampler.js'
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js'
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js'
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js'
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js'
import { Flow } from 'three/addons/modifiers/CurveModifier.js'

const snowflakes = ref([])
const wrap = ref(null)

const ENV_URL = ''
const BLOOM_LAYER = 1

let disposeAll = null
let destroyed = false

onMounted(async () => {
  snowflakes.value = Array.from({ length: 65 }, (_, i) => ({
    id: i,
    left: Math.random() * 100,
    delay: Math.random() * 10,
    duration: 5 + Math.random() * 8,
    size: 2 + Math.random() * 4
  }))

  disposeAll = await createTree(wrap.value)
  if (destroyed && disposeAll) disposeAll()
})

onBeforeUnmount(() => {
  destroyed = true
  if (disposeAll) disposeAll()
})

const VERTEX = `
varying vec2 vUv;
void main() {
  vUv = uv;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}`

const FRAGMENT = `
uniform sampler2D baseTexture;
uniform sampler2D bloomTexture;
varying vec2 vUv;
void main() {
  vec4 base = texture2D(baseTexture, vUv);
  vec4 bloom = texture2D(bloomTexture, vUv);
  vec3 c = base.rgb + bloom.rgb;
  float a = clamp(max(base.a, max(c.r, max(c.g, c.b))), 0.0, 1.0);
  gl_FragColor = vec4(c, a);
}`

function makeEnvTexture() {
  const canvas = document.createElement('canvas')
  canvas.width = 512
  canvas.height = 256
  const ctx = canvas.getContext('2d')

  const sky = ctx.createLinearGradient(0, 0, 0, 256)
  sky.addColorStop(0, '#f4f6ff')
  sky.addColorStop(0.45, '#8c95a6')
  sky.addColorStop(1, '#0f1216')
  ctx.fillStyle = sky
  ctx.fillRect(0, 0, 512, 256)

  const blob = (x, y, r, rgb, alpha) => {
    const g = ctx.createRadialGradient(x, y, 0, x, y, r)
    g.addColorStop(0, `rgba(${rgb},${alpha})`)
    g.addColorStop(1, `rgba(${rgb},0)`)
    ctx.fillStyle = g
    ctx.fillRect(x - r, y - r, r * 2, r * 2)
  }
  blob(110, 60, 70, '255,255,255', 1)
  blob(300, 40, 60, '255,214,160', 1)
  blob(430, 90, 80, '255,255,255', 0.9)
  blob(40, 130, 50, '255,230,200', 0.8)
  blob(210, 150, 60, '0,0,0', 0.7)
  blob(380, 170, 70, '0,0,0', 0.7)

  return new THREE.CanvasTexture(canvas)
}

function tripleFace(geometry, factor) {
  const pos = geometry.attributes.position
  const tri = new THREE.Triangle()
  const a = new THREE.Vector3()
  const b = new THREE.Vector3()
  const c = new THREE.Vector3()
  const mid = new THREE.Vector3()
  const pts = []
  for (let i = 0; i < pos.count / 3; i++) {
    a.fromBufferAttribute(pos, i * 3)
    b.fromBufferAttribute(pos, i * 3 + 1)
    c.fromBufferAttribute(pos, i * 3 + 2)
    tri.set(a, b, c)
    tri.getMidpoint(mid)
    const h = (Math.sqrt(3) / 2) * a.distanceTo(b) * factor
    const apex = mid.clone().add(mid.clone().normalize().setLength(h))
    pts.push(
      apex.clone(), a.clone(), b.clone(),
      apex.clone(), b.clone(), c.clone(),
      apex.clone(), c.clone(), a.clone()
    )
  }
  const g = new THREE.BufferGeometry().setFromPoints(pts)
  g.computeVertexNormals()
  return g
}

function makeBowGeometry(r) {
  const h = r * 1.5
  const drop = new THREE.SphereGeometry(r, 10, 10)
  const p = drop.attributes.position
  for (let i = 0; i < p.count; i++) {
    if (p.getY(i) > r / 3) {
      p.setX(i, 0)
      p.setY(i, h)
      p.setZ(i, 0)
    }
  }
  drop.translate(0, -h, 0)

  const parts = []
  let g = drop.clone()
  g.rotateZ(Math.PI / 2)
  parts.push(g)
  g = drop.clone()
  g.rotateZ(-Math.PI / 2)
  parts.push(g)
  g = drop.clone()
  g.scale(0.7, 1.5, 0.7)
  g.rotateZ(Math.PI / 8)
  parts.push(g)
  g = drop.clone()
  g.scale(0.7, 1.5, 0.7)
  g.rotateZ(-Math.PI / 8)
  parts.push(g)
  parts.push(new THREE.SphereGeometry(h / 2.3, 5, 5))

  let bow = BufferGeometryUtils.mergeGeometries(parts)
  bow = BufferGeometryUtils.mergeVertices(bow, r / 10)
  bow.scale(1, 1, 0.7)
  bow.rotateX(-Math.PI / 7)
  bow.computeBoundingBox()
  bow.computeVertexNormals()
  return bow
}

function makeStarGeometry(spikes, outer, depth) {
  const v = []
  for (let i = 0; i < spikes * 2; i++) {
    const a = i % 2 === 0 ? outer : 1
    const s = i % 2 === 0 ? 1 : outer
    let ang = ((i + 1) / spikes) * Math.PI
    const x1 = Math.cos(ang) * a
    const y1 = Math.sin(ang) * a
    ang = (i / spikes) * Math.PI
    const x2 = Math.cos(ang) * s
    const y2 = Math.sin(ang) * s
    v.push(0, 0, -depth / 2, x1, y1, 0, x2, y2, 0)
    v.push(0, 0, depth / 2, x2, y2, 0, x1, y1, 0)
  }
  const g = new THREE.BufferGeometry()
  g.setAttribute('position', new THREE.BufferAttribute(new Float32Array(v), 3))
  g.rotateZ(-Math.PI / spikes / 2)
  g.computeVertexNormals()
  g.center()
  return g
}

function makeParticleCloud(baseMat) {
  const quad = new THREE.PlaneGeometry(0.05, 0.05)
  const parts = []
  const p = new THREE.Vector3()
  for (let i = 0; i < 700; i++) {
    const t = Math.acos(THREE.MathUtils.randFloatSpread(2))
    const o = THREE.MathUtils.randFloatSpread(360)
    p.set(
      2 * Math.sin(t) * Math.cos(o),
      Math.abs(2 * Math.sin(t) * Math.sin(o)) * 15 - 30,
      2 * Math.cos(t)
    )
    p.multiplyScalar(Math.random())
    const g = quad.clone()
    g.rotateX(Math.random() * Math.PI)
    g.rotateY(Math.random() * Math.PI)
    g.rotateZ(Math.random() * Math.PI)
    g.translate(p.x, p.y, p.z)
    parts.push(g)
  }
  const geo = BufferGeometryUtils.mergeGeometries(parts)
  geo.rotateZ(-Math.PI / 2)
  geo.center()
  geo.computeBoundingBox()
  geo.computeVertexNormals()

  const mat = baseMat.clone()
  mat.color.set('khaki')
  mat.reflectivity = 1
  mat.side = THREE.DoubleSide
  return new THREE.Mesh(geo, mat)
}

function makeSpiralCurve(step, drop, turns, top) {
  const pts = []
  for (let a = 0; a <= turns; a++) {
    pts.push(new THREE.Vector3(step * a * Math.cos(a), -drop * a + top, step * a * Math.sin(a)))
  }
  for (let a = turns; a >= 0; a--) {
    pts.push(new THREE.Vector3(step * a * Math.cos(-a), -drop * a + top, step * a * Math.sin(-a)))
  }
  return new THREE.CatmullRomCurve3(pts, true, 'centripetal', 0)
}

async function createTree(el) {
  const envTex = ENV_URL
    ? await new THREE.TextureLoader().loadAsync(ENV_URL)
    : makeEnvTexture()
  envTex.mapping = THREE.EquirectangularReflectionMapping
  if (destroyed) return () => {}

  const W = el.clientWidth || 480
  const H = el.clientHeight || 580

  const renderer = new THREE.WebGLRenderer({ antialias: false, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(W, H, false)
  renderer.setClearColor(0x000000, 0)
  renderer.toneMapping = THREE.LinearToneMapping
  el.appendChild(renderer.domElement)

  const scene = new THREE.Scene()
  scene.environment = envTex

  const camera = new THREE.PerspectiveCamera(35, W / H, 0.1, 70)
  camera.position.set(0, 0.8, 25)
  camera.lookAt(0, 0, 0)

  const renderPass = new RenderPass(scene, camera)
  const bloomPass = new UnrealBloomPass(new THREE.Vector2(W, H), 1, 0.1, 0)
  const bloomComposer = new EffectComposer(renderer)
  bloomComposer.renderToScreen = false
  bloomComposer.addPass(renderPass)
  bloomComposer.addPass(bloomPass)

  const mixPass = new ShaderPass(
    new THREE.ShaderMaterial({
      uniforms: {
        baseTexture: { value: null },
        bloomTexture: { value: bloomComposer.renderTarget2.texture }
      },
      vertexShader: VERTEX,
      fragmentShader: FRAGMENT
    }),
    'baseTexture'
  )
  mixPass.needsSwap = true
  const finalComposer = new EffectComposer(renderer)
  finalComposer.addPass(renderPass)
  finalComposer.addPass(mixPass)

  const bloomLayer = new THREE.Layers()
  bloomLayer.set(BLOOM_LAYER)
  const darkMat = new THREE.MeshBasicMaterial({ color: 'black' })
  const stash = new Map()
  const darken = o => {
    if ((o.isMesh || o.isInstancedMesh) && !bloomLayer.test(o.layers)) {
      stash.set(o.uuid, o.material)
      o.material = darkMat
    }
  }
  const restore = o => {
    const m = stash.get(o.uuid)
    if (m) {
      o.material = m
      stash.delete(o.uuid)
    }
  }

  const baseMat = new THREE.MeshBasicMaterial({
    color: 'white',
    reflectivity: 1,
    envMap: envTex
  })

  const tmpObj = new THREE.Object3D()
  const matrix = new THREE.Matrix4()
  const makeInstanced = (geometry, material, points, kind) => {
    const mesh = new THREE.InstancedMesh(geometry, material, points.length)
    const pos = new THREE.Vector3()
    const quat = new THREE.Quaternion()
    const scale = new THREE.Vector3(1, 1, 1)
    points.forEach((pt, i) => {
      pos.set(pt[0], pt[1], pt[2])
      if (kind === 'bow') {
        tmpObj.position.set(0, 0, 0)
        tmpObj.lookAt(pos.x, 0, pos.z)
        quat.copy(tmpObj.quaternion)
      } else {
        quat.identity()
      }
      matrix.compose(pos, quat, scale)
      let color
      if (kind === 'bow') color = new THREE.Color('red')
      else if (kind === 'bulb') color = new THREE.Color('burlywood')
      else color = new THREE.Color(Math.random() < 0.5 ? 'white' : 'red')
      mesh.setMatrixAt(i, matrix)
      mesh.setColorAt(i, color)
    })
    mesh.instanceMatrix.needsUpdate = true
    mesh.instanceColor.needsUpdate = true
    return mesh
  }

  const cloud = makeParticleCloud(baseMat)
  const flow = new Flow(cloud)
  flow.updateCurve(0, makeSpiralCurve(0.24, 0.6, 25, 10))
  scene.add(flow.object3D)

  const starMat = baseMat.clone()
  starMat.color.set('yellow')
  starMat.reflectivity = 0.8
  const star = new THREE.Mesh(makeStarGeometry(5, 2, 1.78), starMat)
  star.position.y = 5.7
  star.scale.setScalar(0.35)
  scene.add(star)

  const q = new THREE.Vector3()
  const leafCone = new THREE.Mesh(
    new THREE.CylinderGeometry(0.1, 4.5, 10, 8, 1, true),
    new THREE.MeshBasicMaterial()
  )
  const leafSampler = new MeshSurfaceSampler(leafCone).build()
  const needle = tripleFace(new THREE.IcosahedronGeometry(0.1, 0), 3)
  const leafParts = []
  for (let i = 0; i < 2000; i++) {
    leafSampler.sample(q)
    const g = needle.clone()
    g.rotateX(Math.random() * Math.PI)
    g.rotateY(Math.random() * Math.PI)
    g.rotateZ(Math.random() * Math.PI)
    g.translate(q.x, q.y, q.z)
    leafParts.push(g)
  }
  const leavesGeo = BufferGeometryUtils.mergeGeometries(leafParts)
  leavesGeo.computeVertexNormals()
  const leavesMat = baseMat.clone()
  leavesMat.color.set('mediumseagreen')
  leavesMat.reflectivity = 0.9
  scene.add(new THREE.Mesh(leavesGeo, leavesMat))

  const ornCone = new THREE.Mesh(
    new THREE.CylinderGeometry(0.6, 5, 10, 8, 1, true),
    new THREE.MeshBasicMaterial()
  )
  const ornSampler = new MeshSurfaceSampler(ornCone).build()
  const pool = []
  for (let i = 0; i < 282; i++) {
    ornSampler.sample(q)
    pool.push([q.x, q.y, q.z])
  }
  const take = n =>
    Array.from({ length: n }, () => pool.splice(Math.floor(Math.random() * pool.length), 1)[0])
  const bulbsA = take(70)
  const bulbsB = take(70)
  const bowPts = take(22)
  const ballPts = take(120)

  const ballMat = baseMat.clone()
  ballMat.reflectivity = 0.8
  scene.add(makeInstanced(new THREE.SphereGeometry(0.24, 20, 20), ballMat, ballPts, 'ball'))

  const bowMat = baseMat.clone()
  bowMat.reflectivity = 0.4
  scene.add(makeInstanced(makeBowGeometry(0.15), bowMat, bowPts, 'bow'))

  const bulbGeo = new THREE.SphereGeometry(0.11, 10, 10)
  const bulbMat = new THREE.MeshBasicMaterial()
  const bulbsMeshA = makeInstanced(bulbGeo, bulbMat, bulbsA, 'bulb')
  const bulbsMeshB = makeInstanced(bulbGeo, bulbMat, bulbsB, 'bulb')
  bulbsMeshB.layers.toggle(BLOOM_LAYER)
  scene.add(bulbsMeshA)
  scene.add(bulbsMeshB)

  const controls = new OrbitControls(camera, renderer.domElement)
  controls.autoRotate = true
  controls.autoRotateSpeed = 1
  controls.enableDamping = true
  controls.enablePan = false
  controls.enableZoom = false
  controls.minPolarAngle = 0
  controls.maxPolarAngle = Math.PI / 2
  controls.target.set(0, 0, 0)
  controls.update()

  const resize = () => {
    const w = el.clientWidth
    const h = el.clientHeight
    if (!w || !h) return
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h, false)
    bloomComposer.setSize(w, h)
    finalComposer.setSize(w, h)
  }
  const ro = new ResizeObserver(resize)
  ro.observe(el)

  let raf = 0
  let lastToggle = performance.now()
  const tick = () => {
    raf = requestAnimationFrame(tick)
    controls.update()
    flow.moveAlongCurve(0.0007)

    const now = performance.now()
    if (now - lastToggle > 1000) {
      bulbsMeshA.layers.toggle(BLOOM_LAYER)
      bulbsMeshB.layers.toggle(BLOOM_LAYER)
      lastToggle = now
    }

    scene.traverse(darken)
    bloomComposer.render()
    scene.traverse(restore)
    finalComposer.render()
  }
  tick()

  return () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    controls.dispose()
    bloomComposer.dispose()
    finalComposer.dispose()
    renderer.dispose()
    renderer.domElement.remove()
  }
}
</script>

<template>
  <main class="page">
    <!-- SNOW -->
    <div class="snow">
      <span
        v-for="snow in snowflakes"
        :key="snow.id"
        class="snowflake"
        :style="{
          left: snow.left + '%',
          animationDelay: snow.delay + 's',
          animationDuration: snow.duration + 's',
          width: snow.size + 'px',
          height: snow.size + 'px'
        }"
      ></span>
    </div>

    <div class="container">
      <!-- LEFT SIDE -->
      <section class="left">
        <div class="brand">
          <img src="https://upload.wikimedia.org/wikipedia/commons/2/2b/UZINFOCOM_logo.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" alt="UZINFOCOM logo">
          <span class="brand-text">UZINFOCOM</span>
        </div>

        <div class="title">
          <h1>HAPPY</h1>
          <h1>NEW YEAR</h1>
          <div class="year">2027</div>
        </div>

        <div class="decoration"></div>
      </section>

      <!-- RIGHT SIDE -->
      <section class="right">
        <div class="tree-area">
          <div class="tree-canvas" ref="wrap"></div>
        </div>
      </section>
    </div>

    <div class="footer">
      UZINFOCOM &nbsp; | &nbsp; HAPPY NEW YEAR 2027            
    </div>
  </main>
</template>