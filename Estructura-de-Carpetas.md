Eafitos cuenta con una estructura organizada y modular, separando responsabilidades en carpetas específicas para mantener claridad, escalabilidad y mantenimiento sencillo.


Util/
└── SistemaOperativo/
    ├── docs/
    ├── include/
    ├── scripts/
    ├── src/
    │   ├── commands/
    │   ├── core/
    │   └── utils/
    ├── tests/
    ├── Makefile
    ├── README.md
    └── ...
--------------------------
docs/

Contiene documentación técnica adicional del proyecto, diagramas, especificaciones o información complementaria.
--------------------------
include/

Archivos .h (headers) del proyecto.
Aquí se definen:

Prototipos de funciones

Estructuras

Definiciones globales

Macros

Esto permite separar interfaz de implementación.
--------------------------
scripts/

Scripts auxiliares utilizados para automatización, compilación o pruebas.
--------------------------
src/

Contiene el código fuente principal del sistema.
--------------------------
commands/

Aquí se implementan los comandos de la shell (por ejemplo: limpiar, exit, etc.).

Cada comando puede estar separado en su propio archivo para mantener modularidad.
--------------------------
core/

Contiene el núcleo del sistema:

main.c → Punto de entrada del programa.

parser.c → Procesamiento y análisis de los comandos ingresados.

shell_loop.c → Bucle principal de ejecución de la shell.

Aquí está la lógica central del funcionamiento.
--------------------------
utils/

Funciones auxiliares reutilizables:

error_handler.c → Manejo de errores.

helpers.c → Funciones de apoyo generales.

history.c → Gestión del historial de comandos.

memory_manager.c → Manejo de memoria dinámica.

Se separa para evitar duplicación de código.
--------------------------
tests/

Pruebas unitarias y validaciones del sistema.

