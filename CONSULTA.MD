# Cuestionario: Frameworks de CSS y Metodología BEM

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: Fundamentos de los Frameworks de CSS

* **1.1.** ¿Qué es un **Framework de CSS**? Explícalo con una analogía del mundo real que no sea de programación (por ejemplo, un kit de bloques de construcción, una plantilla para dibujar, etc.) para facilitar su comprensión.
* **1.2.** ¿Qué problemas principales vienen a solucionar los frameworks de CSS en el desarrollo web? Menciona y explica al menos dos ventajas clave de utilizarlos.

**[ESPACIO PARA TU RESPUESTA 1]**

1.1. Es un conjunto de archivos que contiene un conjunto de estilos preescritos que sirven para construir una interfaz visual de manera más rápida y eficiente. En lugar de escribir todo el código el framework proporciona clases y estilos listos para utilizar.

Ejemplo: Un libro de recetas para preparar algún alimento, ya que en lugar de improvisar, probar o inventar, tenemos un conjunto de pasos preestablecidos que nos proporcionan mayor agilidad y un resultado garantizado en la preparación de la comida.


1.2.
1. El problema de la agilidad: En un desarrollo sin frameworks, un desarrollador tiene que escribir el código CSS para cada botón, formulario, menú, etc. Con los frameworks, tenemos una amplia biblioteca de componentes preescritos, permitiendo mejores resultados y tiempos más optimos.
2. El preblema de la compatibilidad entre navegadores: Los diferentes navegadores interpretan el código CSS de manera distinta, lo cual obliga a los desarrolladores a escribir el codigo de manera especifica para cada navegadror. Con los frameworks, el desarrollador garantiza que funcione correctamente el diseño en la mayoría de navegadores.


### Pregunta 2: Boostrap CSS - El Ecosistema Basado en Componentes

* **2.1.** Describe la filosofía principal de **Bootstrap**, centrada en **componentes pre-diseñados** (component-based).
* **2.2.** Investiga en la documentación de Bootstrap y crea una lista con **10 clases** fundamentales. Incluye el nombre de la clase y una breve definición de lo que hace. (Ej: `.container` - Centra y ajusta el ancho del contenido). Procura que la lista incluya clases de layout (grid), componentes y utilidades.
* **2.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Bootstrap en un proyecto.

**[ESPACIO PARA TU RESPUESTA 2]**

2.1.La filosofía principal de Bootstrap se basa en el enfoque componente-basado (component-based) y Mobile-First para simplificar y acelerar la creación de interfaces web. su objetivo es proporcionar un kit de construcción estandarizado y funcional para que los desarrolladores puedan realizar sitios web completos de manera mas rápida, sin preocuparse por el diseño o la compatibilidad.

2.2.
1. .row - Crea una fila horizontal dentro del contenedor.
2. .card - Es la clase base para crear una tarjeta, un contenedor para agrupar contenido relacionado (imagenes, títulos, textos)
3. .btn-primary - Aplica el color principal del tema al botón, indicando la acción mas importante.
4. m-3 - Aplica un margen a todos los lados del elemento.
5. .col-12 - Fuerza a que un elemento ocupe la totalidad del ancho en todos los tamaños de la pantalla.
6. text-center - Alinea el texto al centro de su elemento contenedor.
7. border - Aplica un borde solido y delgado a todos los lados del elemento.
8. .rounded - Agrega un pequeño radio de borde al elemento.
9. text-white - Establece el color del texto del elemento a blanco.
10. .col-md-4 - Define una columna que ocupa 4 de 12 partes del ancho disponible en pantallas.

2.3.
Ventajas: 
1. Desarrollo rápido: Ya que no hay que escribir CSS desde cero, tenemos estructuras prediseñadas, lo cual nos acelera la fase de construcción.
2. Compatibilidad entre navegadores: Resuelve la mayoría de problemas de los diferentes navegadores.
Desventajas:
1. Diseño genérico: Ya que tantos sitios lo usan, los proyectos basados en bootstrap pueden verse muy parecidos.
2. Peso de archivos: Sobre carga de archivos que puede impactar en el rendimiento y tiempo de carga debido a los amplios componentes y utilidades.


### Pregunta 3: Tailwind CSS - El Enfoque "Utility-First"

* **3.1.** Describe la filosofía **"Utility-First"** (clases de utilidad) de **Tailwind CSS** y en qué se diferencia fundamentalmente del enfoque de Bootstrap.
* **3.2.** Investiga en la documentación de Tailwind y crea una lista con **10 clases** de utilidad. Incluye el nombre de la clase y el estilo CSS que aplica. (Ej: `.text-center` - Aplica `text-align: center;`). Procura que la lista incluya clases para manejo de colores, espaciado, tipografía y flexbox.
* **3.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Tailwind CSS en un proyecto.

**[ESPACIO PARA TU RESPUESTA 3]**

3.1. La filosofía Utility-First de Tailwind CSS es un enfoque muy diferente al de Bootstraps, que se centra en la aplicación directa de estilos mediante pequeñas clases que hacen solo una cosa. Tailwind 
css no proporciona componentes prediseñados.

3.2. 
1. bg-red-600 : Aplica - 'background-color: #dc2626;´
2. m-4 : Aplica - ´margin: 1rem;´
3. items-start : Aplica - ´align-items: flex-start;´
4. gap-2 : Aplica - ´gap:0.5rem;´
5. flex : Aplica - ´display: flex;´
6. justify-end : Aplica - ´justify-content: flex-end;´
7. text-xl : Aplica - ´font-size: 1.25rem; y line-height: 1.75rem;´
8. italic : Aplica - ´font-style: italic;´
9. text-blue-500 : Aplica - ´color: #3b82f6;´
10. font-bold : Aplica - ´font-weight: 700;´

3.3.
Ventajas:
1. Personalización y diseños únicos: Taildwin no impone estilos predefinidos, tenemos control para crear diseños.
2. Fácil mantenimiento: Los estilos estpan localizados, si se modifica un estilo solo se afecta ese elemento y no el resto del sitio.
Desventajas:
1. HTML largo: Terminan con largas listas de clases, lo cual lo hace menos legible.
2. Amplia curva de aprendizaje: Se debe memorizar o consultar constantemente la gran variedad de clases de utilidad y valores predefinidos.


### Pregunta 4: BEM - Organizando CSS Puro

* **4.1.** ¿Qué es la metodología **BEM** (Block, Element, Modifier)? Explica con tus propias palabras qué representa cada una de sus partes (Bloque, Elemento y Modificador).
* **4.2.** ¿Qué problema clave viene a solucionar BEM en el desarrollo con CSS puro? ¿Cómo ayuda a prevenir colisiones de estilos y a hacer el código más mantenible?
* **4.3.** Muestra un ejemplo de código HTML y CSS para un componente de "tarjeta de producto" (`product-card`) utilizando la sintaxis BEM. El bloque debe tener elementos como un título, una imagen y un botón, y el botón debe tener un modificador para un estado primario (ej. `product-card__button--primary`).

**[ESPACIO PARA TU RESPUESTA 4]**

4.1. Es el sistema que me ayuda a ponerle nombres a las clases CSS.
Bloque: Es el componente principal o la cosa que estamos construyendo, funciona por si sola.
Elemento: Es una parte que solo tiene sentido dentro de su bloque padre, está pegada al bloque.
Modificador: es una etiqueta extra que se aplica al bloque para cambiar la apariencia, es como un accesorio para cambiar el estado.

4.2. El problema clave que viene a solucionar es el alcance global de los selectores CSS, que lleva a la fragilidad del codigo y la dificultad para escalar proyectos grandes.
Para prevenir colisiones de estilos podemos evitar los nombres genericos y para hacer el codigo mas mantenible podemos aplicar la reutilización del bloque.

4.3. 
<div class="product-card">
    
    <img src="imagen-producto.jpg" alt="Zapatos Deportivos" class="product-card__image">
    
    <div class="product-card__content">
        <h3 class="product-card__title">Zapatillas Clásicas Runner</h3>
        
        <p class="product-card__price">$99.99</p>

        <button class="product-card_button product-card_button--primary">
            Añadir al Carrito
        </button>
    </div>
    
</div>

### Pregunta 5: Frameworks y CSS Puro - Conflictos y Convivencia

* **5.1.** ¿Es posible usar hojas de estilos personalizadas (CSS puro) junto a un framework? Explica las implicaciones y el orden en que deberían cargarse los archivos CSS en el HTML.
* **5.2.** Investiga sobre la **especificidad de CSS**. ¿Qué es y cómo puede generar conflictos al intentar sobreescribir un estilo de un framework? ¿Qué regla de estilo es más específica: la de una clase del framework (ej. `.btn-primary`) o una regla que tú escribas en tu CSS (ej. `#mi-boton-especial`)?
* **5.3.** ¿Es técnicamente posible y/o recomendable usar Bootstrap, Tailwind CSS y una hoja de estilos propia en un mismo proyecto? Argumenta sobre los posibles conflictos (ej. reseteo de estilos, colisión de nombres de clases) y problemas de rendimiento que esto podría causar.

**[ESPACIO PARA TU RESPUESTA 5]**

5.1. Si es posible, sólo está en la especificidad de CSS y el orden de carga en del HTML.
Implicaciones:
1. Con Frameworks de componentes (Ej. Bootstrap) : El css puro se utiliza para sobreescribir los estilos de componentes o añadir una funcionalidad que no exxiste.
2. Con Frameworks de utilidades (Ej. Taildwind CSS) : El css puro se utiliza para  rellenar vacíos o crear nuevos componentes combinando utilidades.
Orden de carga:
1. Cargar el Framework
2. Cargar el CSS personalizado

5.2. La especificidad de CSS es el mecanismo que usan los navegadores para decidir que reglas de estilo se deben aplicar a un elemento.
Conflictos:
Selectores compuestos: Los frameworks a menudo utilizan selectores compuestos para asegurar que los estilos apliquen de forma robusta, esta combinación de selectores le da una puntación de especificidad más alta al estilo del framework.
Dificultad de sobreescritura: Cuando se va a cambiar el color de el botón con el simple selector, el navegador ve qie la puntación del selector del framework es mayor. Si la regla de estilo no es igual o más especifica, el estilo será ignorado.
La regla más especifica es: #mi-boton-especial

5.3. Si es posible pero no recomendable ya que causará serios problemas y conflictos.
1. Problemas de rendimiento y tamaño: 
Doble carga de base: Estamos obligando al usuario a descargar dos frameworks CSS muy grandes y complejos.
Sobrecarga de utilidades: Tailwind, en su versión de producción, elimina las utilidades no usadas. Sin embargo al tener Bootstrap cargado, se duplican muchas reglas.
2 Conflictos:
Colisión de nombres de clases: Los dos frameworks tienen clases de utilidad con nombres iguales.
Reseteo y base de estilos: Amnos aplican estilos para normalizar la apariencia en todos los navegadores, si ambos se cargan, las reglas del archivo que se cargue de ultimo van a sobreescribir las del primero.


### Pregunta 6: Comparación y Veredicto Final

* **6.1.** Crea una comparativa simple que resuma las diferencias clave entre Bootstrap, Tailwind CSS y una metodología como BEM para CSS puro. Considera al menos los siguientes criterios: **Curva de Aprendizaje**, **Nivel de Personalización**, **"Limpieza" del HTML** y **Velocidad de prototipado**.
* **6.2.** ¿En qué tipo de proyecto recomendarías usar **Bootstrap**? ¿En cuál **Tailwind CSS**? ¿Y en cuál optarías por **CSS Puro + BEM**? Justifica tu respuesta basándote en las fortalezas y debilidades de cada enfoque.

**[ESPACIO PARA TU RESPUESTA 6]**
6.1.
1. Bootstrap: Ofrece piezas de diseño listas para usar.
 * Curva de Aprendizaje: Es la más fácil para empezar, porque solo tienes que aplicar clases como btn o card.
 * Velocidad: Muy rápida, ya que copias y pegas componentes funcionales.
 * Personalización: Limitada. Si quieres un diseño único que no parezca "Bootstrap", tendrás que escribir mucho CSS para sobrescribir sus estilos.
 * Limpieza del HTML: Se usan pocas clases por elemento.
2. Tailwind CSS: Da muchas clases de utilidad para construir componentes propios directamente en el HTML.
 * Curva de Aprendizaje: Media-Alta. Requiere memorizar muchas clases pequeñas (p-4, bg-blue-600, flex).
 * Velocidad de Prototipado: Rápida una vez que conoces las utilidades, porque casi nunca sales del archivo HTML.
 * Personalización: Máxima. Tienes control absoluto sobre cada detalle, garantizando un diseño único.
 * Limpieza del HTML: El HTML se vuelve muy denso con muchas clases apiladas.
3. BEM: No es un framework, sino una metodología de nomenclatura para organizar el CSS.
 * Curva de Aprendizaje: Media. Requiere entender el sistema de nombres (bloque__elemento--modificador) además de saber escribir CSS puro.
 * Velocidad de Prototipado: Lenta. Primero debes escribir todo el CSS (la estructura) antes de maquetar.
 * Personalización: Máxima. Diseñas absolutamente todo.
 * Limpieza del HTML: Las clases son largas pero muy descriptivas de la estructura del componente.

6.2. 
Bootstraps: Para proyectos donde la velocidad de desarrollo y funcionalidad estandar son las máximas prioridades. Proyectos internos, prototipos rápidos o sitios web sencillos. La fortaleza es que ofrece componentes interactivos, con estilos predefinidos. La debilidad es que no es un diseño único.
Tailwind: Para proyectos qie requieren un diseño personalizado. Sitios web de marca, aplicaciones complejas. La fortaleza es el control y la posibilidad de crear sin escribir CSS, implementar diseños unicos sin especificidad. La debilidad es que produce un html grande y poco legible.
BEM: Para proyectos muy grandes, que durarán mucho tiempo o en el que van a trabajaer varios desarrolladores. La fortaleza es que pone en orden el CSS. La debilidad es que lleva tiempo clasificar este orden.
