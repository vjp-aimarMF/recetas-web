
# Gestión de una web de recetas

Práctica de control de versiones con Git y GitHub.

## 1. Inicio del proyecto

- Creamos la carpeta `recetas-web`.
- Inicializamos el repositorio Git utilizando la rama `main`.
- Creamos los archivos `index.txt` y `estilos.txt`.
- Añadimos la receta inicial de tarta de manzana y los colores blanco y verde.
- Realizamos el commit inicial.
- Conectamos el repositorio local con GitHub y subimos `main`.

## 2. Ramas y trabajo paralelo

Creamos dos ramas para trabajar de forma independiente.

### version-vegana

- Creamos la rama `version-vegana`.
- Añadimos mantequilla a los ingredientes iniciales y la sustituimos por aceite de coco.
- Añadimos el texto "Versión vegana adaptada".
- Guardamos los cambios mediante commits.

### mejora-estilos

- Creamos la rama `mejora-estilos` desde `main`.
- Añadimos "Fondo: crema claro" al archivo `estilos.txt`.
- Realizamos el commit correspondiente.

## 3. Mezclando trabajo

- Volvemos a `main`.
- Fusionamos la rama `mejora-estilos` mediante `git merge`.
- Comprobamos que la fusión se realiza sin conflictos.
- Subimos la rama `main` actualizada a GitHub.

## 4. Resolución de conflictos

- Añadimos "⭐ Receta destacada del mes ⭐" al inicio de `index.txt` en `main`.
- Añadimos mantequilla a los ingredientes de `main` para provocar el conflicto.
- Corregimos los ingredientes de `version-vegana` para utilizar aceite de coco.
- Intentamos fusionar `version-vegana` con `main`.
- Resolvemos manualmente el conflicto en `index.txt`.
- Conservamos la receta destacada, el aceite de coco y el texto de la versión vegana.
- Eliminamos los marcadores de conflicto y realizamos el commit de resolución.

## 5. Bifurcación experimental

- Creamos la rama `experimental` desde `main`.
- Añadimos una nota sobre un futuro vídeo del horneado a `index.txt`.
- Realizamos un primer commit.
- Añadimos una nota sobre un banner pendiente a `estilos.txt`.
- Realizamos un segundo commit.
- Volvemos a `main` sin fusionar la rama experimental.

Los cambios experimentales se mantienen únicamente en su propia rama.

## 6. Cierre

- Comprobamos que `main` contiene todos los cambios consolidados.
- Verificamos que los cambios experimentales no se han incorporado.
- Actualizamos el README para documentar el desarrollo de la práctica.
- Realizamos el push final de `main` al repositorio remoto.
