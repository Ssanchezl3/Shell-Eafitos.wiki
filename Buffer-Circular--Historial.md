# Buffer Circular – Historial de Comandos
El historial de Eafitos está implementado como un buffer circular (también llamado cola circular).

--------------------------------------------------
# ¿Qué es?

- Es un arreglo de tamaño fijo [0,9] que se reutiliza de forma circular usando el operador módulo %.


-Internamente se maneja algo como:

<img width="350" height="96" alt="image" src="https://github.com/user-attachments/assets/883a7933-8611-4446-88a2-db734d29136d" />


--------------------------------------------------
# ¿Cómo funciona?
- Cada vez que se agrega un nuevo comando:
<img width="605" height="65" alt="image" src="https://github.com/user-attachments/assets/739fc3c1-065d-4b35-a59a-575065a93559" />

- El historial está implementado como un buffer circular donde history_index avanza usando el operador módulo %, permitiendo reutilizar el arreglo sin crecimiento dinámico. Cuando el buffer se llena, los comandos más antiguos son sobrescritos automáticamente.
