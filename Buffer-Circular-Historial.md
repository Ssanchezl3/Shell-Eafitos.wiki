# Buffer Circular – Historial de Comandos
El historial de Eafitos está implementado como un buffer circular (también llamado cola circular).

--------------------------------------------------
# ¿Qué es?

- Es un arreglo de tamaño fijo que se reutiliza de forma circular usando el operador módulo %.

- #define HISTORY_SIZE 10
-Internamente se maneja algo como:

- char *history[HISTORY_SIZE];
 - int history_index = 0;
--------------------------------------------------
# ¿Cómo funciona?
- Cada vez que se agrega un nuevo comando:
- history[history_index % HISTORY_SIZE] = nuevo_comando;
history_index++;
