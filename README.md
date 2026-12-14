# Recetas acordes al gasto energético

Proyecto del curso INF3862 Plataformas Big Data para Data Science, Magíster en Inteligencia Artificial, Pontificia Universidad Católica de Chile.

Autores: Julynho Merlin Toledo Ríos y Armando Arredondo Valle.

## Caso de uso

Una aplicación de recetas construida sobre el catálogo de Food.com integra relojes inteligentes y empieza a recibir la actividad física de sus usuarios. Este proyecto diseña la plataforma de datos necesaria para que la app proponga cada día recetas cuyo aporte de calorías y proteína sea acorde con el gasto energético de cada persona. Para eso combina las mediciones, sesiones, vinculaciones y comidas que llegan desde el reloj y la app con el catálogo de recetas, y se apoya en una estimación del gasto calórico del día siguiente por usuario.

## Entregables

| Entrega | Contenido | Ubicación | Estado |
|---|---|---|---|
| E1: Diseño de datos | Objetivo, fuentes, modelo operacional y analítico, consultas y arquitectura inicial | [entregas/E1/informe.pdf](entregas/E1/informe.pdf) y [anexos](entregas/E1/anexos/) | Entregada |
| E2: Ingesta y procesamiento | Pipeline mínimo sobre datos reales, calidad, formatos y análisis de escala | [entregas/E2/informe.pdf](entregas/E2/informe.pdf), [notebook](entregas/E2/src/pipeline.ipynb) y [anexos](entregas/E2/anexos/) | Entregada |
| E3: Datos para ML y arquitectura final | Dataset de modelamiento, arquitectura con plataformas concretas y operación | [entregas/E3/informe.pdf](entregas/E3/informe.pdf), [notebook](entregas/E3/src/pipeline.ipynb) y [anexos](entregas/E3/anexos/) | Entregada |

El registro de decisiones del proyecto está en [decisiones.md](decisiones.md) y se actualiza en cada entrega.

## Estructura del repositorio

```
README.md
decisiones.md            registro de decisiones y sus cambios
pyproject.toml           versión de Python y dependencias del proyecto
uv.lock                  versiones exactas para reproducir el entorno
datos/
  README.md              cómo obtener y ubicar los datos (no se versionan)
entregas/
  E1/
    informe.pdf          informe de la entrega, con sus anexos
    anexos/              diagramas y consultas en archivos separados
  E2/
    informe.pdf          informe de la entrega
    src/
      pipeline.ipynb     notebook del pipeline, con las salidas de la última ejecución
    anexos/
      resultados.json    cifras de la corrida que cita el informe
      dag_pipeline.svg   diagrama del DAG de la corrida diaria
  E3/
    informe.pdf          informe final
    src/
      pipeline.ipynb     notebook de la E2 más la tabla de modelamiento y el modelo base
    anexos/
      resultados.json            cifras de la ejecución que cita el informe
      manifiesto_dataset.json    versión de la tabla de modelamiento
      arquitectura_final.svg     diagrama de la arquitectura final
```

## Datos

Los datos no forman parte del repositorio. Las instrucciones para descargarlos desde Canvas y dejarlos en la ubicación que espera el proyecto están en [datos/README.md](datos/README.md).

## Cómo reproducir el trabajo

La Entrega 1 es de diseño, así que no tiene código que ejecutar. En la Entrega 2 implementamos el pipeline en un notebook, y en la Entrega 3 seguimos trabajando sobre ese mismo notebook. La versión final está en `entregas/E3/src/pipeline.ipynb` y contiene todo el pipeline de la E2 más la tabla de modelamiento y el modelo base, de modo que basta con ejecutar ese para reproducir el proyecto completo. El notebook de la E2 lo dejamos en `entregas/E2/src/` tal como lo entregamos. Los dos usan Python 3.12 y las dependencias que dejamos fijadas en `pyproject.toml` y `uv.lock`. Para reproducirlos hay que seguir estos pasos:

1. Dejar los datos en la carpeta `datos/`, como explicamos en [datos/README.md](datos/README.md).
2. Preparar el entorno desde la raíz del repositorio:

   ```
   uv sync
   ```

3. Ejecutar el notebook completo:

   ```
   uv run jupyter nbconvert --to notebook --execute --inplace entregas/E3/src/pipeline.ipynb
   ```

   Para ejecutar el de la E2 se usa el mismo comando con `entregas/E2/src/pipeline.ipynb`. Si se prefiere, también se pueden abrir con `uv run jupyter lab` y ejecutar las celdas en orden.

Al ejecutarse, el notebook crea las carpetas `datos/silver/` y `datos/gold/` con los datos limpios, las tablas de análisis y la tabla de modelamiento. Esas carpetas no se versionan, porque se vuelven a generar en cada ejecución. También guarda en la carpeta `anexos/` de cada entrega las cifras que citamos en el informe y, en la E3, el manifiesto con la versión del dataset. En nuestra computadora tarda menos de un minuto. Los tiempos cambian un poco entre una ejecución y otra, así que algunos números de rendimiento pueden diferir levemente de los del informe de la E2. La tabla de modelamiento y los resultados del modelo, en cambio, deben salir idénticos. El notebook lo comprueba al final, comparando la huella del contenido con la del manifiesto que está guardado en el repositorio.
