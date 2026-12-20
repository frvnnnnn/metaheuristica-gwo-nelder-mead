# Metaheurística híbrida Grey Wolf Optimizer + Nelder-Mead

Implementación en Python de un algoritmo híbrido que combina la búsqueda global del **Grey Wolf Optimizer (GWO)** con el refinamiento local de **Nelder-Mead**, y su evaluación experimental frente a otros métodos.

> Proyecto final de ramo (PUCV, 2026), en equipo.

## Idea

GWO explora bien el espacio de búsqueda, pero puede refinar con lentitud cerca de un óptimo. La hipótesis fue que aplicar Nelder-Mead cada *k* iteraciones sobre la mejor solución (el lobo alfa) aceleraría la convergencia final.

## Implementación

- Clase `GWONelderMead` con control de límites y **presupuesto de evaluaciones compartido**: las evaluaciones que gasta Nelder-Mead se descuentan del mismo presupuesto que usa la manada, para que la comparación sea justa.
- 10 pruebas unitarias (`unittest`) para límites, reproducibilidad y presupuesto.

## Diseño experimental

- **7 funciones de prueba** en 10 dimensiones: Sphere, Shifted Sphere, Rosenbrock, Rastrigin, Shifted Rastrigin, Ackley y Griewank.
- **4 algoritmos:** GWO puro, GWO + Nelder-Mead, Nelder-Mead multi-start y Differential Evolution (SciPy).
- **2.000 evaluaciones** por corrida y **30 corridas** por combinación, con semillas fijas.
- **Test de Wilcoxon** (α = 0,05) entre el híbrido y GWO puro, y un estudio de ablación de los parámetros de Nelder-Mead.

## Resultados

| Algoritmo | Ranking promedio (menor es mejor) |
|---|---|
| GWO puro | 1,43 |
| **GWO + Nelder-Mead** | **1,86** |
| Differential Evolution | 2,71 |
| Nelder-Mead multi-start | 4,00 |

- El híbrido supera con claridad a Differential Evolution y a Nelder-Mead multi-start.
- **Frente a GWO puro no hubo mejora:** GWO puro ganó con significancia estadística en Sphere, Rastrigin y Ackley, y en las otras cuatro funciones no hubo diferencia significativa.
- Conclusión: con un presupuesto fijo de evaluaciones, lo que Nelder-Mead consume no se compensa con mejor refinamiento. Es un resultado negativo, pero medido con rigor.

![Curvas de convergencia](figuras/curvas_convergencia.png)

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook gwo_nelder_mead.ipynb
```

## Referencias

- Mirjalili, S., Mirjalili, S. M., & Lewis, A. (2014). Grey Wolf Optimizer. *Advances in Engineering Software*, 69, 46–61.
- Nelder, J. A., & Mead, R. (1965). A simplex method for function minimization. *The Computer Journal*, 7(4), 308–313.

**Tecnologías:** Python · NumPy · SciPy · pandas · Matplotlib · unittest · test de Wilcoxon
