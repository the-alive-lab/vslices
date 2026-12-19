# Organización secuencial

Descubrir relaciones entre Features mediante precondiciones y postcondiciones; validar también secuencias explícitas contra esas condiciones. Examinar precedencias, alternativas, convergencias, independencia e invalidaciones. Una condición puede provenir de trabajo externo o de una Feature no inmediatamente anterior. No inventar funcionalidades para llenar vacíos; investigar su origen. Las condiciones se nombran como conceptos y se declaran en las Features, sin exigir nodos independientes.

## Herramienta auxiliar candidata

Representación JSON con condiciones proposicionales y Features con `requires`, `ensures`, `invalidates`. Dado un conjunto inicial S, comprobar requires como subconjunto de S y actualizar S eliminando invalidates y agregando ensures. Examinar condiciones externas y objetivos explícitos. Operaciones propuestas: validate (integridad), verify (secuencia), discover (búsqueda acotada hacia objetivos), analyze (dependencias y discontinuidades). Python estándar y resultados JSON son propuestas de realización. No implementado ni verificado; no es contrato normativo ni prueba de corrección del negocio. Identidad de entidades, cuantificadores y efectos condicionales quedan abiertos.

Claridad esperada: explicar relaciones y discontinuidades bajo supuestos explícitos, sin imponer orquestadores.

[Volver a la guía](README.md). Acuerdos Hernán y Limen, 2026-12-19; orientación candidata pendiente de evaluación en casos reales.
