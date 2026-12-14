<script setup>
import CabeceraCurso from './components/CabeceraCurso.vue'
import TablonNoticias from './components/TablonNoticias.vue'
import FechasExamenes from './components/FechasExamenes.vue'
import PiePagina from './components/PiePagina.vue'
</script>

<template>
  <div class="layout">
    <!-- 1. Componente de cabecera -->
    <CabeceraCurso />

    <!-- 2. Cuerpo principal con dos columnas (cajones de información) -->
    <main class="contenido-principal">
      <TablonNoticias />
      <FechasExamenes />
    </main>

    <!-- 3. Componente de pie de página -->
    <PiePagina />
  </div>
</template>

<style scoped>
.layout {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f4f6f8;
}

.contenido-principal {
  flex: 1;
  max-width: 1000px;
  width: 90%;
  margin: 30px auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

/* Para que en pantallas pequeñas se ponga una caja debajo de otra */
@media (max-width: 768px) {
  .contenido-principal {
    grid-template-columns: 1fr;
  }
}
</style>
