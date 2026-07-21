<template>
  <div>
    <h2>Cálculo de calificaciones</h2>
    <form @submit.prevent="calcular">
              <div class="form-group">

                <label>Nota 1</label>

                <input type="number" v-model.number="nota1" class="form-control" min="10" max="70" required>
                        <label>Nota 2</label>

        <input type="number" v-model.number="nota2" class="form-control" min="10" max="70" required>
                <label>Nota 3</label>

        <input type="number" v-model.number="nota3" class="form-control" min="10" max="70" required>

            </div>


      <div class="form-group">
        <label>Asistencia (%)</label>
        <input type="number" v-model.number="asistencia" class="form-control" min="0" max="100" required>
      </div>

      <button class="btn btn-success">Calcular</button>
    </form>

  <div v-if="resultado" class="alert mt-3" 
     :class="estado.includes('Reprobado') || resultado.includes('Error') ? 'alert-danger' : 'alert-success'">
  {{ resultado }} <br>
  {{ estado }}
</div>
      </div>
</template>

<script>
export default {
  data() {
    return {
      nota1:null,
      nota2:null,
      nota3:null,
      asistencia: null,
      resultado: '',
      estado:''
    }
  },
  //computed: {
  //  resultadoClass() {
  //    return this.resultado.includes('Aprobado') ? 'alert-success' : 'alert-danger'
   // }
  
  methods: {
    calcular() {
        if (
        this.nota1 < 10 || this.nota1 > 70 ||
        this.nota2 < 10 || this.nota2 > 70 ||
        this.nota3 < 10 || this.nota3 > 70 ||
        this.asistencia < 0 || this.asistencia > 100
      ) {
         this.resultado = 'Por favor, ingresar valores válidos para notas y asistencia'
        return
      } 
      const promedio = this.nota1*0.35 + this.nota2 *0.35 + this.nota3 *0.30
      if (promedio >= 40 && this.asistencia >= 80) {
        this.resultado = `El Promedio es: ${promedio.toFixed(2)}`
        this.estado = `Tu estado es : Aprobado`
      } else {
        this.resultado = `El Promedio es : ${promedio.toFixed(2)}`
      this.estado = `Tu estado es : Reprobado`
               }
    }
  }
}
</script>
