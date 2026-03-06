<template>
  <div class="sidebar">
    <h2>Mobiliario</h2>
    <p class="subtitle">Arrastra los objetos para diseñar la habitación.</p>

    <div class="furniture-list">
      <div
        v-for="item in libraryItems"
        :key="item.id"
        class="furniture-item"
        draggable="true"
        @dragstart="onDragStart($event, item)"
      >
        <div class="item-content">
          <div class="icon-wrapper">
            <span class="icon">{{ item.icon }}</span>
          </div>
          <div class="info">
            <span class="name">{{ item.name }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const libraryItems = ref([
  { id: 'cama', name: 'Cama', icon: '🛏️' },
  { id: 'escritorio', name: 'Escritorio', icon: '🪑' },
  { id: 'estanteria', name: 'Estantería', icon: '📚' },
  { id: 'plantita', name: 'Plantita', icon: '🪴' },
  { id: 'puff', name: 'Puff', icon: '🛋️' },
  { id: 'armario', name: 'Armario', icon: '🧥' }
]);

const onDragStart = (event, item) => {
  event.dataTransfer.setData("furniture-type", item.id);
  event.dataTransfer.effectAllowed = "copy";
};
</script>

<style scoped>
.sidebar {
  padding: 25px;
  height: 100%;
  overflow-y: auto;
}

h2 {
  margin-top: 0;
  font-size: 1.3rem;
  color: #c21568; /* Forzamos blanco para el estilo glassmorphism */
  font-weight: 800;
  letter-spacing: 0.5px;
}

.subtitle {
  font-size: 0.8rem;
  color: rgba(138, 23, 113, 0.6);
  margin-bottom: 25px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.furniture-list {
  display: flex;
  flex-direction: column;
  gap: 12px; /* Espacio entre cajitas */
}

/* LA CAJITA / PÍLDORA */
.furniture-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 18px;
  
  /* Estilo visual de la imagen */
  background: rgba(255, 255, 255, 0.075); 
  border: 1.5px solid rgba(255, 255, 255, 0.4); /* Borde blanco marcado */
  border-radius: 15px; /* Forma de píldora total */
  
  cursor: grab;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  color: #c90076;
}

.furniture-item:hover {
  background: rgba(255, 255, 255, 0.2);
  border-color: #c90076CC;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}

.item-content {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-wrapper {
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.info {
  display: flex;
  flex-direction: column;
}

.name {
  font-weight: 600;
  font-size: 0.9rem;
  letter-spacing: 0.3px;
}

/* SECCIÓN DERECHA (Drag + Icono) */
.drag-info {
  display: flex;
  align-items: center;
  gap: 6px;
  opacity: 0.6;
}

.drag-text {
  font-size: 0.7rem;
  text-transform: uppercase;
  font-weight: 700;
}

.drag-icon {
  font-size: 0.9rem;
}

/* Personalización del scroll para que no rompa el diseño */
.sidebar::-webkit-scrollbar {
  width: 4px;
}
.sidebar::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.2);
  border-radius: 5px;
}
</style>