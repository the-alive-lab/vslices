# Organización de la solución

Partir conceptualmente de un monolito modular; no exigir implementarlo antes de reconocer presiones conocidas. Examinar alternativas de separar, unir o mantener responsabilidades mediante coherencia, cohesión y [acoplamiento](../../concepts/acoplamiento.md).

| Perspectiva | Pregunta |
|---|---|
| Uso | ¿Qué consumidores y productos necesitan las capacidades? |
| Recursos | ¿Qué diferencias de consumo o escalabilidad importan? |
| Mantenibilidad | ¿Qué necesita evolucionar independientemente? |
| Experimentabilidad | ¿Qué necesita probarse o sustituirse de forma independiente? |
| Disponibilidad | ¿Qué aislamiento de fallos o disponibilidad se necesita? |
| Seguridad | ¿Qué aislamiento o restricciones diferenciadas se justifican? |
| Contexto operacional | ¿Qué infraestructura y capacidades sostienen la alternativa? |

No son formulario ni puntuación. Distribuir ownership antes de separar ejecución; distinguir dominio, responsabilidad y despliegue. Evaluar costes de coordinación, consistencia y operación. Mantener o reunificar módulos puede ser satisfactorio. SERVIU anticipó varios productos consumidores y necesidades de mantenibilidad; no generalizar esa división.

Claridad esperada: justificar organización elegida y alternativas descartadas, condiciones de revisión y dudas. No exigir servicios independientes.

[Volver a la guía](README.md). Acuerdos Hernán y Limen, 2026-12-19; orientación candidata pendiente de evaluación en casos reales.
