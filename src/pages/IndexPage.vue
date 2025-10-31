<template>
  <q-page>
    
    <div 
      class="window-height column flex-center text-white text-center q-pa-md" 
      style="background: #004A99;"
    >
      <q-avatar size="150px" class="q-mb-lg">
        <img src="https://cdn.quasar.dev/img/boy-avatar.png">
      </q-avatar>

      <h1 class="text-h2 q-mb-sm" style="font-weight: 300;">
        Álvaro Rivera
      </h1>
      <p class="text-h5" style="opacity: 0.8;">
        Estudiante de Ingeniería de Sistemas | Universidad ESAN
      </p>
      <p class="text-h6 q-mt-md" style="font-weight: 300;">
        "Apasionado por la tecnología y la solución creativa de problemas."
      </p>
    </div>

    <div class="q-pa-md q-pa-md-xl">
      <div class="row q-col-gutter-lg justify-center">

        <div class="col-12 col-md-5">
          <q-card flat bordered class="full-height">
            <q-card-section>
              <div class="text-h5 q-mb-md text-primary">
                <q-icon name="person_outline" class="q-mr-sm" />
                Sobre Mí
              </div>
              <p class="text-body1">
                Como estudiante de Ingeniería de Sistemas en ESAN, estoy 
                enfocado en desarrollar soluciones tecnológicas que sean 
                eficientes y escalables.
              </p>
              <p class="text-body1">
                Disfruto analizando sistemas complejos para encontrar 
                oportunidades de mejora y optimización.
              </p>
            </q-card-section>
          </q-card>
        </div>

        <div class="col-12 col-md-5">
          <q-card flat bordered class="full-height">
            <q-card-section>
              <div class="text-h5 q-mb-md text-primary">
                <q-icon name="code" class="q-mr-sm" />
                Habilidades & Programas
              </div>
              <p class="text-body1">
                Estos son algunos de los lenguajes y herramientas que domino:
              </p>
              
              <q-chip 
                v-for="skill in skills" 
                :key="skill"
                outline 
                color="primary" 
                text-color="primary" 
                :label="skill"
                class="q-ma-xs"
              />

            </q-card-section>
          </q-card>
        </div>

      </div>
    </div>

    <q-footer class="bg-grey-2 text-primary text-center q-pa-md">
      <div>
        Desarrollado con <q-icon name="favorite" color="red" /> usando Quasar Framework.
      </div>
    </q-footer>

  </q-page>
</template>

<script setup>
import { ref } from 'vue'

defineOptions({
  name: 'IndexPage'
});

// Define tus habilidades aquí
// El 'script setup' lo hace súper fácil
const skills = ref([
  'JavaScript',
  'Vue.js',
  'Quasar',
  'Python',
  'SQL',
  'Bases de Datos',
  'Resolución de Problemas',
  'Metodologías Ágiles',
  // ¡Añade más aquí!
  'Power BI',
  'Excel Avanzado',
  'Git'
]);
</script>

<style lang="scss" scoped>
/* 'scoped' significa que estos estilos SÓLO afectan a esta página */
.text-h2 {
  font-size: 3.5rem;
  font-weight: 300;
}

.text-h5 {
  font-weight: 300;
}
</style>