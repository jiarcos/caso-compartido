# Encuesta: trabajo en vivo durante las reuniones y traspaso de acuerdos

created: 2026-12-07 21:05
opportunity: colaboracion-en-vivo-en-reuniones

- **Objetivos de aprendizaje:**
  1. **Magnitud.** Qué proporción de quienes conducen reuniones de más de 5 personas trabaja en vivo fuera de Teams al menos una vez por semana, y con qué herramienta. Decide si el problema tiene el tamaño de la creencia de valor (al menos la mitad).
  2. **Costo del traspaso.** Cuántos minutos por reunión se dedican a pasar los acuerdos a mano, separando a quienes ya usan notas o resúmenes con IA. Decide si los 30 minutos o más de la creencia siguen siendo ciertos con Copilot, Teams Premium o bots de terceros.
  3. **Aprobación de IT.** Si las herramientas externas que se usan en reuniones están aprobadas y administradas por IT o no. Decide si el argumento del shadow IT ante el comprador se sostiene o si conviene dejarlo de lado.
- **Creencia que se pone a prueba:** `[opportunity: colaboracion-en-vivo-en-reuniones] [value]`. **Regla de lectura, fijada antes de recoger datos:** se confirma si al menos el 50% de los respondentes calificados marca "2–3" o más en Q3 **y** 30 minutos o más en Q4. Se debilita si alguna de las dos queda bajo el 30%. Se mira por separado para quienes no usan notas con IA (Q6 = "No").
- **Encuestados objetivo:** personas que convocan y conducen reuniones de trabajo de más de 5 participantes, en organizaciones que usan Microsoft Teams para sus reuniones internas (segmento del brief; perfil de Valentina Rojas). Quedan fuera quienes solo participan sin conducir (perfil de Rodrigo Fuentes) y quienes entran a Teams solo como invitados (perfil de Matías Herrera).
- **Duración estimada:** 2 de screening + 12 preguntas + 3 de opt-in, unos 5 minutos.

## Screening

S1. ¿Tu organización usa Microsoft Teams para sus reuniones internas? [opción única]
   - Sí, es la herramienta principal de reuniones
   - Sí, junto con otra (Zoom, Google Meet, Slack)
   - No, solo entro a Teams cuando me invita otra organización
   - No usamos Teams
   → descalificar si "No, solo entro…" o "No usamos Teams"

S2. En las últimas 4 semanas, ¿cuántas reuniones de trabajo de más de 5 participantes convocaste o condujiste tú? [opción única]
   - Ninguna
   - 1 a 3
   - 4 a 8
   - 9 o más
   → descalificar si "Ninguna"

## Preguntas

Q1. Piensa en las reuniones de más de 5 personas que condujiste en las últimas 2 semanas. ¿En cuántas el grupo armó algo en conjunto durante la reunión (un plan, una priorización, una lista de acuerdos con responsables), además de conversar? [opción única]
   - Ninguna → pasar a Q7
   - 1
   - 2 a 3
   - 4 a 6
   - 7 o más
   > Objetivo: 1

Q2. En esas reuniones, ¿dónde se escribió o armó ese trabajo mientras ocurría la reunión? Marca todas las que correspondan. [opción múltiple]
   - Whiteboard de Teams
   - Notas de reunión o componentes Loop dentro de Teams
   - Un Word, Excel o PowerPoint compartido en la reunión
   - Google Docs, Sheets o Slides
   - Miro, Mural o FigJam
   - Notion
   - Jira, Asana, Trello, Monday u otra herramienta de tareas
   - Lo anoté yo en un cuaderno o en un archivo propio
   - Nadie lo escribió durante la reunión
   - Otro: ____
   > Objetivo: 1 (con qué herramienta)

Q3. En las últimas 2 semanas, ¿en cuántas de tus reuniones de más de 5 personas alguien compartió el enlace a una herramienta que **no es de Microsoft** para trabajar en ella durante la reunión? [opción única]
   - Ninguna
   - 1
   - 2 a 3
   - 4 o más
   - No recuerdo
   > Objetivo: 1 (frecuencia: "2 a 3" o más equivale a una por semana o más)

Q4. Piensa en la **última** reunión en que el grupo armó algo en conjunto. Después de que terminó, ¿cuánto tiempo dedicaste a pasar lo acordado a otro lugar (correo de resumen, Excel, herramienta de tareas, chat)? [opción única]
   - No pasé nada a otro lugar
   - Menos de 10 minutos
   - De 10 a 29 minutos
   - De 30 a 59 minutos
   - 1 hora o más
   - No recuerdo
   > Objetivo: 2

Q5. En esa misma reunión, ¿adónde pasaste lo acordado? Marca todas las que correspondan. [opción múltiple]
   - Correo de resumen
   - Excel o una planilla
   - Planner o To Do
   - Jira, Asana, Trello, Monday u otra herramienta de tareas
   - Chat o canal de Teams
   - Un documento compartido (Word, Google Docs, Notion)
   - No lo pasé a ninguna parte
   - Otro: ____
   > Objetivo: 2 (destino del traspaso: si los acuerdos terminan en un sistema de tareas o en correo)

Q6. En esa misma reunión, ¿se usó alguna herramienta que genera notas o un resumen automático? [opción única]
   - Sí, Copilot o Facilitator en Teams
   - Sí, el resumen inteligente de Teams Premium
   - Sí, un bot de otra empresa (Otter, Fireflies, Read.ai, Zoom AI Companion u otro)
   - No
   - No sé
   > Objetivo: 2 (separar a quienes ya tienen notas con IA)

Q7. Durante las reuniones que conduces, ¿usas alguna herramienta que no es de Microsoft (Google Docs, Miro, Mural, FigJam, Notion, Jira u otra)? [opción única]
   - Sí, en la mayoría de mis reuniones
   - Sí, en algunas
   - Rara vez
   - Nunca → pasar a Q10
   > Objetivo: 1 y 3

Q8. Piensa en la herramienta que no es de Microsoft que más usas durante las reuniones. ¿Cómo llegó a tu equipo? [opción única]
   - La contrató y la administra el área de TI
   - La paga mi área o alguien del equipo, sin pasar por TI
   - Usamos la versión gratuita con cuentas propias
   - La provee otra área, un cliente o un proveedor, y nosotros entramos como invitados
   - No sé
   > Objetivo: 3

Q9. ¿Cómo inicias sesión en esa herramienta? [opción única]
   - Con mi cuenta de la empresa (la misma de Microsoft)
   - Con un correo de la empresa, pero con una contraseña aparte
   - Con una cuenta personal
   - No sé
   > Objetivo: 3 (el inicio de sesión con la cuenta corporativa indica que TI la tiene integrada)

Q10. La última vez que tuviste que armar algo con tu equipo durante una reunión, ¿qué fue lo más difícil? [abierta, opcional]
   > Objetivo: 1 y 2 (abre temas para las entrevistas; no se cuantifica como prueba)

Q11. ¿Cuántas personas tienen licencia de Microsoft 365 en tu organización, aproximadamente? [opción única]
   - Menos de 100
   - Entre 100 y 999
   - 1.000 o más
   - No sé
   > Objetivo: segmentación (la creencia de viabilidad es para cuentas de 100 o más). En el canal del producto, este dato llega en un campo oculto desde la telemetría y la pregunta no se muestra.

Q12. ¿Cuál describe mejor tu cargo? [opción única]
   - Jefe/a o líder de un equipo
   - Gerente o subgerente de un área
   - Director/a o superior
   - Project manager o coordinador/a de proyectos
   - Otro: ____
   > Objetivo: segmentación

## Screening + opt-in (reclutamiento para entrevistas)

R1. ¿Trabajas en el área de TI de tu organización o en una empresa que vende o implementa Microsoft 365? [sí / no]
   → no es candidato a entrevista si "Sí" (conoce la herramienta desde la oferta, no desde la conducción de reuniones)

R2. Estamos conversando con algunas personas para entender mejor cómo trabajan en sus reuniones. ¿Aceptarías una conversación de 30 minutos sobre esto? [sí / no]

R3. Si respondiste que sí, ¿cómo podemos contactarte? [abierta, opcional; se muestra solo si R2 = "Sí"]

> Para las entrevistas, dar prioridad a quienes contradicen la creencia: Q3 = "Ninguna" o "1", o Q4 menor a 10 minutos, sobre todo si Q6 = "No".

## Distribución

| Canal | A quién llega | Alcance aprox. | Enlace |
|---|---|---|---|
| Invitación en el producto: al terminar una reunión de más de 5 participantes, solo a quien la organizó, una vez por persona | Organizadores activos de Teams, de todos los tamaños de cuenta (segmento Valentina Rojas). Sobrerrepresenta a quienes siguen trabajando dentro de Teams y deja fuera a quienes ya se movieron casi del todo a otras herramientas. También sobrerrepresenta las cuentas de menos de 100 licencias (71% de las cuentas). | unknown | `?canal=producto` + campo oculto con el tamaño de cuenta |
| Grupo de LinkedIn de gestión de proyectos u operaciones en LatAm (nombre por definir) | Team Leads y PMs que ya trabajan con Miro, Notion o Jira; llega a quienes el canal propio no alcanza. Sobrerrepresenta perfiles tecnológicos y a quienes eligen herramientas por su cuenta. S1 filtra a quienes no usan Teams. | unknown | `?canal=linkedin` |

- **Meta de n:** al menos 30 respuestas calificadas por segmento, en cuentas de **menos de 100** licencias y de **100 o más** (n ≥ 60 calificadas en total). Con menos de 30 en un segmento, los resultados de ese segmento son solo una dirección.
- **Primera revisión:** 2026-12-21.
- **Cierre:** abierta hasta alcanzar la meta de n en ambos segmentos.
- **Riesgo de alcance:** el alcance de los dos canales es `unknown`. El canal del producto debería llegar a la meta sin problemas. En LinkedIn, sin conocer el tamaño del grupo, no se puede saber si llega a 30. Si el 2026-12-21 hay menos de 30 respuestas de LinkedIn, las comparaciones entre canales se leen solo como una dirección.
