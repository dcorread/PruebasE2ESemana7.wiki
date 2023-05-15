# Kraken
Durante la ejecución de los escenarios de prueba para la aplicación Ghost utilizando Kraken, se pudo comprobar que todos los casos mencionados funcionaron correctamente, lo que permitió garantizar la calidad y estabilidad de la aplicación. Sin embargo, durante el proceso de configuración y ejecución de las pruebas con Kraken, se encontraron algunos problemas que requirieron atención. 

Uno de los problemas que se encontró fue la instalación de Kraken, la cual puede ser un poco compleja si no se tiene experiencia previa en la automatización de pruebas. Además, al acceder a ciertos elementos del DOM de la aplicación, se encontraron algunos obstáculos que dificultaron la ejecución de los casos de prueba. Para solucionar estos problemas, se utilizó el patrón Given-When-Then, que permite estructurar los casos de prueba de manera clara y concisa.

Además, se pudo observar que algunos elementos de la aplicación necesitaban tiempos adicionales para renderizarse en el DOM antes de poder ser seleccionados y manipulados por Kraken. Este problema se resolvió ajustando los tiempos de espera en los casos de prueba correspondientes. A pesar de estos desafíos, Kraken demostró ser una herramienta de automatización de pruebas eficiente y efectiva para la aplicación Ghost, permitiendo la ejecución de casos de prueba en diferentes navegadores y plataformas de forma automática y sin problemas significativos.

La elección de Kraken para la automatización de pruebas en la aplicación Ghost se basó en su capacidad para ejecutar pruebas simultáneamente en varios navegadores y plataformas, así como en su sintaxis clara y sencilla para escribir pruebas utilizando el patrón Given-When-Then. Esto permitió un enfoque estructurado en la creación de los casos de prueba y una mayor facilidad en la identificación y solución de problemas durante la ejecución de las pruebas.

# Playwright
Al utilizar Playwright para ejecutar los escenarios de prueba, encontramos ciertos desafíos. Al principio, lo más difícil fue definir una estructura que siguiera el patrón de PageModel. Sin embargo, una vez que se estableció una estructura sólida, el proceso de creación de los tests fue más fluido.

Uno de los problemas que encontramos fue que algunos tests dependían de otros, lo que generaba errores si no se habían ejecutado previamente. Por ejemplo, al crear tests para la creación y edición de posts, si el test para la creación de un post no se había ejecutado previamente, se generaba un error al intentar editar el post recién creado. Para solucionar esto, se tuvo que modificar los tests para que siempre se creara un post antes de cada escenario.

Otro desafío fue que la librería no proporciona una manera fácil de acceder a las respuestas http, lo que dificultaba la verificación de la respuesta de una petición. Además, encontramos casos en los que la definición del selector era correcta pero no se ejecutaba, lo que requería la revisión y modificación del selector. Todo esto consumió tiempo y esfuerzo adicional.
A pesar de estos desafíos, Playwright demostró ser una herramienta poderosa y útil para la automatización de pruebas. Todos los escenarios de prueba fueron ejecutados correctamente y la librería nos permitió interactuar con la aplicación de manera eficiente. En general, consideramos que Playwright es una buena opción para la automatización de pruebas E2E utilizando el patrón Page Model.


# Regresión Visual

## Cambios Detectados

- POST – publicar post se agregó una nueva ventana de confirmación
- STAFF – se eliminó el slug por miembro de la plataforma
- PAGE – Al momento de cambiar el nombre de una página web se agregó una nueva ruta.
- SETTINGS – Para acceder a los settings se agregó un paso más.
- HOME – Cambio de ruta inicial, después de inicio de sesión.
