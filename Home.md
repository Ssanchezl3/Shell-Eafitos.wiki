# EAFITos 🎓- Alter Ssanchez

**EAFITos** es un sistema operativo educativo diseñado para aprender los fundamentos de la programación de sistemas y la operación interna de una shell utilizando el lenguaje C.

## 🚀 Objetivos
- Entender la **gestión de procesos** y memoria.
- Aprender sobre **hilos (threads)** y concurrencia.
- Explorar el **sistema de archivos** y llamadas al sistema (syscalls).
- Implementar **estructuras de datos básicas** usadas en kernels.

## 🐚 La Shell de EAFITos
El sistema inicia con una interfaz de línea de comandos (Shell) básica que permite interactuar con el sistema.

### ¿Qué son los Argumentos (`args`)?
En una shell, cuando escribes un comando, a menudo necesitas enviarle información adicional. Esta información se divide en "argumentos".

Internamente en C, esto se maneja mediante un arreglo de cadenas (`char **args`):
- **`args[0]`**: Es siempre el nombre del comando (ej. `calc`).
- **`args[1]`, `args[2]`, etc**: Son los parámetros que le pasas al comando.

**Ejemplo en el comando `calc 10 + 5`:**
- `args[0]` -> `"calc"`
- `args[1]` -> `"10"`
- `args[2]` -> `"+"`
- `args[3]` -> `"5"`

### Comandos Disponibles

| Comando | Argumentos | Descripción | Ejemplo |
| :--- | :--- | :--- | :--- |
| `listar` | Ninguno | Muestra los archivos del directorio actual. | `listar` |
| `leer` | `<archivo>` | Muestra el contenido de un archivo de texto. | `leer README.md` |
| `tiempo` | Ninguno | Muestra la fecha y hora actual del sistema. | `tiempo` |
| `calc` | `<n1> <op> <n2>` | Realiza operaciones aritméticas (+, -, *, /). | `calc 10 * 2.5` |
| `ayuda` | Ninguno | Muestra la lista de comandos disponibles. | `ayuda` |
| `historial` | Ninguno | Muestra los últimos 10 comandos ejecutados. | `historial` |
| `limpiar` | Ninguno | Limpia la pantalla de la terminal. | `limpiar` |
| `salir` | Ninguno | Termina la sesión de EAFITos. | `salir` |




## 🛠️ Estructura del Proyecto



-  [Arquitectura del Sistema](Arquitectura-del-Sistema)
- [Estructura de Carpetas](Estructura-de-Carpetas)
- [Comandos Implementados](Comandos-Implementados)
- [Buffer Circular - Historial](Buffer-Circular-Historial)
- [Guía de Compilación](Guia-de-Compilacion)


## ⚡ Cómo compilar y ejecutar
1. **Compilar**: Ejecuta `make` en la terminal.
   ```bash
   make
   ```
2. **Ejecutar**: Inicia el sistema.
   ```bash
   cd Util/SistemaOperativo Asegura que el usuario ingrese al directorio correcto para correr.
   make clean
   make
   # O directamente:
   ./build/sistema_os
   ```

## 📚 Documentación