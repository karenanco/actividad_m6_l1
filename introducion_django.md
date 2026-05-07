# 1. ¿Qué es Django?
* ¿Qué tipo de framework es Django?:
    Es un framework de desarrollo web de alto nivel y de código abierto, escrito en Python. Se basa en una arquitectura de "baterías incluidas", lo que significa que ofrece la mayoría de las herramientas necesarias para el desarrollo listas para usar.

* ¿Qué tipo de aplicaciones permite construir?
    Permite construir prácticamente cualquier tipo de aplicación web, desde sitios sencillos como blogs o sistemas de noticias, hasta plataformas de alta complejidad y tráfico como redes sociales, e-commerce, sistemas de gestión científica y APIs robustas.

* Ventajas de usar Django sobre Python puro:
    1. Velocidad de desarrollo: Proporciona una estructura predefinida que evita escribir código desde cero para tareas comunes (como el manejo de formularios o sesiones).

    2. Seguridad integrada: Protege por defecto contra ataques comunes como la inyección SQL, el cross-site scripting (XSS) y el cross-site request forgery (CSRF).

    3. Panel de administración: Genera automáticamente una interfaz de administración profesional para gestionar los datos de la aplicación sin escribir código adicional.

# 2. Entornos virtuales en Python
* ¿Qué es y para qué sirve?
    Un entorno virtual es un directorio aislado que contiene su propia instalación de Python y sus propias librerías. Sirve para separar las dependencias de distintos proyectos en una misma máquina, evitando conflictos entre versiones.

* Ventajas para un proyecto Django:
    1. Permite tener un proyecto en Django 3.2 y otro en Django 5.0 simultáneamente sin interferencias.

    2. Garantiza que el entorno de desarrollo sea idéntico al de producción.

    3. Facilita el control de versiones al generar un archivo requirements.txt limpio.

* Explicación del comando python -m venv env:
    Este comando ejecuta el módulo de entorno virtual de Python (-m venv) para crear una carpeta llamada env. Dentro de esa carpeta se copia el ejecutable de Python y se crean los scripts necesarios para activar un entorno de trabajo totalmente independiente del sistema global.

# 3. Estructura y diseño de Django
* Patrón MVC y su aplicación en Django (MTV):
    Django utiliza el patrón MTV (Model-Template-View). Es una adaptación del MVC tradicional donde Django mismo se encarga de la parte del "Controlador" (el sistema que decide qué enviar según la URL), dejando al desarrollador enfocarse en la lógica y la presentación.

| Concepto tradicional (MVC)  | Nombre en Django (MTV) | Funcion                            |
| ----------------------------| -----------------------|------------------------------------|
| Model                       | Model                  | Define la estructura de los datos 
                                                         y reglas de la base de datos.       |
| View                        | Template               | Define cómo se ´presentan los datos 
                                                         al   usuario.                       |
| Controller                  | View                   | Contiene la lógica de negocio; 
                                                         interactúa con el modelo y elige Template.                           |

* Enrutador de Django:
    Es el sistema basado en el archivo urls.py. Su papel es actuar como un mapa de navegación; recibe la petición del usuario (la URL escrita), la analiza y la redirige a la "View" correspondiente para que procese la solicitud.

# 4. Principios del desarrollo con Django
* Principio DRY ("Don't Repeat Yourself"):
    Significa que cada pieza de conocimiento debe tener una representación única y autoritaria dentro de un sistema. Django lo aplica mediante la reutilización de código, como la herencia de plantillas o el uso de Mixins, evitando que el programador tenga que escribir lo mismo en varios lugares.

* Estructura flexible y minimalista:
    Se refiere a que, aunque Django ofrece muchas herramientas, permite organizar el proyecto en aplicaciones (apps) independientes. Cada app se enfoca en una tarea específica (ej: gestión de usuarios, blog, carrito), lo que permite que el proyecto crezca de forma ordenada y modular.

* Templates en Django:
    Son archivos de texto (normalmente HTML) que definen la capa de presentación. Cumplen el rol de separar el diseño de la lógica de programación, permitiendo insertar datos dinámicos mediante un lenguaje de etiquetas propio de Django para que el servidor genere el documento final que ve el usuario.
