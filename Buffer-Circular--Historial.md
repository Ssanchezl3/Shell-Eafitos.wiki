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

- History_index avanza usando el operador módulo %, permitiendo reutilizar el arreglo sin crecimiento dinámico. Cuando el buffer se llena, los comandos más antiguos son sobrescritos automáticamente.
--------------------------------------------------


-Un buffer es un espacio de memoria temporal que se utiliza para almacenar datos mientras se procesan o se transfieren de un lugar a otro.

- En otras palabras:

- Es una zona intermedia donde se guardan datos momentáneamente. Una caja por decir o contenedor.
-----------------------------------------------
# Como Nos Aseguramos Que Sea 10?
<img width="263" height="38" alt="image" src="https://github.com/user-attachments/assets/1a81efc5-0f0d-4e33-b16d-cbb2094c0097" />
-----------------------------------------------------------------------------------------------------


# El loop
- Con un simple if
<img width="564" height="113" alt="image" src="https://github.com/user-attachments/assets/7990ad29-5460-43db-a2b3-5c08c72357f4" />
