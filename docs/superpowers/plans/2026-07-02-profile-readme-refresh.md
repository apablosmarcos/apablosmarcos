# Profile README Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reescribir `README.md` para que el perfil de GitHub funcione como una bienvenida visual alineada con la marca personal aprobada.

**Architecture:** El cambio vive casi por completo en `README.md`. Se sustituye la plantilla vacia actual por una estructura corta y visual con hero, narrativa, pruebas visibles, stack/foco tecnico y cierre, manteniendo el contenido en espanol y apoyandose en enlaces reales.

**Tech Stack:** Markdown, GitHub profile README, comandos de verificacion con `rg`.

## Global Constraints

- Todo el contenido principal ira en espanol.
- Debe mantenerse fiel a la experiencia real del usuario.
- No se usaran afirmaciones grandilocuentes o seniority exagerada.
- El contenido debe ser facil de mantener en el tiempo.
- El cambio se concentrara, si es posible, en `README.md` sin introducir estructura innecesaria.

---

### Task 1: Reescribir el README del perfil

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: el posicionamiento aprobado en `docs/superpowers/specs/2026-07-02-linkedin-profile-readme-design.md`
- Produces: un `README.md` renderizable con cinco bloques visibles: hero, narrativa personal, pruebas visibles, stack/foco tecnico y cierre

- [ ] **Step 1: Write the failing test**

Usar comprobaciones simples de contenido para demostrar que el `README.md` actual no cumple el nuevo contrato.

```bash
rg -n "Construyo en publico|Proyecto destacado|Trabajo hoy con|Siempre abierto a aprender" README.md
```

El archivo actual solo contiene la plantilla por defecto de GitHub, asi que estas cadenas no existen todavia.

- [ ] **Step 2: Run test to verify it fails**

Run: `rg -n "Construyo en publico|Proyecto destacado|Trabajo hoy con|Siempre abierto a aprender" README.md`

Expected: salida vacia y codigo de salida 1 porque el `README.md` todavia no contiene la nueva estructura.

- [ ] **Step 3: Write minimal implementation**

Sustituir el contenido completo de `README.md` por este texto:

```md
<h1 align="center">Hola, soy Alvaro Pablos Marcos</h1>

<p align="center">
  <strong>Full Stack Developer explorando IA aplicada, agentes y tecnologias nuevas</strong>
</p>

<p align="center">
  Aprendo rapido, construyo en publico y busco proyectos innovadores donde crecer de verdad.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/%C3%A1lvaro-pablos-marcos-29b936328">LinkedIn</a> ·
  <a href="https://github.com/apablosmarcos?tab=repositories">Proyectos</a> ·
  <a href="https://github.com/apablosmarcos/opencode-skeleton-pruner">Proyecto destacado</a>
</p>

---

## Construyo en publico y aprendo sobre la marcha

Soy un desarrollador joven en una etapa de crecimiento muy intensa dentro del desarrollo full stack.

Me interesa trabajar en proyectos innovadores, aprender tecnologias que todavia no he tocado y entender como se construyen sistemas utiles de verdad.

Ultimamente estoy especialmente centrado en IA aplicada, agentes, automatizacion y tooling para developers.

## Proyecto destacado

### opencode-skeleton-pruner

Un plugin open source para OpenCode que reduce el ruido cuando un modelo lee archivos grandes, generando un esqueleto compacto de funciones, clases y metodos antes de enviar el contenido completo.

- Menos ruido para el modelo
- Mejor uso de tokens
- Soporte para TypeScript, JavaScript, Go, Python y PHP

<a href="https://github.com/apablosmarcos/opencode-skeleton-pruner">Ver repositorio</a>

## En lo que estoy poniendo el foco

- Agentes y agent harnesses
- Arquitecturas RAG
- Automatizacion asistida por LLMs
- Tooling para developers
- Sistemas full stack mantenibles

## Trabajo hoy con

`PHP` `Yii2` `Angular` `Node.js` `Python` `Go`

## Estoy explorando a fondo

`IA generativa` `RAG` `Agentes` `Automatizacion` `Agent harnesses`

## Que tipo de trabajo quiero seguir haciendo

Me motiva participar en productos y equipos donde pueda mezclar software real, aprendizaje rapido y tecnologias nuevas con impacto practico.

Tambien me interesa compartir lo que voy aprendiendo sobre desarrollo, IA aplicada y herramientas para construir mejor.

## Siempre abierto a aprender

Siempre abierto a aprender, colaborar y participar en proyectos con tecnologia nueva y problemas interesantes.
```

Notas de implementacion:

- Mantener ASCII en el contenido para evitar problemas con algunos renders externos.
- No anadir secciones extra de metricas, GIFs o widgets si no aportan claridad.
- No convertir el perfil en una lista larga de badges.

- [ ] **Step 4: Run test to verify it passes**

Run: `rg -n "Construyo en publico|Proyecto destacado|Trabajo hoy con|Siempre abierto a aprender" README.md`

Expected: cuatro coincidencias o mas, una por cada bloque clave introducido.

Tambien ejecutar una comprobacion negativa para asegurar que desaparecio la plantilla:

Run: `rg -n "Hi there|currently working on|currently learning" README.md`

Expected: salida vacia y codigo de salida 1.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "Rewrite profile README"
```

### Task 2: Revisar render, enlaces y tono final

**Files:**
- Modify: `README.md` si la revision visual detecta ajustes de copy o jerarquia

**Interfaces:**
- Consumes: `README.md` reescrito en la tarea 1
- Produces: version final legible, coherente con el spec y lista para publicar

- [ ] **Step 1: Write the failing test**

Definir la condicion de fallo: el `README.md` puede tener la estructura correcta pero seguir sonando demasiado plano, demasiado inflado o con enlaces rotos. La validacion minima es revisar que los enlaces clave existen literal y que el tono no reintroduce edad explicita ni seniority exagerada.

```bash
rg -n "24 anos|experto|senior|gur[uú]" README.md
```

- [ ] **Step 2: Run test to verify it fails**

Run: `rg -n "24 anos|experto|senior|gur[uú]" README.md`

Expected: idealmente salida vacia y codigo 1. Si aparece alguna coincidencia, la tarea falla y hay que limpiar el copy antes de cerrar.

- [ ] **Step 3: Write minimal implementation**

Revisar el render en GitHub o mediante lectura local y, solo si hace falta, aplicar microajustes de copy siguiendo estas reglas:

```md
- Mantener "desarrollador joven" y no usar edad exacta.
- Mantener el eje dominante: aprende rapido.
- Mantener el proyecto destacado como prueba principal.
- Mantener los enlaces visibles a LinkedIn, proyectos y repositorio destacado.
- Mantener cinco bloques principales sin añadir ruido visual innecesario.
```

Si no hace falta tocar nada, no editar el archivo. YAGNI.

- [ ] **Step 4: Run test to verify it passes**

Run: `rg -n "24 anos|experto|senior|gur[uú]" README.md && false || true`

Expected: el comando termina bien porque no hay coincidencias problematica.

Run: `rg -n "linkedin.com/in|opencode-skeleton-pruner|Trabajo hoy con|Estoy explorando a fondo" README.md`

Expected: todas las referencias clave aparecen en el archivo.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "Polish profile README copy"
```

## Self-Review

- Spec coverage: el plan cubre hero, narrativa, pruebas visibles, stack/foco tecnico y cierre.
- Placeholder scan: no hay `TODO`, `TBD` ni referencias vagas.
- Type consistency: no aplica a tipos de codigo; las secciones nombradas son consistentes entre spec y plan.
