---
title: "El procedimiento del plan de sostenibilidad"
description: "Cómo se construye un plan de sostenibilidad: el orden de las fases, el criterio de cada una y las decisiones que hay que tomar."
icon: material/clipboard-text-outline
---

# El procedimiento del plan de sostenibilidad

## 1. Qué es un plan de sostenibilidad

Es un **documento estratégico y medible** que fija qué va a hacer una organización para reducir su
impacto ambiental y social, con **objetivos concretos**, **acciones con responsable y plazo**, e
**indicadores que permitan comprobar si se está cumpliendo**.

!!! abstract "La diferencia entre un plan y un documento de buenas intenciones"

    Está en una sola cosa: **los números**. Un documento de intenciones dice «queremos ser
    sostenibles»; un plan dice «vamos a bajar el peso de la página de 4,6 MB a 1,9 MB antes de
    diciembre, y lo medimos con esta herramienta».

!!! note "Por qué se habla aquí del desarrollo web"

    El procedimiento es válido para cualquier organización. Lo que se ajusta al perfil es **dónde está
    la palanca**: en un producto web, el impacto ambiental no está en el datacenter —que es del
    proveedor— sino en las decisiones de diseño y código que toma el equipo de desarrollo.

---

## 2. Las tres fases

El plan se ordena en tres fases porque siguen el **orden de la decisión**: primero se entiende el
problema, después se decide qué hacer, y por último se comprueba si ha funcionado.

| Fase | Pregunta que responde | Qué tiene que aportar |
|---|---|---|
| **1 · Análisis del problema** | ¿Qué pasa y por qué importa? | El reto concreto, su encaje con los ODS, su impacto ASG, los problemas que lo sostienen y la línea base desde la que se mide |
| **2 · Propuestas de mejora** | ¿Qué vamos a hacer? | Los objetivos, y las acciones concretas que los sostienen: quién, con qué, cuándo y bajo qué principio |
| **3 · Medición del impacto** | ¿Funcionó? | Los indicadores con su método, el beneficio esperado con las cuentas a la vista, y lo que puede salir mal |

!!! warning "El error de orden más común"

    Empezar por la fase 2. Escribir el objetivo («vamos a optimizar las imágenes») antes de haber
    establecido la línea base lleva a metas que no se pueden justificar. **La fase 1 es la que
    sostiene a las otras dos**: sin línea base no hay indicador defendible, y sin diagnóstico los
    objetivos son humo.

---

## 3. Fase 1 · Análisis del problema

### 3.1 Identificación del reto socioambiental

La decisión que hay que tomar aquí es **qué del impacto ambiental de la organización merece la pena
abordar**. La respuesta tiene que ser un problema **concreto y propio**, no un problema en general.

| Genérico | Concreto |
|---|---|
| «El cambio climático es un problema grave» | «Cada visita a nuestra tienda descarga 4,6 MB, de los que 3,2 MB son fotos de producto sin comprimir» |
| «Internet consume mucha energía» | «Con 165.000 páginas vistas al mes, ese peso equivale a 1,35 t de CO₂e al año» |

!!! tip "Prueba de localización"

    Si el problema sirviera para cualquier empresa, no sería su problema. Y si no se puede señalar
    **dónde, en el producto o en el proceso**, es que todavía no se ha localizado.


### 3.2 Conexión con los ODS

La decisión es **qué ODS se movilizan** y, sobre todo, **por qué ese y no otro**. Un plan que cita
muchos ODS pero no explica ninguno tiene el mismo valor que uno que no cita ninguno.

```
Meta 12.4 → gestión sostenible de los recursos naturales
Meta 9.4  → modernize los sistemas de información con tecnologías de bajo coste
Meta 13.2 → integrar medidas climáticas en las decisiones de la organización
```

!!! warning "Los dos errores habituales"

    - **Sobrecargar:** citar 8 ODS sin desarrollar ninguno.
    - **Quedarse corto:** un solo ODS, o la meta sin la relación con el caso.

    Lo que se valora es la **precisión**: dos ODS bien explicados dicen más que ocho sin explicar.

### 3.3 Impacto ASG

La decisión es **qué dimensiones están realmente afectadas**. No hay que igualar las tres, pero sí
explicar las que apliquen y justificar por qué las demás no.

| Dimensión | Ejemplo en DAW |
|---|---|
| **Ambiental** | Consumo energético de la entrega de contenido: datacenter, red y dispositivos |
| **Social** | La web no es usable en redes lentas ni en equipos antiguos; un script de terceros recoge datos de navegación |
| **Gobernanza** | No hay registro de emisiones; no se puede reportar a clientes que lo exigen; hay normativa en camino |

### 3.4 Situación actual

#### a) Los problemas que lo sostienen

Deben ser **observables y localizables**, no deseos. «Las imágenes deberían estar mejor optimizadas» no
localiza nada; «las 1.240 imágenes del catálogo se suben a 3000 px en PNG sin comprimir», sí.

#### b) La línea base

La decisión clave es **el método con el que se ha obtenido la cifra**. Sin método, la cifra no es
comprobable y el indicador no sostiene nada en la fase 3.

!!! example "Así sí"

    «Peso medio de página: 4,6 MB. Medido con Lighthouse 12.4, perfil *Mobile*, 5 ejecuciones, se toma
    la mediana.»

!!! failure "Así no"

    «Peso medio de página: 4,6 MB.» — No vale: no se puede comprobar.

!!! tip "Tres fuentes legítimas para una línea base"

    - **Medida:** «Medido con [herramienta] en [condiciones] el [fecha], dando [valor].»
    - **Estimada con fórmula:** «Estimado a partir de [dato medido] mediante la fórmula [X].»
    - **Estimada por analogía:** «A partir de la media del sector publicada en [fuente], ajustada por
      [razonamiento].»

#### c) Los grupos de interés

Con **internos** (equipo de desarrollo, dirección) y **externos** (clientes, usuarios, proveedor de
hosting, comunidad), con **qué les afecta** y **cómo los implicas**. Un grupo que no compra también
cuenta: los usuarios con equipos antiguos son los más afectados por el peso de la página.

---

## 4. Fase 2 · Propuestas de mejora

### 4.1 Los objetivos

La decisión más difícil del plan es **qué cosas se decide cambiar**. Los objetivos no salen del
diagnóstico por casualidad: **cada uno ataca un problema distinto** de la fase 1.

!!! warning "La trampa habitual"

    Meter tres objetivos que atacan el mismo problema. Tres formas de optimizar las imágenes no son
    tres objetivos: es uno repetido. Y si dos objetivos miden lo mismo, el plan no tiene indicadores
    distintos.

Cada objetivo tiene que ser **SMART**:

| Criterio | Pregunta de control | Ejemplo válido |
|---|---|---|
| **Específico** | ¿Sé qué cambia exactamente? | «Convertir las imágenes del catálogo a WebP» |
| **Medible** | ¿Hay una cifra y un indicador? | «...y bajar el peso medio a 1,9 MB» |
| **Alcanzable** | ¿Puede hacerlo mi equipo en el plazo? | «...antes de diciembre» (dimensionamiento realista) |
| **Relevante** | ¿Afecta de verdad a la sostenibilidad? | «...reduciendo la energía de la entrega de contenido» |
| **Temporal** | ¿Tiene fecha? | «antes de diciembre» |

!!! tip "Test rápido"

    Si alguien que no conoce tu empresa puede leer el objetivo y decir *qué se hace, cuánto baja y
    cuándo*, está bien. Si necesita preguntarte algo, no lo está.

**Contraejemplos:**

| Mal formulado | Por qué falla |
|---|---|
| «Ser más sostenibles» | Todos los criterios |
| «Optimizar el peso de las imágenes» | Medible y temporal |
| «Reducir un 40 % el consumo del datacenter» | Alcanzable: una PYME no controla el consumo del datacenter |

### 4.2 El plan de acciones

La decisión es **qué se hace realmente** para alcanzar cada objetivo. Una acción es **algo que alguien
hace**, no un objetivo repetido:

> **Objetivo:** «Bajar el peso de página a 1,9 MB»
>
> **Acción:** «Crear un script que convierta a WebP en el proceso de build, con un presupuesto de 12
> horas»

!!! tip "El criterio que distingue un plan bueno de uno mediocre"

    Un buen plan **convierte cada objetivo en acciones que se pueden empezar el lunes**. El objetivo dice
    qué; la acción dice cómo, con quién, con qué tiempo y con qué herramienta.

Cada acción lleva:

| Campo | Ejemplo |
|---|---|
| Recursos | Herramientas, horas, conocimientos |
| Responsable | Por **rol**, no por nombre real: «dev frontend» |
| Plazo | Escalonado y realista |
| Principio del Pacto Mundial | Al menos uno de los 10 |

!!! warning "El coste de coordinación también es parte de la acción"

    Si una acción exige trabajo de otro equipo —por ejemplo, cambiar el flujo de subida de imágenes del
    equipo de fotografía— ese coste va dentro de la definición de la acción, junto con la formación
    correspondiente. Si no, se subestima el esfuerzo y la acción no se ejecuta.

### 4.3 Los 10 Principios del Pacto Mundial

| # | Ámbito | Principio (resumido) |
|---|---|---|
| 1 | Derechos humanos | Apoyar y respetar la protección de los derechos humanos |
| 2 | Derechos humanos | Asegurarse de no ser cómplices en su vulneración |
| 3 | Trabajo | Apoyar la libertad de asociación y la negociación colectiva |
| 4 | Trabajo | Apoyar la eliminación del trabajo forzoso |
| 5 | Trabajo | Apoyar la abolición del trabajo infantil |
| 6 | Trabajo | Apoyar la abolición de la discriminación en el empleo |
| 7 | Medio ambiente | Mantener un enfoque preventivo |
| 8 | Medio ambiente | Fomentar una mayor responsabilidad ambiental |
| 9 | Medio ambiente | Favorecer las tecnologías respetuosas con el medio ambiente |
| 10 | Anticorrupción | Trabajar contra la corrupción en todas sus formas |

!!! tip "Cómo elegir el principio de cada acción"

    El principio tiene que estar **justificado por el contenido de la acción**, no ser una etiqueta
    automática. El 9 y el 8 valen para casi todo lo técnico, pero si se aplican a todo sin
    justificación, el principio deja de informar. El 7 (enfoque preventivo) encaja con reglas que evitan
    el problema en origen; el 1 y el 2 con privacidad y datos; el 10 con transparencia y anticorrupción;
    el 6 con políticas de igualdad.

---

## 5. Fase 3 · Medición del impacto

### 5.1 Los indicadores

La decisión es **qué se va a medir** y, sobre todo, **con qué herramienta se va a medir**. Cada indicador
necesita cuatro campos:

| Campo | Ejemplo |
|---|---|
| Nombre | Peso medio de la página de inicio |
| Línea base | 4,6 MB (con su método) |
| Meta | ≤ 1,9 MB |
| Método de medición | Lighthouse 12.4, perfil Mobile, 5 ejecuciones, mediana |

!!! warning "La coherencia entre fases es el criterio más caro de incumplir"

    Si un objetivo no tiene un indicador asociado, o si un indicador mide algo que ningún objetivo
    persigue, el plan tiene un agujero. **Cada objetivo debe poder rastrearse hasta una cifra medible**,
    y cada cifra debe poder rastrearse hasta un objetivo.

!!! tip "Cuántos indicadores, y de qué tipo"

    No hay un número mágico, pero sí dos reglas: que **midan cosas distintas** y que **ninguno dependa de
    un tercero que pueda dejar de publicar el dato**. Un indicador que depende de que el proveedor
    siga informando del PUE es frágil, por muy oficial que sea la fuente.

### 5.2 Qué se puede medir en DAW

Un desarrollador web **sí** puede medir el impacto ambiental de lo que construye:

| Palanca | Indicador | Herramienta | Módulo de DAW relacionado |
|---|---|---|---|
| **Peso de la página** | KB por página | Lighthouse, DevTools | 0612 · Entorno cliente |
| **Imágenes y medios** | KB por imagen, % en WebP/AVIF | DevTools, Lighthouse | 0612 · Entorno cliente · 0615 · Diseño de interfaces web |
| **Rendimiento** | LCP, CLS, INP | Lighthouse, PageSpeed Insights | 0612 · Entorno cliente |
| **Peticiones HTTP** | nº por carga inicial | DevTools | 0612 · Entorno cliente |
| **Bundle JavaScript** | KB del bundle | Vite (`--stats`) | 0612 · Entorno cliente |
| **Dependencias** | nº de paquetes de producción | `npm ls --prod` | 0612 · Entorno cliente · 0487 · Entornos de desarrollo |
| **Consultas a base de datos** | nº y tiempo por página | DevTools, `pg_stat_statements` | 0613 · Entorno servidor · 0484 · Bases de datos |
| **Multimedia** | KB de vídeo/audio, formatos | DevTools | 0612 · Entorno cliente · 0615 · Diseño de interfaces web |
| **Accesibilidad** | % de criterios WCAG, Lighthouse a11y | Lighthouse, axe | 0615 · Diseño de interfaces web |
| **Despliegue y CI/CD** | kWh por *build*, tiempo de pipeline | GitHub Actions, Lighthouse CI | 0614 · Despliegue de aplicaciones web |
| **Hosting** | PUE, CUE, % renovable | Ficha del proveedor | 0614 · Despliegue de aplicaciones web |
| **Datos y retención** | MB almacenados por cliente, MB de logs | Panel del proveedor, PostgreSQL | 0613 · Entorno servidor · 0484 · Bases de datos |
| **RAEE del equipo** | kg al año | Registro de bajas | Transversal (UD6) |

!!! info "Los códigos son los de los módulos profesionales del ciclo"

    El propio módulo de sostenibilidad (1708) es transversal: sus tres unidades didácticas alimentan
    las tres fases del plan.

!!! abstract "La palanca propia del perfil DAW"

    El grueso del impacto ambiental no está en el datacenter, que es del proveedor. Lo que decides tú
    es el 90 %.

### 5.3 El impacto esperado

**Beneficios** con las cuentas a la vista: línea base → meta → ahorro. La decisión es **cuantificar en
lugar de afirmar**.

```
(0,68 − 0,28) g CO₂e/visita × 165.000 p.v./mes × 12 = 0,79 t CO₂e/año ahorradas
```

**Riesgos y oportunidades**, con contenido propio:

| Tipo | Ejemplo |
|---|---|
| Riesgo | La conversión a WebP puede degradar la calidad visual en catálogo de alta gama → se prueba antes con el cliente |
| Oportunidad | Publicar el informe de emisiones habilita el acceso a contratos públicos con criterios ASG |

!!! tip "El riesgo que vale es el que podría hacer fracasar el plan"

    «Que el cliente no lo acepte» es un riesgo de manual. «La regla de subida cambia el flujo de trabajo
    del equipo de fotografía y puede que la incumplan» es un riesgo real, y se mitiga con formación.

---

## 6. Errores que invalidan un plan

| # | Error | Cómo evitarlo |
|---|---|---|
| 1 | ODS enumerados sin desarrollar | 2 bien explicados > 8 sin explicar |
| 2 | Indicador sin línea base con método | Di la cifra **y** cómo la has medido |
| 3 | Objetivos que no son SMART | Aplica los 5 criterios uno a uno |
| 4 | Números sin fuente | «Estimado a partir de X, método Y» |
| 5 | Plan desproporcionado al tamaño de la organización | Una empresa de 12 personas no instala un datacenter |
| 6 | Plan desproporcionado en la otra dirección | Una PYME tampoco puede permitirse un certificado ISO desde cero |
| 7 | Greenwashing: «sostenible» sin datos | Si no lo puedes medir, no lo afirmes (UD4) |
| 8 | Indicadores de relleno | Varios indicadores reales y distintos |
| 9 | Sin grupos de interés | Tabla interna/externa |
| 10 | Empezar por la fase 2 | Diagnostica antes de proponer |

### Y los errores propios del ciclo DAW

| Error | Por qué resta puntos |
|---|---|
| Escribir el plan como si fuera de «administración de sistemas» (hablar de RAID, DNS, Active Directory) | Es el perfil de ASIR, no el tuyo. En DAW el impacto se decide en el código y en el diseño |
| Medir solo lo que hace el proveedor de hosting | El hosting es el 10 % del problema. Lo que decides tú es el 90 % |
| Proponer acciones que no puede hacer un desarrollador | «Migrar a un datacenter propio» no es una acción de DAW |
| Meter un indicador que depende de un tercero sin controlar | Si el proveedor no publica el dato, el indicador no se puede medir |

---

## 7. Resumen del procedimiento

1. **Diagnostica antes de proponer.** Localiza el problema en el producto, con datos, y entiende a quién
   afecta.
2. **Encuadra el reto.** Conecta con los ODS justificando la elección, y explica el impacto ASG que
   de verdad existe.
3. **Elige pocos frentes y defiéndelos.** Los objetivos salen de los problemas del diagnóstico, no al
   revés, y cada uno ataca algo distinto.
4. **Convierte cada objetivo en acciones ejecutables.** Con recursos, responsable, plazo y principio.
5. **Mide lo que has decidido cambiar.** Indicadores con método, línea base y meta, y con la coherencia
   entre fases garantizada.
6. **Cuantifica y anticipa.** El beneficio con las cuentas a la vista, y los riesgos que pueden
   lo impidan.

