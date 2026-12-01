<template lang="pug">
  .curso-main-container.pb-3.tema1
    BannerInterno
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      .titulo-principal.color-acento-botones
        .titulo-principal__numero
          span 1
        h1 El <i>brief</i>

      .row.justify-content-center.align-items-center.mb-5(data-aos="fade-left")
        .col-lg-4.col-8.col-sm-6
          img(src="@/assets/curso/temas/tema1/img01.svg")
        .col-lg-8
          p Cualquier proyecto que se desee emprender, independiente del campo en el que se vaya a desarrollar, requiere una información inicial con datos que permitan conocer todos sus pormenores, para que quienes lo realicen tengan claridad total al respecto y puedan tomar decisiones con base en factores argumentados, y así se minimicen al máximo los riesgos.
          p Por consiguiente, el #[em brief] se convierte en la herramienta de información inicial para que el publicista y los creativos de la campaña puedan desarrollar las estrategias de comunicación, los conceptos creativos y las estructuras de los mensajes.
          .row
            .col-lg-12
              .cajon.color-secundario.p-4.mb-4
                p Por ende, de acuerdo con el normal funcionamiento de un proceso publicitario, el #[em brief] debe ser realizado por la empresa y puntualmente, por el departamento de mercadeo, después de realizar la recolección de toda la información que será entregada a los profesionales del área.
     
      Separador
      #t_1_1.titulo-segundo.color-acento-contenido
        h2 1.1 Tipos de #[em brief] publicitarios

      .row.justify-content-center.align-items-center.mb-5
        .col-lg-8
          p El #[em brief] nace como documento estratégico en el ámbito militar, donde las tropas hacen un proceso que llaman #[em briefing], cuando van a realizar un movimiento, emboscada o procedimiento; en él, analizan todos los pormenores, obstáculos, ventajas y oportunidades a las que se enfrentan para obtener éxitos y minimizar riesgos.
          p En muchos campos profesionales, se realiza un #[em brief] para iniciar los proyectos que se van a llevar cabo; por ejemplo, en el desarrollo de productos audiovisuales, en el diseño gráfico y en algunos procesos estratégicos empresariales.
          p Para el caso de la publicidad, no hay un modelo de #[em brief] estándar; sin embargo, hay un grupo de elementos que son indispensables y básicos en la estructura de este documento. Los cuales, se verán a continuación divididos en dos tipos de #[em brief] que se han creado para facilitar el proceso de diagnóstico y planeación de la comunicación:
        .col-lg-4.col-sm-7
          img(src="@/assets/curso/temas/tema1/img02.svg")

      .row.justify-content-start.mb-4(data-aos="zoom-in-left")
        .col-sm-12.col-lg-7
          .d-flex.align-items-center.mt-4
            img.w-card-icon(src="@/assets/curso/temas/tema1/1.png")
            h3.bg13.py-2.w-card-text #[em Brief] de primer contacto
      

      p El #[em brief] de primer contacto se elabora cuando una empresa contrata por primera vez a una agencia, asesor o #[em freelancer] publicitario. Este documento se caracteriza por ser más diagnóstico que estratégico, ya que su objetivo principal es permitir que quienes desarrollarán las estrategias de comunicación comprendan la compañía a través del análisis de las variables del mercado.
      p Este tipo de #[em brief] es más general, enfocándose en la empresa en su totalidad y no en un producto o servicio específico. En esta etapa, es crucial que quienes realizan el estudio obtengan un conocimiento amplio y profundo de la empresa.
      p Le invitamos a consultar atentamente el video que se presenta a continuación, el cual explica de manera clara los elementos fundamentales que debe contener un #[em brief] publicitario.
      figure.mb-5
        .video
          iframe(width="560" height="315" src="https://www.youtube.com/embed/MrwV11u-FW8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen)
        figcaption Video: #[em brief] publicitario

      h3 Elementos del #[em brief] de primer contacto
      .row.justify-content-center.align-items-center.mb-5
        .col-lg-4.col-8.col-sm-4
          img(src="@/assets/curso/temas/tema1/img03.svg")
          .py-2
        .col-lg-8.col-sm-7.col-10
          SlyderF.mb-5(columnas="col-lg-6 col-xl-6")(data-aos="zoom-in-left")
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico1.svg')
              .row.justify-content-center.mb-3
                .col-lg-6.fondo-amarillo
                  h4.text-center Nombre de la empresa
              p.text-center Se indica el nombre o razón social de la empresa a la que se le realizará la estrategia.
              
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico2.svg')
              .row.justify-content-center.mb-3
                .col-lg-10.fondo-amarillo
                  h4.text-center ¿Qué hace la empresa?
              p.text-center En este punto se puede relacionar la misión de la empresa, si es que la tiene. Es importante aclarar que muchas Mipymes, carecen de planeación estratégica, por lo que es recomendable guiar al empresario para que entregue la información de la forma más adecuada posible.

            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico3.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Objetivo principal de la empresa
              p.text-center Así como en el caso anterior con la misión, en este punto se puede relacionar la visión que la empresa tenga consignada en su plan estratégico.

            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico4.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Diferenciación de la empresa
              p.text-center Fortaleza principal, innovación o propuesta de valor.
          
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico5.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Promesas secundarias
              p.text-center Otras fortalezas importantes que tenga la empresa.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-5.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico6.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Mercado objetivo
              p.text-center Se describen las personas que compran o comprarían los productos o servicios de la empresa, es importante hacerlo lo más detallado posible.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico7.svg')
              .row.justify-content-center.mb-3
                .col-lg-10.fondo-amarillo
                  h4.text-center Portafolio de productos o servicios
              p.text-center Se relacionan los productos o servicios de la empresa con una pequeña descripción de cada uno.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico8.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Antecedentes publicitarios
              p.text-center Se describen y anexan las piezas gráficas, campañas, avisos utilizados en redes sociales y cualquier táctica promocional que la empresa haya realizado en los diferentes medios.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico9.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Necesidades publicitarias
              p.text-center Se indica lo que el empresario manifiesta necesitar en cuanto a promoción, marca, realización de campañas, publicidad en medios digitales, etc.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico10.svg')
              .row.justify-content-center.mb-3
                .col-lg-10.fondo-amarillo
                  h4.text-center Resultados esperados con la publicidad
              p.text-center Se indica lo que el empresario espera suceda con las estrategias de promoción y comunicación que va a realizar.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico11.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Competencia
              p.text-center Se requiere mencionar los competidores y posibles sustitutos que puedan sustraerle compradores a la empresa. También es importante hacer una reseña de cada uno, donde se indiquen sus fortalezas principales.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico12.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Políticas de la empresa
              p.text-center Deben escribirse las políticas y filosofías que guían el funcionamiento de la empresa, la manera de hacer las cosas, el trato con los clientes, la relación con el personal, campañas de bien social, etc.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico13.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Posicionamiento
              p.text-center Se describe el posicionamiento de la empresa, la percepción que tienen los consumidores de ella o de sus marcas, y el nivel de recordación.
            
            .tarjeta.color-secundario-cus.p-4
              .row.justify-content-center.mb-3
                .col-sm-3.col-lg-4.my-5.d-none.d-lg-block
                  img(src='@/assets/curso/temas/tema1/ico14.svg')
              .row.justify-content-center.mb-3
                .col-lg-8.fondo-amarillo
                  h4.text-center Contacto
              p.text-center Se escriben los datos de la persona que estará comunicada con la agencia, asesor o #[em freelancer] publicitario.
        
        .row.justify-content-start.mb-4(data-aos="zoom-in-left")
          .col-sm-12.col-lg-7
            .d-flex.align-items-center.mt-4
              img.w-card-icon(src="@/assets/curso/temas/tema1/2.png")
              h3.bg13.py-2.w-card-text #[em Brief] de campaña táctica


        .row.justify-content-center.align-items-center.mb-5(data-aos="fade-left")
          .col-lg-4.col-8.col-sm-6
            img(src='@/assets/curso/temas/tema1/img04.png')
          .col-lg-8
            .py-2
            p Para este #[em brief], al contrario del de primer contacto, su finalidad es el desarrollo estratégico de la comunicación de una empresa, para lograr un resultado en particular. Es importante tener en cuenta que una táctica es una pequeña parte de una estrategia; por lo tanto, cuando una empresa requiere de la implementación de un plan de comunicaciones, tendrá la necesidad de crear varios de ellos. También, cabe resaltar que este tipo de brief tiene un enfoque específico en un producto o servicio o en su defecto, en una línea de estos; es poco frecuente que sea funcional para aquellos que pertenecen a varias líneas, a no ser que la estrategia sean ofertas que los involucre en una misma campaña. 
            p El #[em brief] de campaña táctica, es un #[em brief] que además de hacer diagnóstico de algunas variables de la empresa, tiene componentes estratégicos y creativos, los cuales permiten que el departamento o la persona encargada del mercadeo de la Mipyme y el creativo publicitario, sean coparticipes del desarrollo de la táctica de comunicación a implementar. Para complementar esta información diríjase al siguiente video: 


      figure.mb-5
        .video
          iframe(width="560" height="315" src="https://www.youtube.com/embed/WTEgWp3YTm4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen)
        figcaption Video: #[em Brief] de campaña táctica

      .row.justify-content-start.mb-4(data-aos="zoom-in-left")
        .col-sm-12.col-lg-7
          .d-flex.align-items-center.mt-4
            img.w-card-icon(src="@/assets/curso/temas/tema1/3.png")
            h3.bg13.py-2.w-card-text Elementos del #[em brief] de campaña táctica
      .py-3
      AcordionA(tipo="b" clase-tarjeta="tarjeta bgimg")
        .row.justify-content-center.align-items-center.mb-5(titulo="Indentificación")
          .col-md-6.mb-4.mb-md-0
            h5 Identificación de la campaña a realizar: 
            p se deben incluir los datos relevantes de la campaña para su identificación: ciudad, fecha, cliente, producto, campaña y contacto.
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img05.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Necesidad")
          .col-md-7.mb-4.mb-md-0
            p #[b  Necesidad de la marca:] hace referencia a la necesidad de comunicación de la empresa y se divide en los siguientes puntos.
            .row
              .col-md-2.mb-4.mb-md-0.col-2
                img(src="@/assets/curso/temas/tema1/law1.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b Antecedentes:] un punto muy importante, porque describe todos los pormenores de la marca, que finalmente son las razones por las que la empresa ha decidido realizar la campaña; aquí, se deben relacionar los historiales de ventas, las ofensivas de la competencia, los cambios de comportamiento del mercado, los altos niveles de participación, los cambios en las tendencias o cualquier otro factor que afecte de forma negativa o positiva las ventas o posicionamiento de la marca.
          
              .col-md-2.mb-4.mb-md-0.col-2
                img(src="@/assets/curso/temas/tema1/law1.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b La necesidad de la marca:] una vez entendida la situación del producto o servicio, es necesario plantear con base en dicha información, qué requiere la marca en cuanto a la comunicación para superar los obstáculos planteados o mantenerse en una situación favorable, si es el caso.

              .col-md-2.mb-4.mb-md-0.col-2
                img(src="@/assets/curso/temas/tema1/law1.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b Residual de la comunicación:] ya planteada la necesidad, es claro lo que se busca con la comunicación, este punto describe lo que la empresa busca que suceda una vez la campaña haya sido expuesta al mercado.
              .py-2
              .col-md-2.mb-4.mb-md-0.col-2
                img(src="@/assets/curso/temas/tema1/law1.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b Descripción del proyecto:] gracias a la recolección y análisis de información relevante del producto, la empresa tiene las herramientas para la formulación de estrategias que permiten el aumento de ventas y posicionamiento de marca; en este punto deben exponerse para que la agencia de publicidad, asesor o #[em freelancer] sean capaces de comprenderlas e interpretarlas y les suministren recursos para la elaboración de la estrategia creativa.

          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img06.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Objetivos")
          .col-md-6.mb-4.mb-md-0
            p #[b  Objetivos:] para el desarrollo de una campaña táctica, la empresa debe trazarse dos tipos de objetivos:
            .row
              .col-md-2.mb-4.mb-md-0.col-3
                img(src="@/assets/curso/temas/tema1/law2.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b Objetivo de comunicación:] es cualitativo y su enfoque está en el actuar del mercado objetivo, en su pensamiento o en sus sentimientos frente al mensaje al que será expuesto.

              .col-md-2.mb-4.mb-md-0.col-3
                img(src="@/assets/curso/temas/tema1/law3.svg")
              .col-md-10.mb-4.mb-md-0
                p #[b Objetivo de medios:] se plantea desde un punto de vista más cuantitativo y se enfoca en la cantidad de personas pertenecientes al mercado meta que va a alcanzarse con la campaña.
          
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img07.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="<i>Target</i>")
          .col-md-6.mb-4.mb-md-0
              p #[em #[b  Target:]] siendo la variable más importante del mercado, el target de la marca es el elemento principal a analizar en un #[em brief] para el desarrollo de la campaña. Para este punto, deben tenerse en cuenta dos partes fundamentales:
              .row
                .col-md-2.mb-4.mb-md-0.col-3
                  img(src="@/assets/curso/temas/tema1/law4.svg")
                .col-md-10.mb-4.mb-md-0
                  p #[b Grupo objetivo:] debe ser descrito a partir de las características demográficas, las cuales permitirán poner a este grupo de consumidores en un contexto social y diferenciarlo de la masa.


                .col-md-2.mb-4.mb-md-0.col-3
                  img(src="@/assets/curso/temas/tema1/law5.svg")
                .col-md-10.mb-4.mb-md-0
                  p #[b #[em Target] comunicacional:]  también es conocido como arquetipo de cliente; es una descripción individualizada y detallada del consumidor del producto o usuario del servicio a nivel psicográfico y conductual. En algunos productos, es necesario realizar varios targets comunicacionales y del desarrollo de múltiples versiones de la campaña para llegar a varios nichos.
          
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img08.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Mensaje")
          .col-md-6.mb-4.mb-md-0
              p #[b  Mensaje principal a comunicar:] la razón principal por la que se hace un #[em brief], es el desarrollo de un mensaje publicitario que luego será expuesto con imágenes, textos, videos, audios y la combinación de todos ellos. En este punto, la empresa toma las decisiones del mensaje a comunicar para que la agencia, asesor o #[em freelancer] publicitario las conviertan en conceptos creativos originales, llamativos y atractivos. Se divide en los siguientes elementos:
              .row.align-items-center
                .col-md-2.mb-4.mb-md-0.col-3
                  img(src="@/assets/curso/temas/tema1/law6.svg")
                .col-md-10.mb-2.mb-md-0
                  p #[b Beneficio racional:] describe lo que el consumidor debería pensar una vez sea expuesto al mensaje de la campaña.
                
                .col-md-2.mb-4.mb-md-0.col-3
                  img(src="@/assets/curso/temas/tema1/law7.svg")
                .col-md-10.mb-4.mb-md-0
                  p #[b Beneficio emocional:] aquí se expresa lo que el consumidor debería sentir cuando el mensaje de la campaña lo impacte. Este elemento se convierte en la base de ello, teniendo en cuenta que los estudios han determinado que la decisión de compra se realiza principalmente por los sentimientos; es decir, en la adquisición de un bien, prima el beneficio emocional por encima del racional.
          
                .col-md-2.mb-4.mb-md-0.col-3
                  img(src="@/assets/curso/temas/tema1/law8.svg")
                .col-md-10.mb-4.mb-md-0
                  p #[b #[em Reason to believe:]] conocida también como #[em reason why] (la razón del porqué). Se refiere al motivo por la que el consumidor va a decidirse por el producto que se está promocionando, por qué debe creer que es mejor que el de la competencia.
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img09.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Qué no debe")
          .col-md-6.mb-4.mb-md-0
            p #[b Qué no debe entenderse con el mensaje:] todo mensaje por claro y conciso que sea, puede llevar a confusiones y malentendidos. Por ello, este punto debe prever esos posibles baches y manifestar qué no debe creer el consumidor con la campaña o qué asociación viciosa debe evitarse con lo que se proyecte.
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img10.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Piezas")
          .col-md-6.mb-4.mb-md-0
            p #[b  Piezas a desarrollar:] de acuerdo con los medios planteados y con las versiones que deben hacerse de los anuncios, es necesario definir qué piezas se van a crear; adicional, es necesario relacionar:
              .row
                .col-md-2.mb-4.mb-md-0.col-4
                  img(src="@/assets/curso/temas/tema1/law9.svg")
                .col-md-10.mb-4.mb-md-0
                  p #[b Guías de ejecución:] definen cómo se van a realizar las piezas anteriormente descritas: tipos de gráficos, colores predominantes, formatos, tamaños, tipografías, etc.
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img11.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Cronograma")
          .col-md-6.mb-4.mb-md-0
            p #[b Cronograma de trabajo:]  es donde el empresario determina cuándo debe ser entregada la campaña por parte de la agencia, el asesor o el #[em freelancer].
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img12.png")
        
        .row.justify-content-center.align-items-center.mb-5(titulo="Legales")
          .col-md-6.mb-4.mb-md-0
            p #[b Legales:] se deben relacionar aquellos elementos que la empresa debe incluir por temas legales o éticos: textos de advertencia, logos de entidades de vigilancia, logos de la empresa, iconos o fuentes de derechos de autor o demás elementos que considere el empresario.
          .col-md-4.mb-4.mb-md-0.col-8
            img(src="@/assets/curso/temas/tema1/img13.png")
      
      p Una vez el #[em brief] sea diligenciado y entregado a la empresa, debe ser un documento disponible para que todos los creativos y ejecutivos de la agencia, puedan consultarlo cada vez que lo requieran.

</template>

<script>
export default {
  name: 'Tema1',
  components: {},
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
