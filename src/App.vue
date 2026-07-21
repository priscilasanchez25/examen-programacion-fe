<template>
  <div id="app">
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
      <a class="navbar-brand" href="#">FrontEnd Taller</a>
      <ul class="navbar-nav ml-auto">
        <li class="nav-item" @click="tab='calificaciones'">
          <a class="nav-link" href="#">Cálculo de calificaciones</a>
        </li>
        <li class="nav-item" @click="tab='registro'">
          <a class="nav-link" href="#">Formulario de registro</a>
        </li>
      </ul>
    </nav>

    <div class="container mt-4">
      <Calificaciones v-if="tab==='calificaciones'" />
      <Registro v-if="tab==='registro'" />
    </div>
  </div>
</template>

<script>
import Calificaciones from './components/Calificaciones.vue'
import Registro from './components/Registro.vue'

export default {
  name: 'App',
  components: { Calificaciones, Registro },
  data() {
    return { tab: 'calificaciones' }
  }
}
</script>
