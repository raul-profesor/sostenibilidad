---
title: "Caso de referencia · TiendaRápida SL"
description: "Comercio electrónico ficticio pero verosímil, con las líneas base medidas sobre las que se decide qué hacer."
icon: material/storefront
---

# Caso de referencia · TiendaRápida SL


!!! abstract "Para qué sirve este caso"

    Es la **situación de partida** sobre la que se aplica el procedimiento. Aquí están los datos; las
    decisiones se toman en el [plan aplicado](03_Ejemplo_Plan_Sostenibilidad.md).

    **TiendaRápida SL es una empresa ficticia**, pero sus datos están medidos y son coherentes entre sí:
    sirven para ver cómo se razona un plan, no para ejercicios.

---

## 1. La empresa

**TiendaRápida SL** es una **comercio electrónico** especializado en material deportivo y de fitness.
Fundada en 2019 en Valencia, opera una tienda online con catálogo propio y un equipo de atención al
cliente.

| Campo | Dato |
|---|---|
| **Sector** | Comercio electrónico de material deportivo |
| **Sede** | Valencia (España) |
| **Plantilla** | 12 personas: 6 devs (2 backend, 2 frontend, 1 fullstack, 1 QA), 2 diseño, 2 atención al cliente, 1 dirección, 1 administración |
| **Producto** | Tienda online: catálogo de 1.240 referencias, buscador con facetas, carrito, pago y cuenta de cliente |
| **Stack** | HTML, CSS y JavaScript (ES6+); React 18 para el cliente; Node.js 22 + Express para el servidor; PostgreSQL 16; Vite como bundler; npm como gestor de paquetes; Nginx como servidor web; despliegue con GitHub Actions |
| **Despliegue** | Un VPS (4 vCPU, 8 GB RAM) en un proveedor europeo; base de datos PostgreSQL en la misma instancia; estáticos servidos por Nginx con caché |
| **Tráfico** | 48.000 visitas/mes · **165.000 páginas vistas/mes** |
| **Clientes** | ~9.800 clientes registrados; pico de campaña en noviembre (Black Friday) |
| **Accesibilidad** | La web está publicada en español e inglés, con un diseño responsive; no se ha auditado contra WCAG |
| **Equipo técnico** | 2 devs con permisos de despliegue y acceso al panel del VPS |

### Contexto sectorial

El comercio electrónico de material deportivo es un sector maduro y muy competido, con márgenes
ajustados y una presión constante por reducir los costes de operación. La campaña de Black Friday
concentra cerca del **30 % del tráfico anual en seis semanas**, con picos de carga que obligan a
sobreaprovisionar el servidor durante ese periodo.

---

## 2. Datos de partida para el plan

Estos datos están **medidos** (no inventados) y sirven como línea base. Cualquier propuesta del plan
debe partir de aquí.

### 2.1 Línea base técnica

=== "Entorno cliente"

    | Parámetro | Valor | Cómo se ha medido |
    |---|---|---|
    | **Peso medio de la página de inicio** | **4,6 MB** | Lighthouse 12.4, Chrome 130, perfil *Mobile* (Moto G Power), 5 ejecuciones, mediana del campo *Total Byte Weight* |
    | **Peso medio de la página de producto** | **5,8 MB** | Ídem, sobre 5 páginas de producto representativas |
    | **Peso del HTML** | 48 KB | DevTools, pestaña Network |
    | **Peso del CSS** | 92 KB | Ídem (3 hojas de estilos sin minificar) |
    | **Peso del bundle JavaScript** | 640 KB | `npm run build --stats` (1 entry principal, sin *code splitting*) |
    | **Imágenes de catálogo** | 1.240 ficheros, media **210 KB**, en PNG y JPEG sin comprimir | Inventario del bucket de almacenamiento |
    | **Peticiones HTTP por página** | 94 | DevTools, pestaña Network |
    | **Core Web Vitals** | LCP **4,1 s** · CLS 0,18 · INP 210 ms | Lighthouse, perfil *Mobile* |
    | **Lighthouse** | Rendimiento 41 · Accesibilidad 68 · Buenas prácticas 72 | Lighthouse 12.4, perfil *Mobile* |
    | **Dependencias de producción** | 187 paquetes | `npm ls --prod` |

=== "Entorno servidor"

    | Parámetro | Valor | Cómo se ha medido |
    |---|---|---|
    | **Consultas a la base de datos por página de producto** | 34 | Registro de consultas de PostgreSQL |
    | **Consumo del VPS** | 180 W de potencia media | Panel del proveedor, media de 90 días |
    | **PUE del datacenter del proveedor** | 1,42 | Ficha pública del proveedor |

=== "Despliegue"

    | Parámetro | Valor | Cómo se ha medido |
    |---|---|---|
    | **Tiempo de *build*** | 3 min 40 s | GitHub Actions, historial de los 30 últimos despliegues |
    | **Tiempo de pipeline completo** | 7 min 10 s | Ídem |
    | **Despliegues al mes** | 180 | Historial de GitHub Actions |


### 2.2 Contexto de medición ambiental

Con la fórmula del **Sustainable Web Design Model v4** (0,148 g CO₂e por MB transferido):

| Cálculo | Resultado |
|---|---|
| Emisiones por visita | 4,6 MB × 0,148 = **0,68 g CO₂e** |
| Emisiones anuales de la entrega de contenido | 0,68 g × 165.000 p.v. × 12 = **1,35 t CO₂e/año** |
| Consumo energético del VPS | 180 W × 720 h = **129,6 kWh/mes** |
| Emisiones del VPS (factor de emisión español 0,15 kg/kWh) | **19,4 kg CO₂e/mes** ≈ **233 kg CO₂e/año** |
| CUE del datacenter del proveedor | 1,42 × 0,15 = **0,213 kg CO₂e/kWh de IT** |
| Energía del pipeline de CI/CD (180 builds/mes) | ≈ 1,7 kWh/mes ≈ **3 kg CO₂e/año** |

### 2.3 Inventario de equipos y residuo electrónico

| Elemento | Cantidad | Antigüedad media | Estado |
|---|---|---|---|
| Portátiles de trabajo | 9 | 3,2 años | **2 se retiran este año** (batería degradada) |
| Sobremesa de diseño | 1 | 4,5 años | **Aplicable para reutilización** |
| Portátil de pruebas | 1 | 6 años | **Sin uso desde hace 8 meses** |
| Tablet de showroom (exposiciones) | 1 | 4,8 años | **Aplicable para reutilización** |
| Servidor de desarrollo local | 1 | 5,1 años | **Aplicable para reutilización** |

!!! warning "Política actual"

    Los equipos retirados se almacenan en un armario de la oficina. **No hay procedimiento de retirada
    ni de entrega a un gestor autorizado de RAEE.** En los últimos 18 meses se han retirado 3 portátiles,
    que siguen en el armario.

---

## 3. Problemas detectados por el equipo

El equipo de desarrollo ha identificado cuatro problemas. **No son impresiones: están medidos y
localizados.**

| # | Problema | Evidencia |
|---|---|---|
| 1 | **Las imágenes de catálogo se suben sin optimizar.** El equipo de fotografía exporta a 3000 px en PNG/JPEG, aunque el catálogo las muestra en columnas de 400 px | 1.240 ficheros, media 210 KB; ocupan 254 MB de los 300 MB del bucket. Representan el **70 % del peso de una página de producto** |
| 2 | **No hay carga diferida, formatos modernos ni *code splitting*.** Las 1.240 imágenes se sirven en su formato original, el bundle de JavaScript es un único archivo de 640 KB y todo se carga en el primer render | 94 peticiones HTTP en la carga inicial; Lighthouse da un LCP de 4,1 s y una puntuación de rendimiento de 41 |
| 3 | **El servidor está sobredimensionado fuera de campaña y la base de datos no está ajustada.** La instancia de 4 vCPU y 8 GB está configurada para el pico de Black Friday, pero funciona así los 10 meses restantes; además, 34 consultas por página de producto para lo que debería resolverse con 6 | Uso medio de CPU del 19 %; el 81 % de la capacidad está ociosa |
| 4 | **No hay gestión del residuo electrónico.** Los equipos retirados se acumulan y no existe procedimiento | 3 equipos en el armario; 0 bajas gestionadas por gestor autorizado en 18 meses |

---

## 4. Grupos de interés afectados

| Tipo | Grupo | Qué le afecta | Preocupación principal |
|---|---|---|---|
| **Interno** | Equipo de desarrollo (6 devs) | Cambios en el flujo de trabajo; revisiones de código que bloquean despliegues | Tiempo real: ninguna mejora se trabaja sin que alguien lo asigne |
| **Interno** | Dirección | Coste del VPS, riesgo reputacional ante clientes que piden reportabilidad ASG | Rentabilidad y reputación |
| **Interno** | Atención al cliente (2 personas) | Velocidad de carga y disponibilidad de la web | Que la web no se caiga en campaña |
| **Externo** | Clientes finales | Velocidad de carga y privacidad (cookies de terceros) | Una tienda que no carga, no se compra |
| **Externo** | Proveedor de hosting | Consumo de CPU y ancho de banda de la instancia | Consumo estable y predecible |
| **Externo** | Clientes con recursos limitados (móviles antiguos, redes 3G/4G lentas) | Imposibilidad de completar la compra | Inclusión digital |
| **Externo** | Administradores de residuos (punto limpio municipal) | Correcta gestión de los RAEE entregados | Trazabilidad y logística |
| **Externo** | ONG y comunidad local | Impacto ambiental del comercio electrónico | Consumo de recursos y residuos |

---

## 5. Decisiones que hay que tomar

Sobre esta situación hay **cinco frentes** por los que se puede actuar. No todos tienen el mismo peso, y
elegir bien es parte del criterio del procedimiento: un plan que intenta abordar los cinco a la vez
acaba sin foco.

| # | Ámbito | Qué decide el equipo | Palanca técnica propia de DAW |
|---|---|---|---|
| A | **Entorno cliente** | Si conviene atacar el peso de la página (4,6 MB), que es 8 veces mayor que el del 10 % de sitios más eficientes (0,76 MB) y genera 1,35 t CO₂e al año solo en la entrega de contenido | Imágenes en WebP/AVIF, `srcset`, `loading="lazy"`, *code splitting* del bundle |
| B | **Entorno servidor** | Si conviene tocar el sobredimensionamiento del servidor y el exceso de consultas: se paga energía por una capacidad que se usa el 19 % del tiempo, y se hacen 34 consultas por página para lo que bastarían con 6 | Dimensionamiento de la instancia, caché de consultas, ajuste de índices |
| C | **Cadena de valor digital** | Si merece la pena revisar las 187 dependencias npm y las cookies de terceros: cada dependencia es código que descarga el navegador (alcance 3) y cada tercero recoge datos de navegación de los clientes | Revisión del `package.json`, eliminación de dependencias, *self-hosting* de recursos |
| D | **Despliegue y residuo electrónico** | Cómo se gestiona la salida de los equipos: se pierden ~200 kg de CO₂e evitables por cada portátil que se reutiliza en lugar de fabricarse uno nuevo | Procedimiento de baja y entrega a gestor autorizado; reducción del consumo del pipeline |
| E | **Gobernanza y datos** | Si hay que montar un registro de emisiones: hoy no se puede reportar nada a los clientes que lo piden, ni demostrar cumplimiento del marco ASG | Medición y publicación; política de retención de logs y datos |

!!! question "Las tres decisiones que condicionan el resto"

    1. **¿Cuál de los cinco frentes entra en el plan?** Los cinco son reales, pero un plan con cinco
       objetivos no es un plan: es una lista de deseos.

    2. **¿Qué partes van juntas?** Los frentes A y B, por ejemplo, se apoyan en las mismas decisiones
       técnicas (bundle, caché) y se pueden medir con la misma métrica de partida.

    3. **¿Qué se deja fuera y por qué?** Un plan que no dice qué deja fuera no ha decidido nada.

---

## 6. Datos de referencia para el cálculo

Para que los cálculos del plan sean reproducibles, se usan estas constantes:

| Dato | Valor | Fuente |
|---|---|---|
| Emisiones por MB transferido | 0,148 g CO₂e | Sustainable Web Design Model v4 |
| Factor de emisión de la red española | 0,15 kg CO₂e/kWh | Ember / AIB (2024-2025) |
| Peso medio de una página web | 5,7 MB | #EcoWeb Report 2025 (507 sitios) |
| Peso del 10 % de sitios más eficientes | 0,76 MB | #EcoWeb Report 2025 |
| CO₂e medio por visita | 1,87 g | #EcoWeb Report 2025 |
| PUE medio del sector | 1,56 | Uptime Institute 2024 |
| Emisiones embebidas de un portátil | ~200 kg CO₂e | sector de electrónica |
| Reutilización de un equipo en vez de compra | evita ~90 % de esas emisiones | economía circular (jerarquía de residuos) |
| Criterios WCAG de accesibilidad | 2.1 | W3C |

---

## 7. De este caso a un plan

Aplicando el [procedimiento](01_Que_debe_contener_un_plan.md) a esta situación, las tres fases quedarían
así:

| Fase | Qué habría que decidir |
|---|---|
| **1 · Análisis del problema** | Qué frente de los cinco se aborda, con qué ODS se relaciona, qué problemas se detectan, y qué línea base se fija |
| **2 · Propuestas de mejora** | Qué tres objetivos salen de esa elección, qué acciones concretas los sostienen y con qué principio del Pacto Mundial se alinean |
| **3 · Medición del impacto** | Qué tres indicadores miden el avance, con qué método, y qué riesgos y oportunidades deja el plan |

El [plan aplicado](03_Ejemplo_Plan_Sostenibilidad.md) es **una** forma válida de resolverlo, no la
única. Otras decisiones —abordar otros frentes, otros objetivos, otros indicadores— serían igual de
defendibles si se justifican.

!!! abstract "Pista de encuadre"

    El impacto ambiental de un producto web no está en el datacenter —ese es del proveedor— sino en las
    decisiones de **diseño y código** que toma el equipo de desarrollo: qué formato de imagen, cuántas
    peticiones, cuántas consultas, qué dependencias, cómo se despliega. Un plan de DAW se apoya ahí.

!!! note "Los datos no se sustituyen"

    Los datos de partida son coherentes y verificables. Cualquier razonamiento que se haga sobre ellos
    debe apoyarse en esas cifras, no sustituirlas.

---

!!! quote ""

    **Documento de apoyo del módulo de Sostenibilidad aplicada al sistema producto.**
    *Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web.*
