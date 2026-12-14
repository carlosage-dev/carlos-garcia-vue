<template>
  <section class="caja">
    <h2>📅 Exámenes, FFE y Expedientes</h2>
    <div class="aviso-item">
      <h3>📝 Próximos Exámenes</h3>
      <p><strong>Desarrollo de Interfaces:</strong> Práctica de componentes en Vue 3 (Próximo viernes).</p>
      <p><strong>Acceso a Datos:</strong> Conexión a bases de datos sin que explote el servidor.</p>
    </div>

    <div class="aviso-item">
      <h3>🏢 Formación en Empresa (FFE)</h3>
      <p>Ya está abierto el plazo para revisar el listado de empresas colaboradoras y actualizar el CV.</p>
    </div>

    <div class="aviso-item">
      <h3>🎓 Consulta de Calificaciones</h3>
      <p>Las notas provisionales de la evaluación se publicarán en Raíces y en el Aula Virtual.</p>
    </div>
  </section>
</template>

<style scoped>
.caja {
  background: #ffffff;
  border: 1px solid #ddd;
  border-left: 5px solid #35495e;
  border-radius: 8px;
  padding: 20px;
  color: #333;
}
h2 {
  margin-top: 0;
  color: #35495e;
}
.aviso-item {
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid #eee;
}
.aviso-item:last-child {
  border-bottom: none;
  margin-bottom: 0;
}
h3 {
  margin: 0 0 5px;
  font-size: 1.05rem;
  color: #42b883;
}
p {
  margin: 4px 0;
  font-size: 0.95rem;
}
</style>