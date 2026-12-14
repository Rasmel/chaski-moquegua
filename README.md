# Chaski Moquegua Tour

Sitio web estático de turismo para presentar destinos, eventos y opciones de reserva en Moquegua. Este proyecto se realizó en equipo junto a otra persona como trabajo académico de diseño web.

> **Atribución:** Mi contribución individual se limitó exclusivamente al desarrollo de `contacto.html`, `reservas.html`, `eventos.html`, `Formulario_de_Reserva.html` y `Reserva_Completada.html`. El resto del proyecto fue desarrollado en equipo.

## Características principales

- Página de inicio con destinos turísticos, servicios e información del proyecto.
- Páginas informativas de destinos: Carumas, Ilo, Moquegua y Torata.
- Sección de eventos turísticos y página de contacto.
- Formulario de reserva de demostración con validación básica del navegador.
- Pantalla de confirmación que muestra los datos de la reserva y permite imprimir una boleta.
- Diseño con hojas de estilo CSS e imágenes locales.

**Importante:** es una demostración académica de frontend. Los datos del formulario se guardan en `localStorage` del navegador; no se envían a un servidor ni se procesa una reserva o un correo electrónico real.

## Stack tecnológico

- **HTML5** para la estructura de las páginas.
- **CSS3** para la presentación y los estilos.
- **JavaScript** del navegador para el flujo de reserva y el almacenamiento local.

No se utilizan frameworks ni dependencias de Node.js.

## Requisitos previos

- No es necesario instalar dependencias para ver el sitio.
- **Opcional:** Python 3 para iniciar un servidor web local desde la terminal. También se puede utilizar una extensión como Live Server en Visual Studio Code.

## Instalación y puesta en marcha

1. Clona el repositorio o descarga sus archivos desde GitHub.
2. Abre una terminal en la carpeta del proyecto.
3. Para servir el sitio localmente, ejecuta:

   ```powershell
   py -m http.server 8000
   ```

   Si el comando `py` no está disponible, prueba `python -m http.server 8000`. Este servidor solo entrega los archivos estáticos; no instala ni ejecuta un backend.

4. Abre [http://localhost:8000](http://localhost:8000) en el navegador.
5. Para detener el servidor, vuelve a la terminal y presiona `Ctrl+C`.

También puedes abrir `index.html` directamente en el navegador. El servidor local es recomendable para probar el flujo de reserva de forma consistente.

## Verificación rápida

1. Desde la página de inicio, navega por **Eventos**, **Reservas** y **Contacto**.
2. En **Reservas**, pulsa **RESERVA AQUÍ**.
3. Completa los campos obligatorios del formulario y continúa.
4. En la confirmación, pulsa **MOSTRAR BOLETA** para revisar los datos; prueba **IMPRIMIR** si lo deseas.

La información de prueba queda en el almacenamiento local del navegador y puede permanecer allí después de cerrar la pestaña. No uses datos personales reales.

## Estructura del proyecto

```text
.
├── index.html
├── contacto.html
├── eventos.html
├── reservas.html
├── Formulario_de_Reserva.html
├── Reserva_Completada.html
├── carumas.html
├── ilo.html
├── moquegua.html
├── torata.html
├── css/
│   ├── contacto.css
│   ├── eventos.css
│   ├── index.css
│   └── reservas.css
└── img/
    └── imágenes utilizadas por las páginas
```

## Contexto académico

Proyecto colaborativo desarrollado como trabajo académico de diseño web. La atribución individual indicada arriba describe únicamente las páginas realizadas por mí y no atribuye el desarrollo completo del sitio a una sola persona.
