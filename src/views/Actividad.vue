<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de los tipos y elementos del brief publicitario, los objetivos y mensajes de campaña, y la segmentación de mercados industriales y de consumidores.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            'Una empresa contrata por primera vez una agencia publicitaria. ¿Qué documento permite diagnosticar su situación general?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '*Brief* de campaña táctica.',
              esCorrecta: false,
            },
            { id: 'b', texto: '*Brief* de primer contacto.', esCorrecta: true },
            { id: 'c', texto: 'Cronograma de piezas.', esCorrecta: false },
            { id: 'd', texto: 'Guía de ejecución gráfica.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 2,
          texto:
            '¿Quién debe reunir inicialmente la información para elaborar el *brief*, según el componente?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El público objetivo.', esCorrecta: false },
            { id: 'b', texto: 'El proveedor de impresión.', esCorrecta: false },
            {
              id: 'c',
              texto: 'El departamento de mercadeo de la empresa.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Los medios de comunicación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 3,
          texto:
            'Una agencia necesita conocer todas las líneas de negocio y el posicionamiento de una compañía. ¿Qué enfoque corresponde?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Diagnóstico integral del *brief* de primer contacto.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Selección exclusiva de tipografías.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Programación de una publicación aislada.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cálculo del alcance de un anuncio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 4,
          texto:
            '¿Qué elemento del *brief* de primer contacto registra la fortaleza principal o propuesta de valor de una empresa?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Contacto.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Antecedentes publicitarios.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Portafolio.', esCorrecta: false },
            {
              id: 'd',
              texto: 'Diferenciación de la empresa.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 5,
          texto:
            'Una marca entrega ejemplos de campañas y avisos difundidos en redes sociales. ¿En qué apartado del *brief* se registran?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Resultados esperados.', esCorrecta: false },
            { id: 'b', texto: 'Antecedentes publicitarios.', esCorrecta: true },
            { id: 'c', texto: 'Políticas de la empresa.', esCorrecta: false },
            { id: 'd', texto: 'Objetivo de medios.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 6,
          texto:
            'Una empresa busca promocionar un producto específico para alcanzar un resultado concreto. ¿Qué *brief* debe desarrollar?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '*Brief* de primer contacto general.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Inventario de proveedores.', esCorrecta: false },
            { id: 'c', texto: '*Brief* de campaña táctica.', esCorrecta: true },
            { id: 'd', texto: 'Ficha de nómina.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 7,
          texto:
            'Las ventas de una marca disminuyen tras la entrada de un competidor. ¿Dónde se documenta esta situación en el *brief* táctico?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Antecedentes de la necesidad de la marca.',
              esCorrecta: true,
            },
            { id: 'b', texto: 'Guías de ejecución.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Identificación del contacto.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Legales de la campaña.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 8,
          texto:
            'En una campaña se espera que el público asocie una marca con confianza. ¿A qué tipo de objetivo corresponde?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Objetivo de medios.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Objetivo de cobertura geográfica.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Objetivo de producción.', esCorrecta: false },
            { id: 'd', texto: 'Objetivo de comunicación.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 9,
          texto:
            '¿Qué objetivo establece cuántas personas del mercado meta se pretende alcanzar con una campaña?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Objetivo de identidad corporativa.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Objetivo de medios.', esCorrecta: true },
            { id: 'c', texto: 'Objetivo de contratación.', esCorrecta: false },
            { id: 'd', texto: 'Objetivo de empaque.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 10,
          texto:
            '¿Cuál información caracteriza al *target* comunicacional según el componente?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Solo el municipio de venta.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Únicamente la cantidad de piezas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Rasgos psicográficos y conductuales de un consumidor específico.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Exclusivamente los costos de distribución.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 11,
          texto:
            'Una campaña explica que un producto dura más y busca generar tranquilidad. ¿Qué distingue el beneficio emocional?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La sensación de tranquilidad que se espera provocar.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'La medida técnica de duración del producto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La lista de formatos publicitarios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El número estimado de impresiones.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 12,
          texto:
            '¿Qué elemento del mensaje justifica por qué el consumidor debería creer en la superioridad del producto?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Cronograma de trabajo.', esCorrecta: false },
            { id: 'b', texto: 'Grupo objetivo.', esCorrecta: false },
            { id: 'c', texto: 'Guía de ejecución.', esCorrecta: false },
            {
              id: 'd',
              texto: '*Reason to believe* o *reason why*.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 13,
          texto:
            'Antes de producir los anuncios, el equipo define tamaños, colores y tipografías. ¿Qué apartado del *brief* utiliza?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Mercado potencial.', esCorrecta: false },
            { id: 'b', texto: 'Guías de ejecución.', esCorrecta: true },
            {
              id: 'c',
              texto: 'Residual de la comunicación.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Nivel de ingresos.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 14,
          texto:
            'Una empresa vende máquinas a fabricantes de artículos de cuero. ¿Qué mercado debe segmentar principalmente?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Mercado de compradores finales domésticos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Mercado de ocio y recreación.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Mercado industrial B2B.', esCorrecta: true },
            {
              id: 'd',
              texto: 'Mercado de consumo infantil.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 15,
          texto:
            'En la segmentación industrial, ¿para qué se selecciona inicialmente el universo?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para delimitar la cobertura geográfica alcanzable.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Para definir el mensaje emocional final.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Para seleccionar el color del logotipo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Para determinar las tipografías del anuncio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 16,
          texto:
            '¿Qué caracteriza al mercado potencial de consumidores en el componente?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Solo incluye clientes que ya compraron.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Se limita a un perfil psicográfico individual.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Excluye posibles compradores sin compras previas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Reúne posibles consumidores mediante rangos demográficos amplios.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 17,
          texto:
            '¿Qué variable permite ajustar lenguaje y temas de los anuncios al caracterizar el mercado real?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Fecha de entrega de la campaña.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Nivel educativo.', esCorrecta: true },
            {
              id: 'c',
              texto: 'Cantidad de archivos gráficos.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Nombre de la agencia.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 18,
          texto:
            'Una marca segmenta por tradiciones, costumbres y valores compartidos. ¿Qué variable psicográfica está analizando?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Edad.', esCorrecta: false },
            { id: 'b', texto: 'Cobertura logística.', esCorrecta: false },
            { id: 'c', texto: 'Cultura.', esCorrecta: true },
            { id: 'd', texto: 'Nivel de ingresos.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 19,
          texto:
            'En el análisis de los cuatro «quién», una madre paga un juguete que usará su hijo. ¿Qué identifica «quién consume»?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Al hijo que utiliza el juguete.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'A la madre que entrega el dinero.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Al vendedor del establecimiento.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'A la agencia que diseña la campaña.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
        {
          id: 20,
          texto:
            'Una empresa identifica si sus clientes pagan en efectivo, tarjeta o cuotas. ¿Qué variable del esquema QC2D examina?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Dónde compra.', esCorrecta: false },
            { id: 'b', texto: 'Cuando compra.', esCorrecta: false },
            { id: 'c', texto: 'Qué compra.', esCorrecta: false },
            { id: 'd', texto: 'Cómo compra.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del *brief* y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los tipos de *brief* y el proceso de segmentación para fortalecer la comprensión del componente.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión de la estructura del brief y la segmentación de mercados.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
