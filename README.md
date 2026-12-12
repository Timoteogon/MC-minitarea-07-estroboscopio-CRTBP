# Minitarea 7: el estroboscopio del CRTBP

Minitarea 7 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se construyen mapas de Poincaré (estroboscopio) del problema circular restringido de tres cuerpos (CRTBP) para seis órbitas, y se usan para distinguir órbitas periódicas, cuasi-periódicas y no periódicas. Cada mapa se arma con los cruces de la órbita por $y = 0$ (con $\dot{y} > 0$), graficando $x$ contra $\dot{x}$.

## Qué hace

1. Integra las ecuaciones de movimiento del CRTBP con `solve_ivp` (método Radau) y detecta los cruces con un evento.
2. Calcula seis órbitas: una DRO, la misma DRO perturbada, Lyapunov L1, Lyapunov L2, Lyapunov L1 perturbada y una órbita arbitraria.
3. Grafica para cada una la trayectoria en el plano $x$-$y$ y su mapa de Poincaré.

## Resultado

- La DRO y las Lyapunov L1 y L2 son periódicas (los cruces caen siempre en el mismo punto).
- Las perturbaciones pequeñas ($X_p = 0.005$) destruyen la periodicidad.
- La órbita arbitraria es cuasi-periódica (los cruces forman una curva cerrada).
- La Lyapunov L1 perturbada no se logró clasificar con los pocos cruces obtenidos.

## Contenido

| Archivo | Qué es |
|---|---|
| `El_estroboscopio_del_CRTBP.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel`. NumPy, SciPy y Matplotlib ya vienen en Colab.

## Fuentes

- [pymcel](https://pypi.org/project/pymcel/), la librería del curso.
- [JPL, Three-Body Periodic Orbits](https://ssd.jpl.nasa.gov/tools/periodic_orbits.html), para las condiciones iniciales de las órbitas y el valor de $\alpha$.
- Notebook de clase *PuntosEquilibrioLagrange*, base del notebook (prof. Zuluaga).

## Uso de IA

Se usó Claude (Anthropic) como asistente para el código de graficación. Los modelos exactos están en la nota del notebook.

## Licencia

MIT, © 2026 Mateo C. Gonzalez. Ver [`LICENSE`](LICENSE).
