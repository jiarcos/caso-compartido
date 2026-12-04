---
created: 2026-12-03 21:40
status: framed
segment: Team Leads y mandos medios que convocan y conducen reuniones de trabajo de más de 5 participantes, en organizaciones que ya usan Microsoft 365
personas: valentina-rojas, rodrigo-fuentes, claudia-mendez, matias-herrera
---

# Opportunity: Los Team Leads no pueden trabajar en vivo dentro de la reunión y los acuerdos se pierden entre herramientas

Los Team Leads que conducen reuniones de trabajo de más de 5 personas, cuando necesitan construir algo juntos durante la reunión (un plan, una priorización, una lista de acuerdos y responsables), lo hacen fuera de Teams, en Docs, Miro o Jira, y después pasan a mano los resultados. Parte del equipo no abre los enlaces y los acuerdos quedan dispersos. Es urgente porque Reuniones es el módulo más usado de Teams, y "colaboración durante la reunión" y "el equipo ya usa otras herramientas" ya aparecen en las quejas y en los motivos de baja.

> Pedido original: "Mejorar significativamente la colaboración y la interacción en tiempo real durante las reuniones y sesiones de trabajo, a través de herramientas colaborativas integradas". La segunda mitad ("herramientas colaborativas integradas") es una solución. Quedó como idea candidata más abajo, junto a otras, sin evaluar.

## Segmento y personas

- Valentina Rojas (primary): la sufre. Abre Docs o Miro durante la reunión y dedica cerca de 40 minutos por reunión importante a pasar los acuerdos a mano.
- Rodrigo Fuentes (secondary): la sufre de forma indirecta. Es quien no abre los enlaces externos y después no encuentra lo acordado. Muestra cómo vive el problema quien participa sin conducir.
- Claudia Méndez (tertiary): no la sufre. Responde la creencia de viabilidad: decide el salto a Max y ve las herramientas externas como riesgo de shadow IT.
- Matías Herrera (negative): tiene la necesidad pero queda fuera del alcance. Su equipo ya eligió Slack y FigJam, y entra a Teams solo como invitado.
- Falta: ninguna.

## Señales

Las señales del brief del caso son datos reales del producto (confirmado por el PM el 2026-12-03); el original está en `docs/product/evidence/data/brief-del-caso.md`.

| Señal | Procedencia | Fuente |
|---|---|---|
| En el 29% de las reuniones de más de 5 participantes se comparte en el chat un enlace externo (Google Docs, Notion, Miro, Mural, FigJam, Jira, dashboards) | real | `docs/product/evidence/data/brief-del-caso.md` |
| Whiteboard se usa en el 5% de las reuniones; notas de reunión en el 8%; salas para grupos pequeños en el 9% | real | `docs/product/evidence/data/brief-del-caso.md` |
| "Colaboración durante la reunión" es el 19% de los comentarios negativos post-reunión | real | `docs/product/evidence/data/brief-del-caso.md` |
| El 41% de las reuniones tiene más de 8 participantes y el 23% dura más de una hora; el usuario corporativo promedio pasa 11,4 h/semana en reuniones | real | `docs/product/evidence/data/brief-del-caso.md` |
| "El equipo ya usa otras herramientas" es el tercer motivo de baja o no renovación | real | `docs/product/evidence/data/brief-del-caso.md` |
| El 37% de las organizaciones tiene además Slack o Google Chat activo en al menos un equipo | real | `docs/product/evidence/data/brief-del-caso.md` |
| El 46% de los tickets de Archivos es "no encuentro el archivo" | real | `docs/product/evidence/data/brief-del-caso.md` |
| Una Team Lead dedica unos 40 minutos por reunión importante a pasar a mano los acuerdos trabajados fuera de Teams | synthetic | `docs/product/personas/valentina-rojas.md` |

## Resultado de negocio

Comercial: que más cuentas suban de Business Premium a Business Max, el plan de capacidades avanzadas de reuniones (USD 8 por usuario al mes; hoy sube de plan el 2,4% de las cuentas), y que bajen las salidas de cuentas cuyo motivo es "el equipo ya usa otras herramientas".

## Restricciones

- Quien compra y despliega es el área de IT; el Team Lead no elige ni contrata herramientas.
- Cualquier capacidad de reuniones avanzada se vende dentro de la escalera de planes de Microsoft 365, con renovación anual por cuenta.
- Presupuesto, fechas y requisitos de cumplimiento: no se han dado.

## Creencias

Registradas en `docs/product/overview.md`.

- [opportunity: colaboracion-en-vivo-en-reuniones] [value] Al menos la mitad de los Team Leads que conducen reuniones de más de 5 personas trabaja en vivo fuera de Teams (Docs, Miro, Jira u otra) en al menos una reunión por semana, y dedica 30 minutos o más por reunión a pasar después los acuerdos a mano.
- [opportunity: colaboracion-en-vivo-en-reuniones] [viability] En las cuentas de 100 licencias o más, IT pagaría el salto de Premium a Max (USD 8 por usuario al mes) si con eso los equipos dejan de usar herramientas externas no aprobadas en sus reuniones.

## Agenda de investigación

| Creencia | Instrumento | Decisión que habilita | Para cuándo |
|---|---|---|---|
| value | **Datos del producto:** cuántos organizadores distintos generan el 29% de enlaces externos, con qué frecuencia y en qué tamaño de cuenta | Si el problema se concentra en pocos organizadores o es amplio; a quién reclutar | por definir |
| value | **Encuesta** a Team Leads (`/design-survey`): frecuencia de trabajo fuera de Teams en reuniones y tiempo dedicado a pasar acuerdos; con opt-in para entrevista | Si el problema tiene la magnitud de la creencia; armar el grupo para entrevistas | por definir |
| value | **Entrevistas** a Team Leads (`/design-interview`), priorizando quienes contradigan la creencia en la encuesta: qué hacen hoy, por qué salen de Teams | Si conviene explorar soluciones (`/explore-solutions`) o descartar la oportunidad | por definir |
| viability | **Datos del producto:** cruzar el uso de enlaces externos por cuenta con subidas a Max, bajas de plan y no renovaciones | Si resolver esto mueve el upgrade o la retención | por definir |
| viability | **Investigación secundaria** (`/research-market`): qué ofrecen Zoom, Google Meet + Workspace, Slack huddles + canvas, y qué pagan las empresas por Miro o Mural | Si existe disposición a pagar por colaboración en vivo y a qué precio | por definir |
| viability | **Conversaciones con compradores de IT** (perfil de Claudia Méndez): qué los haría pagar el salto a Max | Si la oportunidad justifica un plan pago o debe ir en todos los planes | por definir |

## Ideas candidatas (sin evaluar)

- Herramientas colaborativas integradas en la reunión (el pedido original)
- Pizarra o Whiteboard más simple de usar en vivo
- Notas de reunión en vivo con acuerdos, responsables y fechas que se envían solas al terminar
- Agenda viva que se completa durante la reunión
- Votación o priorización rápida dentro de la reunión
- Edición conjunta de documentos de Word, Excel o Loop dentro de la reunión
- Embeber Miro, Jira o Docs dentro de la reunión, con los resultados guardados en Teams
- Resumen automático con IA de decisiones y pendientes
