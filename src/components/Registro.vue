<template>
  <div>
    <h2>Formulario de registro</h2>
    <form @submit.prevent="validar">
      <div class="form-group">
        <label>Nombre</label>
        <input type="text" v-model="nombre" class="form-control" required>
      </div>

      <div class="form-group">
        <label>Correo</label>
        <input type="email" v-model="correo" class="form-control" required>
      </div>

      <div class="form-group">
        <label>Contraseña</label>
        <input type="password" v-model="password" class="form-control" required>
      </div>

      <div class="form-group">
        <label>Repetir Contraseña</label>
        <input type="password" v-model="password2" class="form-control" required>
      </div>

      <button class="btn btn-primary">Enviar</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      nombre: '',
      correo: '',
      password: '',
      password2: ''
    }
  },
  methods: {
    validar() {
      if (!this.nombre || !this.correo || !this.password || !this.password2) {
        alert('Todos los campos son obligatorios')
        return
      }
      if (this.password !== this.password2) {
        alert('Las contraseñas no coinciden')
        return
      }
      alert('El registro se ha realizado correctamente')
    }
  }
}
</script>
