# System Realizations — realizaciones de sistema

**Estado:** ámbito conceptual candidato de Domain Modeling.

**System Realizations** comprende la **elaboración de cómo uno o varios sistemas y sus participantes pueden realizar el trabajo conocido o por descubrir** mediante [Work Semantics](work-semantics.md).

**Durante esta elaboración** se descubren y expresan conceptos, comportamientos, restricciones y capacidades; no forman una tercera rama paralela del mecanismo. Pueden emplearse **Spaces, Points, Features y Capabilities**, cuya definición y autoridad pertenecen a [VSlices Framework](../../../products/framework/README.md).

Durante el modelado, VSlices proporciona por defecto las burbujas de clasificación **Space, Feature y Capability**; su uso, ampliación y límites están orientados por la [guía de descubrimiento](../usage-guide/system-realizations/02-descubrir-conceptos.md) y la definición de [burbujas de clasificación](burbujas-de-clasificacion.md). Estas burbujas clasifican conceptos, no definen capas arquitectónicas.

Durante el modelado, [Coherencia](coherencia.md) y [Cohesión](cohesion.md) pueden examinarse como **propiedades del modelo** al nombrar conceptos y formar agrupaciones candidatas. [Acoplamiento](acoplamiento.md) examina dependencias y consecuencias de separar, unir o mantener responsabilidades.

La descomposición candidata distingue [System Process](system-process.md), [System Action](system-action.md) y [System Step](system-step.md), sin exigir correspondencias uno a uno, fronteras de despliegue ni automatización de transformaciones.

La realización aporta evidencia que puede revisar Work Semantics; no obtiene por ello autoridad automática sobre el significado organizacional.

La exploración puede comenzar desde una intención de sistema sin Work Semantics previamente modelada. Preservar condiciones que atraviesan el alcance de la realización.
