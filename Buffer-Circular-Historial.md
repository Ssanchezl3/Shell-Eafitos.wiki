# Buffer Circular – Historial de Comandos
El historial de Eafitos está implementado como un buffer circular (también llamado cola circular).

--------------------------------------------------
# ¿Qué es?

- Es un arreglo de tamaño fijo que se reutiliza de forma circular usando el operador módulo %.


-Internamente se maneja algo como:

<img width="350" height="96" alt="image" src="https://github.com/user-attachments/assets/883a7933-8611-4446-88a2-db734d29136d" />


--------------------------------------------------
# ¿Cómo funciona?
- Cada vez que se agrega un nuevo comando:
- history[history_index % HISTORY_SIZE] = nuevo_comando;
history_index++;
