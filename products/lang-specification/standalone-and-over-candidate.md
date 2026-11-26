# VSlices Standalone y VSlices Over — dirección candidata de investigación

**Estado:** candidate — visión de evolución, no contrato ni capacidad implementada.
**Procedencia:** conversación del 26 de noviembre de 2026 sobre independencia semántica, proyección y compilación.
**Pertenencia:** transversal candidata; alojada provisionalmente junto a Language Specification por su relación con VSIR. Las responsabilidades de Framework, Tooling y Ruleset permanecen diferenciadas; la pertenencia de un eventual compilador/runtime queda abierta.

## Intención

Que las garantías semánticas de una realización puedan determinar sus estrategias operacionales, en lugar de que las restricciones de un lenguaje o runtime determinen necesariamente cómo expresar su semántica. La independencia tecnológica no exige rechazar tecnologías existentes.

## Modalidades de realización

- **VSlices Standalone:** horizonte de ejecución autónoma de VSIR, con análisis, verificación, optimización y compilación propios. Explorar ejecución nativa y selección de estrategias de representación, memoria y concurrencia según garantías demostrables.
- **VSlices Over:** realizaciones sobre infraestructuras existentes. Distinguir proyección a lenguajes fuente (C#, Rust, Java) de compilación hacia runtimes (CLR, JVM, WebAssembly). Un backend directo a CIL no equivale a proyectar a C#. Ambas modalidades pueden coexistir y preservar las mismas obligaciones semánticas cuando los targets lo permitan.

No se exige un backend específico, ni se presupone equivalencia automática entre targets, ni se altera la vigencia de contratos VSIR previos.

## Hipótesis de investigación

Preservar información de alto nivel sobre tipos, invariantes, efectos, composición y dependencias podría habilitar optimizaciones que un compilador destino no puede inferir a partir de una proyección que perdió esa información. Investigar la selección de estrategias por realización o Feature, sin prescribir que Feature sea necesariamente la unidad física de análisis.

| Garantía demostrable | Estrategia candidata |
|---|---|
| Ausencia de escape y tamaño adecuado | Stack allocation |
| Ciclo de vida común delimitado | Region allocation |
| Propiedad única y liberación segura | Gestión determinista |
| Ausencia de alias observable | Reutilización/mutación in-place |
| Referencias acíclicas bajo condiciones suficientes | Reference counting |
| Garantías insuficientes | Estrategia conservadora, incluido GC cuando proceda |

Las garantías deben componerse en fronteras entre Features, efectos, concurrencia, excepciones y llamadas externas. Ninguna garantía aislada basta universalmente para elegir una estrategia. En CLR/JVM, los objetos administrados siguen sujetos al modelo del runtime; evitar asignaciones administradas no equivale a eliminar su GC. Standalone permitiría explorar estrategias alternativas sin esa obligación.

## IA y verificación

Una IA podría proponer garantías, pruebas o estrategias de optimización. Un verificador determinista, respecto de un modelo formal explícito, debe comprobar las obligaciones pertinentes antes de que el compilador materialice la transformación. Una propuesta inferencial no constituye por sí misma evidencia de seguridad o equivalencia. Si no se demuestra una optimización, conservar una realización válida o rechazarla explícitamente según el contrato.

## Evidencia necesaria

Formalizar semántica observable, equivalencia, ownership, lifetimes, aliasing y efectos; diseñar prototipos y pruebas de conservación semántica, seguridad de memoria y composición. Comparar con C# y Rust mediante cargas equivalentes, versiones/configuraciones explícitas, rendimiento, memoria, latencia y coste de compilación. Alcanzar o superar Rust en determinadas cargas es una hipótesis experimental, no un resultado ni una garantía universal. Investigar precedentes como análisis de escape, regiones, tipos lineales/afines y Perceus/FBIP (Koka), sin asumir que sus resultados se transfieren a VSIR.

## Formulaciones comunicacionales (no normativas)

> Why rewrite it in Rust when you can project it into Rust?

> Don't manage memory. Prove you don't need to.

> Don't optimize the implementation. Optimize the semantics.

El segundo eslogan expresa una aspiración futura: demostrar cuándo la gestión explícita por parte del autor o un recolector por trazado no son necesarios; no implica que la memoria deje de requerir gestión.

## Continuidad

- [Language Specification](README.md)
- [Principio de proyección fundamentada y autoridad de la Suite](../../README.md)
- [Semantic Determination — candidata](../../mechanisms/semantic-determination-candidate.md)

Promover esta dirección a definiciones o contratos únicamente tras examinar evidencia, pertenencia y obligaciones de conformidad. No sustituye la orientación vigente de la siguiente generación del lenguaje ni constituye una hoja de ruta comprometida.
