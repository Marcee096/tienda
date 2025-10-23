<script module>
// Lógica de módulo
// Se ejecuta 1 sola vez para todas las instancias
let total = 0;
</script>
<script lang="ts">
// Lógica de instancia
// Se ejecuta 1 vez al crear la instancia del componente
//se importa otro componente
import OtroParrafo from './OtroParrafo.svelte';
//se cuentan la cantidad de componentes instanciados
total += 1;
console.log(`Componente instanciado ${total} veces`);
</script>
<!-- markup, puede ser más de una etiqueta -->
<p>Esto es un párrafo de texto cursivo rojo.</p>
<OtroParrafo />
<style>
/* styles go here */
p {
color: red;
font-family: cursive;
font-size: 2em;
}
</style>