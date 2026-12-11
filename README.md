# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    README.md                                          :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: blromero <blromero@student.42.com>         +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2026/05/08 18:57:13 by blromero          #+#    #+#              #
#    Updated: 2026/05/08 19:49:10 by blromero         ###   ########.fr        #
#                                                                              #
# **************************************************************************** #
*Este proyecto ha sido creado como parte del currículo de 42 por Blromero*

# **'Descripción'**
Este proyecto llamado ***Libft*** contiene diversas funciones propias de la Librería Estándar de C, pero con una creación personal, aunque con la misma funcionalidad.
Como objetivo principal, tiene profundizar en la comprensión, entendimiento y gestión tanto de diversos tipos de variables de C, cómo en la gestión de memoria, comportamiento de punteros y uso de listas enlazadas.

Contiene una gran variedad de funciones básicas en C y funciones extra sobre el uso de listas enlazadas.
Además para la compilación contiene un Makefile y una librería "libft.h" que agrupa todas las funciones realizadas en el proyecto para poder hacer uso entre ellas.

# **'Instrucciones'**

*Compilación y Ejecución*
Para la compilación de las funciones se utiliza un `Makefile` con las reglas estándar exigidas: `all`, `clean`, `fclean`, `re` y `bonus`.

Para la compilación de funciones básicas en C:
`make`

Para limpieza de estas funciones:
`make clean` o  `make fclean`

Para la compilación de funciones bonus o listas enlazadas:
`make bonus`

*Instalación*
Tan solo debes descargar o clonar este repositorio y compilarlo en tu entorno local.

# **'Estructura del proyecto'**

Todos los archivos siguen el formato `ft_<nombre>.c` y contienen una única función pública.
Según lo que trabajan, se pueden agrupar en tres bloques:

## 1. Gestión de variables (caracteres, cadenas y números)
Funciones que trabajan con tipos básicos de C (`char`, `int`, `size_t`, `char *`) **sin reservar memoria nueva**.
Recorren, comparan, convierten o escriben datos que ya existen.

| Tipo | Archivos | Qué trabajan |
|------|----------|--------------|
| Clasificación de caracteres | `ft_isalpha.c`, `ft_isdigit.c`, `ft_isalnum.c`, `ft_isascii.c`, `ft_isprint.c` | Comprobar a qué grupo pertenece un `char` según la tabla ASCII |
| Conversión de caracteres | `ft_toupper.c`, `ft_tolower.c` | Pasar de minúscula a mayúscula y al revés |
| Lectura y búsqueda en cadenas | `ft_strlen.c`, `ft_strchr.c`, `ft_strrchr.c`, `ft_strncmp.c`, `ft_strnstr.c` | Recorrer una cadena con punteros hasta el `'\0'` |
| Copia y concatenación segura | `ft_strlcpy.c`, `ft_strlcat.c` | Copiar en un buffer que ya existe, respetando su tamaño |
| Conversión de tipos | `ft_atoi.c` | Pasar de `char *` a `int` (signos, espacios, desbordamiento) |
| Iteración sobre cadenas | `ft_striteri.c` | Aplicar una función (puntero a función) a cada carácter |
| Escritura en file descriptors | `ft_putchar_fd.c`, `ft_putstr_fd.c`, `ft_putendl_fd.c`, `ft_putnbr_fd.c` | Escribir con `write` en cualquier `fd` |

## 2. Gestión de memoria
Funciones que trabajan **byte a byte** con `void *` o que **reservan memoria dinámica** con `malloc`.
Aquí es clave controlar quién libera la memoria y qué pasa si `malloc` falla.

| Tipo | Archivos | Qué trabajan |
|------|----------|--------------|
| Manipulación de bloques de memoria | `ft_memset.c`, `ft_bzero.c`, `ft_memcpy.c`, `ft_memmove.c` | Rellenar o copiar bytes (`ft_memmove` gestiona zonas solapadas) |
| Búsqueda y comparación en memoria | `ft_memchr.c`, `ft_memcmp.c` | Recorrer memoria como `unsigned char *` |
| Reserva de memoria | `ft_calloc.c` | `malloc` + inicializar a cero, controlando el desbordamiento de `count * size` |
| Nuevas cadenas en memoria dinámica | `ft_strdup.c`, `ft_substr.c`, `ft_strjoin.c`, `ft_strtrim.c`, `ft_strmapi.c`, `ft_itoa.c` | Devuelven una cadena nueva que el usuario debe liberar |
| Reserva de arrays de cadenas | `ft_split.c` | Devuelve un `char **`; si algo falla, libera todo lo reservado hasta ese momento |

**Funciones auxiliares `static`:** algunos archivos (`ft_split.c`, `ft_itoa.c`, `ft_strtrim.c`) usan funciones `static`, visibles solo dentro de su propio archivo. Así se divide la lógica en partes pequeñas sin añadirlas a la librería pública.

## 3. Gestión de estructuras (listas enlazadas) — *bonus*
Funciones que trabajan con la estructura `t_list` definida en `libft.h`:

```c
typedef struct a_list
{
	void			*content;
	struct a_list	*next;
}			t_list;
```

Cada nodo guarda un puntero genérico (`void *`) a su contenido y un puntero al siguiente nodo.

| Tipo | Archivos | Qué trabajan |
|------|----------|--------------|
| Creación de nodos | `ft_lstnew.c` | Reservar un nodo nuevo con `malloc` |
| Inserción | `ft_lstadd_front.c`, `ft_lstadd_back.c` | Enlazar un nodo al principio o al final (puntero doble `t_list **`) |
| Recorrido y consulta | `ft_lstsize.c`, `ft_lstlast.c` | Avanzar por `next` hasta llegar a `NULL` |
| Liberación | `ft_lstdelone.c`, `ft_lstclear.c` | Liberar el contenido con una función `del` y después el nodo |
| Iteración y transformación | `ft_lstiter.c`, `ft_lstmap.c` | Aplicar una función a cada nodo; `ft_lstmap` crea una lista nueva y la limpia si algo falla |

## Otros archivos
* **`libft.h`**: cabecera con los prototipos de todas las funciones, la estructura `t_list` y los `#include` necesarios (`stddef.h`, `stdlib.h`, `unistd.h`).
* **`Makefile`**: compila todo en la librería estática `libft.a`.

## Recursos
*   **Manual de C (man):** Utilizado para entender el comportamiento real y los casos borde de las funciones originales.
*   **IA:** Usada como apoyo para la corrección de algoritmos, resolución de dudas específicas y estructura del `Makefile`.
*   **Francinette:** Utilizado como tester final para asegurar que cada método cumple con precisión todas las pruebas de evaluación.
