## Goal

Rediseñar el `README.md` del perfil de GitHub para que funcione como una pantalla de bienvenida alineada con la marca personal de Alvaro Pablos Marcos en LinkedIn: un desarrollador joven que aprende rapido, construye en publico y busca crecer en proyectos innovadores con tecnologias nuevas.

## Audience

- Reclutadores y responsables tecnicos que llegan al perfil desde GitHub o LinkedIn.
- Otros developers interesados en IA aplicada, tooling y open source.
- Personas que quieran entender rapidamente que tipo de profesional es, que construye hoy y hacia donde quiere crecer.

## Positioning

El perfil no debe vender una seniority inflada ni sonar como un CV tradicional. Debe transmitir curiosidad tecnica, credibilidad, trabajo real y una direccion clara hacia IA aplicada, agentes, automatizacion y developer tooling.

La idea central es:

> Full stack joven que aprende rapido, construye cosas reales y comparte en publico lo que explora.

## Content Strategy

El `README` debe priorizar prueba visible y narrativa corta sobre listas largas de tecnologias. La lectura ideal es escaneable en menos de 15 segundos, pero con suficiente detalle como para abrir enlaces y seguir explorando.

Se evitara incluir datos que caduquen pronto, como la edad exacta. Se usaran formulaciones atemporales como `desarrollador joven`.

## Information Architecture

### 1. Hero

Bloque superior con alto impacto visual y mensaje directo.

Contenido esperado:

- Saludo o apertura breve.
- Titular principal honesto y fuerte.
- Subfrase corta con el angulo dominante: aprende rapido, construye en publico y busca proyectos innovadores.
- Recursos visuales de apoyo: badges, separadores o grafica ligera si aportan legibilidad.

El hero debe dejar claro en pocos segundos que el perfil gira alrededor de desarrollo full stack, IA aplicada y aprendizaje continuo.

### 2. Narrativa Personal

Seccion corta de 2 o 3 parrafos breves.

Debe explicar:

- Quien es ahora: un desarrollador joven en una etapa de crecimiento intensa.
- Que busca: proyectos innovadores y tecnologias nuevas.
- En que esta centrando su interes actual: IA aplicada, agentes, automatizacion y tooling para developers.

No debe sonar a resumen de LinkedIn pegado ni a bio generica.

### 3. Pruebas Visibles

Bloque central con evidencia concreta.

Debe incluir:

- Proyecto destacado: `opencode-skeleton-pruner` como muestra clara de tooling open source real.
- Linea de investigacion actual: agentes, RAG, agent harnesses y automatizacion con LLMs.
- Trabajo real: experiencia construyendo productos web full stack con backend, frontend e integracion.
- Escritura publica: publicaciones tecnicas o reflexiones de LinkedIn como muestra de criterio y aprendizaje publico.

Esta seccion debe evitar convertirse en una lista larga de repositorios. Es mejor destacar pocas piezas con contexto.

### 4. Stack y Foco Tecnico

Separar con claridad el presente del crecimiento.

Dos grupos:

- `Trabajo hoy con`: PHP/Yii2, Angular, Node.js, Python y Go.
- `Estoy explorando a fondo`: IA generativa, RAG, agentes, automatizacion y agent harnesses.

La representacion visual puede usar badges o iconos, pero agrupados por significado, no como decoracion masiva.

### 5. Cierre

Bloque final corto y abierto.

Debe transmitir disponibilidad para:

- seguir aprendiendo,
- colaborar,
- participar en proyectos con tecnologia nueva y problemas interesantes.

Debe incluir enlaces claros a GitHub, LinkedIn y al proyecto destacado si encaja en la composicion final.

## Tone

El tono debe ser:

- tecnico pero cercano,
- ambicioso sin vender humo,
- visual y con personalidad,
- orientado a crecimiento real.

No debe sonar corporativo, inflado ni excesivamente formal.

## Visual Direction

El usuario quiere un perfil muy visual. Eso implica:

- mejor jerarquia visual,
- bloques destacados,
- uso controlado de badges,
- separadores o imagenes ligeras si ayudan,
- composicion que invite a escanear.

No implica convertir el README en ruido visual. Cada elemento debe aportar contexto o mejorar el ritmo de lectura.

## Constraints

- Todo el contenido principal ira en espanol.
- Debe mantenerse fiel a la experiencia real del usuario.
- No se usaran afirmaciones grandilocuentes o seniority exagerada.
- El contenido debe ser facil de mantener en el tiempo.
- El cambio se concentrara, si es posible, en `README.md` sin introducir estructura innecesaria.

## Implementation Notes

- Reescribir el `README.md` completo en lugar de parchear la plantilla actual.
- Mantener el numero de secciones bajo y con buena jerarquia.
- Priorizar enlaces reales sobre texto aspiracional vacio.
- Si se anaden recursos externos visuales, deben ser estables y no romper la lectura si fallan.

## Testing

Como el cambio es de contenido y presentacion en Markdown, la validacion consistira en:

- revisar el render del `README.md`,
- comprobar legibilidad y orden de lectura,
- verificar que los enlaces usados sean correctos,
- asegurar que el mensaje global coincide con el posicionamiento aprobado.
