# Guía de modelado de [Work Semantics](../../concepts/work-semantics.md)

**Estado:** guía de uso candidata — 2026-11-10; primeros cinco pasos elaborados; sistematización posterior pendiente.  
**Mecanismo propietario de la orientación:** [Domain Modeling](../../README.md).  
**Alcance:** comprender cómo una organización reconoce, organiza y coordina su trabajo, sin exigir que preceda a System Realizations. No es un estándar universal de diagramas ni un contrato de Framework.

## Propósito

Orientar el inicio de Domain Modeling mediante **[Work Semantics](../../concepts/work-semantics.md)**, sin confundir procesos con estados del software, [actores](../../concepts/actor.md) con cuentas o [perfiles](../../concepts/profile.md) con permisos.

El primer movimiento no es diseñar funcionalidades de sistema: es **reconocer quiénes participan en el trabajo, qué procesos semánticos reconoce la organización y qué [perfiles](../../concepts/profile.md) realizan sus acciones**.

## Recorrido inicial de modelado

### 1. Reconocer [actores](../../concepts/actor.md)

[Guía detallada: reconocer actores](01-reconocer-actores.md). Identificar quiénes participan y desde qué posición contextual lo hacen, sin confundir [actor](../../concepts/actor.md) con [participante](../../concepts/participant.md), [perfil](../../concepts/profile.md) o identidad técnica.

**Claridad esperada:** comprender quiénes participan, desde qué posiciones y cómo cambian según el contexto, distinguiendo lo conocido de lo hipotético.

### 2. Reconocer Work Chains, Work Processes y Work Flows

[Guía detallada: reconocer el trabajo y sus límites](02-reconocer-procesos.md). Partir de cualquiera de los tres niveles que permita establecer una **isla de conocimiento suficientemente estable**; comprender sus significados y relaciones sin imponer un orden de descubrimiento. Reconocer expresamente lo que sabemos, lo que desconocemos y las ausencias que podemos justificar.

**Claridad esperada:** comprender una porción del trabajo y sus relaciones con suficiente estabilidad para extender el conocimiento, **identificando dónde termina nuestra comprensión actual**, sin confundir desconocimiento con inexistencia.

### 3. Reconocer [perfiles](../../concepts/profile.md) organizacionales

[Guía detallada: reconocer perfiles](03-identificar-perfiles.md). Comprender qué funciones y responsabilidades reconoce la organización y qué tipos de [actor](../../concepts/actor.md) pueden desempeñarlas, sin exigir aún atribuirles acciones específicas.

**Claridad esperada:** comprender qué perfiles existen, qué significa cada uno y qué distinciones permanecen inciertas.

### 4. Relacionar [perfiles](../../concepts/profile.md) con [Work Flows](../../concepts/work-flow.md)

[Guía detallada: relacionar perfiles y Work Flows](04-relacionar-perfiles-con-work-flows.md). Reconocer qué perfiles pueden ejecutar cada Work Flow. **No requiere un Work Process completo ni una notación específica.**

**Claridad esperada:** comprender qué perfiles pueden ejecutar los Work Flows, identificando asignaciones sustentadas, candidatas y desconocidas.

### 5. Profundizar cada [Work Flow](../../concepts/work-flow.md)

[Guía detallada: profundizar Work Flows](05-profundizar-work-flows.md). Examinar su **intención, activación, información, comportamiento, resultado y consecuencias**, partiendo de la evidencia disponible y sin exigir completar todas las perspectivas ni producir un formato documental.

**Claridad esperada:** comprender qué significa realizar la acción, qué ocurre en ella, qué produce y qué consecuencias tiene, reconociendo los límites de lo que aún desconocemos.

Una [Feature](https://github.com/the-alive-lab/vslices/blob/main/products/framework/work.md) o una operación CRUD no demuestra por sí misma la existencia de un Work Flow autónomo.


## Recorrido revisable

Las responsabilidades no son fases obligatorias. Las seis perspectivas del paso 5 son preguntas de investigación, no campos obligatorios. Revisar conocimiento anterior cuando aparezca evidencia, preservando procedencia y límites. [System Realizations](../system-realizations/README.md) puede orientar o revisar este recorrido.
