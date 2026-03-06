<template>
  <div class="app-background">
    
    <div class="glass-board">
      
      <header class="topbar-area">
        <TopBar @clear-room="handleClearRoom" />
      </header>

      <div class="content-area">
      
        <aside class="sidebar-area">
          <SideBar />
        </aside>

        <main class="main-area">
          <Room3D ref="room3dRef" />
        </main>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import TopBar from "./components/TopBar.vue";
import SideBar from "./components/SideBar.vue";
import Room3D from "./components/Room3D.vue";

const room3dRef = ref(null);

const handleClearRoom = () => {
  if (room3dRef.value) {
    room3dRef.value.clearScene();
  }
};
</script>

<style>
body, html {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: 'Inter', -apple-system, sans-serif;
  box-sizing: border-box; 
}

*, *:before, *:after {
  box-sizing: inherit;
}

/* --- EL FONDO --- */
.app-background {
  height: 100vh;
  width: 100vw;
  display: flex;
  align-items: center;
  justify-content: center;
  background-image: url('/fondo.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
}

/* --- EL TABLERO DE CRISTAL PRINCIPAL (Contenedor Padre) --- */
.glass-board {
  width: 96vw; 
  height: 94vh; 
  
  display: flex;
  flex-direction: column;
  gap: 20px; 
  padding: 20px; 
  
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(8px) saturate(50%);
  border: 1px solid rgba(255, 255, 255, 0.4);
  border-radius: 32px;
  box-shadow: 0 24px 48px rgba(0, 0, 0, 0.2);
}

/* --- CAJA 1: TOPBAR --- */
.topbar-area {
  height: 80px; 
  flex-shrink: 0; /* Evita que se aplaste */
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.3); 
  border-radius: 20px; 
  box-shadow: inset 0 0 15px rgba(255, 255, 255, 0.02);
}

.content-area {
  display: flex;
  flex: 1; 
  gap: 20px; 
  overflow: hidden;
}

/* --- CAJA 2: SIDEBAR --- */
.sidebar-area {
  width: 300px; /* Un pelín más ancho para que respiren los botones */  
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 20px; 
  box-shadow: inset 0 0 15px rgba(255, 255, 255, 0.02);
  
  overflow-y: auto;
}

/* --- CAJA 3: ESCENA 3D --- */
.main-area {
  flex: 1; 
  position: relative;
  overflow: hidden;
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.4);

  background-color: #f7a9cf73; 
  backdrop-filter: blur(10px) saturate(60%);
  -webkit-backdrop-filter: blur(5px) saturate(60%);

  /* Opcional: un brillo interno para que parezca más cristalino */
  box-shadow: inset 0 0 20px rgba(255, 255, 255, 0.2);
}

::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.3); border-radius: 10px; }
::-webkit-scrollbar-thumb:hover { background: rgba(255, 255, 255, 0.5); }
</style>