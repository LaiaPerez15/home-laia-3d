<template>
  <div
    ref="sceneContainer"
    class="scene-container"
    @dragover.prevent
    @drop="onDrop"
  ></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";

const sceneContainer = ref(null);

let scene, camera, renderer, controls;
let animationFrameId;
let floorMesh;

const placedFurnitureTypes = ref(new Set());
let selectedObject = null;

const modelConfig = {
  cama: { scale: 1 },
  escritorio: { scale: 0.003 },
  estanteria: { scale: 2.2 },
  armario: { scale: 3.5 },
  plantita: { scale: 3 },
  puff: { scale: 8 },
};

const initThreeJS = () => {
  scene = new THREE.Scene();

  camera = new THREE.PerspectiveCamera(
    45,
    sceneContainer.value.clientWidth / sceneContainer.value.clientHeight,
    0.1,
    1000,
  );
  camera.position.set(15, 15, 15);
  camera.lookAt(0, 0, 0);

  renderer = new THREE.WebGLRenderer({
    alpha: true,
    antialias: true,
  });

  renderer.setClearColor(0x000000, 0);
  renderer.setSize(
    sceneContainer.value.clientWidth,
    sceneContainer.value.clientHeight,
  );
  renderer.shadowMap.enabled = true;
  sceneContainer.value.appendChild(renderer.domElement);

  const ambientLight = new THREE.AmbientLight(0xffffff, 1.5); // Luz un poco más fuerte
  scene.add(ambientLight);
  const directionalLight = new THREE.DirectionalLight(0xffffff, 2);
  directionalLight.position.set(10, 20, 10);
  directionalLight.castShadow = true;
  scene.add(directionalLight);

  // Suelo y Paredes
  const floorGeometry = new THREE.PlaneGeometry(20, 20);
  const floorMaterial = new THREE.MeshStandardMaterial({ color: 0xbcbcbc });
  floorMesh = new THREE.Mesh(floorGeometry, floorMaterial);
  floorMesh.rotation.x = -Math.PI / 2;
  floorMesh.receiveShadow = true;
  scene.add(floorMesh);

  const gridHelper = new THREE.GridHelper(20, 20, 0x000000, 0x000000);
  gridHelper.material.opacity = 0.2;
  gridHelper.material.transparent = true;
  scene.add(gridHelper);

  const wallMaterial = new THREE.MeshStandardMaterial({ color: 0xc90076 });
  const wall1 = new THREE.Mesh(new THREE.BoxGeometry(20, 5, 0.5), wallMaterial);
  wall1.position.set(0, 2.5, -10.25);
  scene.add(wall1);

  const wall2 = new THREE.Mesh(new THREE.BoxGeometry(0.5, 5, 20), wallMaterial);
  wall2.position.set(-10.25, 2.5, 0);
  scene.add(wall2);

  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.05;
  controls.maxPolarAngle = Math.PI / 2 - 0.05;

  window.addEventListener("resize", onWindowResize);
  window.addEventListener("pointerdown", onPointerDown);
  window.addEventListener("keydown", onKeyDown);
};
// Busca el "padre principal" del objeto que hemos tocado
const getFurnitureRoot = (object) => {
  let current = object;
  while (current) {
    // Si encontramos la etiqueta que le pusimos al modelo base, ¡es este!
    if (current.userData && current.userData.isFurnitureRoot) {
      return current;
    }
    current = current.parent;
  }
  return null;
};
// --- 2. SELECCIÓN MEJORADA ---
const onPointerDown = (event) => {
  const rect = sceneContainer.value.getBoundingClientRect();
  const mouse = new THREE.Vector2();
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1; // esto es para convertir la posición del ratón a coordenadas de -1 a 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1; // invertimos el eje Y porque en Three.js el Y positivo va hacia arriba

  const raycaster = new THREE.Raycaster();
  raycaster.setFromCamera(mouse, camera);

  const intersects = raycaster.intersectObjects(scene.children, true);

  // 1. Buscamos la RAÍZ del mueble que acabamos de tocar
  let clickedFurnitureRoot = null;
  for (let hit of intersects) {
    const root = getFurnitureRoot(hit.object);
    if (root) {
      clickedFurnitureRoot = root;
      break;
    }
  }

  // 2. Quitamos el color rojo al mueble anterior (si lo había)
  if (selectedObject && selectedObject !== clickedFurnitureRoot) {
    selectedObject.traverse((child) => {
      if (child.isMesh && child.userData.originalEmissive !== undefined) {
        child.material.emissive.setHex(child.userData.originalEmissive);
      }
    });
    selectedObject = null;
  }

  // 3. Seleccionamos el modelo ENTERO y lo pintamos de rojo oscuro
  if (clickedFurnitureRoot) {
    selectedObject = clickedFurnitureRoot;

    selectedObject.traverse((child) => {
      if (child.isMesh) {
        if (child.userData.originalEmissive === undefined) {
          child.userData.originalEmissive = child.material.emissive.getHex();
        }
        child.material.emissive.setHex(0x550000);
      }
    });
  }
};

// --- 3. MOVIMIENTO Y ROTACIÓN ---
const onKeyDown = (event) => {
  if (!selectedObject) return;

  const moveSpeed = 0.5;

  switch (event.key) {
    case "ArrowUp":
      selectedObject.position.z -= moveSpeed;
      break;
    case "ArrowDown":
      selectedObject.position.z += moveSpeed;
      break;
    case "ArrowLeft":
      selectedObject.position.x -= moveSpeed;
      break;
    case "ArrowRight":
      selectedObject.position.x += moveSpeed;
      break;
    case "r":
    case "R":
      selectedObject.rotation.y += Math.PI / 2; // Rota 90 grados en Y
      break;
    case "+":
      selectedObject.scale.multiplyScalar(1.1);
      break;
    case "-":
      selectedObject.scale.multiplyScalar(0.9);
  }
};

const onDrop = (event) => {
  event.preventDefault();
  const furnitureType = event.dataTransfer.getData("furniture-type");
  if (!furnitureType) return;

  if (placedFurnitureTypes.value.has(furnitureType)) {
    alert("¿Tú eres tonto o qué?. ¡Solo se permite uno de cada tipo!");
    return;
  }

  const rect = sceneContainer.value.getBoundingClientRect();
  const mouse = new THREE.Vector2();
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;

  const raycaster = new THREE.Raycaster();
  raycaster.setFromCamera(mouse, camera);
  const intersects = raycaster.intersectObject(floorMesh);

  if (intersects.length > 0) {
    const dropPoint = intersects[0].point;
    addFurnitureToScene(furnitureType, dropPoint);
    placedFurnitureTypes.value.add(furnitureType);
  }
};

const addFurnitureToScene = (type, position) => {
  const loader = new GLTFLoader();

  loader.load(`/models/${type}.glb`, (gltf) => {
    const model = gltf.scene;

    const config = modelConfig[type] || { scale: 1 };
    const scaleToUse =
      typeof UNIFORM_SCALE === "number" ? UNIFORM_SCALE : config.scale || 1;
    model.scale.set(scaleToUse, scaleToUse, scaleToUse);
    model.position.set(position.x, 0, position.z);

    // ETIQUETA CLAVE: Marcamos la raíz del modelo entero como "isFurnitureRoot"
    model.userData = { isFurnitureRoot: true, type: type };

    model.traverse((child) => {
      if (child.isMesh) {
        child.castShadow = true;
        child.receiveShadow = true;
      }
    });

    scene.add(model);
  });
};

const clearScene = () => {
  const objectsToRemove = [];
  scene.traverse((child) => {
    // Ahora buscamos y borramos los objetos raíz
    if (child.userData && child.userData.isFurnitureRoot) {
      objectsToRemove.push(child);
    }
  });

  objectsToRemove.forEach((obj) => scene.remove(obj));
  placedFurnitureTypes.value.clear();
  selectedObject = null;
};

defineExpose({ clearScene });

const onWindowResize = () => {
  if (!sceneContainer.value) return;
  camera.aspect =
    sceneContainer.value.clientWidth / sceneContainer.value.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(
    sceneContainer.value.clientWidth,
    sceneContainer.value.clientHeight,
  );
};

const animate = () => {
  animationFrameId = requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
};

onMounted(() => {
  initThreeJS();
  animate();
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", onWindowResize);
  window.removeEventListener("pointerdown", onPointerDown);
  window.removeEventListener("keydown", onKeyDown);
  cancelAnimationFrame(animationFrameId);
  if (renderer) renderer.dispose();
});
</script>

<style scoped>
.scene-container {
  width: 100%;
  height: 100%;
  overflow: hidden;
  display: block;
  background-color: #f7a9cf66;
}
</style>
