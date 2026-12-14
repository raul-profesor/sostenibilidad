---
title: "Procedimiento aplicado · TiendaRápida SL"
description: "El mismo procedimiento resuelto sobre el caso de referencia, para ver cómo queda cada decisión tomada."
icon: material/file-document-edit-outline
---

# Procedimiento aplicado · TiendaRápida SL

**Módulo:** Sostenibilidad aplicada al sistema producto · Desarrollo de Aplicaciones Web (DAW)

!!! abstract "Qué es este documento"

    El [procedimiento](01_Que_debe_contener_un_plan.md) aplicado al [caso de
    referencia](02_Caso_TiendaRapida.md). Sirve para **ver cada decisión ya tomada**: qué frentes se
    eligieron, qué objetivos salieron de ahí, qué acciones los sostienen y con qué se mide el avance.

!!! warning "No es un modelo a copiar"

    Es **una** resolución válida del caso, no la única. Otras elecciones de frentes, objetivos o
    indicadores serían igual de defendibles si se justifican. Lo que se muestra aquí es **cómo se razona**,
    no qué hay que escribir.

---

# FASE 1 · Análisis del problema

## 1.1 Identificación y justificación del tema

!!! note "Decisión que se toma aquí"

    Se aborda el frente **A (entorno cliente)** y el **B (entorno servidor)**, dejando el frente C
    (dependencias y cookies de terceros) fuera por su bajo impacto medible, y el D y E para un segundo
    momento. La razón está al final de la fase.

### El reto socioambiental

El impacto ambiental de TiendaRápida no está en su servidor, sino en **el código que escribimos**. Cada
página de producto entrega **5,8 MB**, de los que **4,1 MB son fotografías de catálogo** que el equipo
exporta a 3000 px en PNG o JPEG sin comprimir, aunque se muestran en columnas de 400 px. A eso se suma un
**bundle de JavaScript de 640 KB** que se carga entero en el primer render, sin *code splitting*, y **34
consultas a la base de datos** por página de producto para lo que deberían bastar seis.

Con 165.000 páginas vistas mensuales, ese peso se convierte en energía consumida en los centros de datos,
en las redes de tránsito y en los dispositivos de nuestros clientes. El problema tiene además una cara
social: con 4,6 MB y un LCP de 4,1 segundos, la tienda es prácticamente inusable en redes 3G y en equipos
de más de cinco años, que es un segmento real de nuestros clientes.

### Conexión con los ODS

=== "ODS 12 · Producción y consumo responsables"

    La meta 12.4 pide *garantizar la gestión sostenible y el uso racional de los recursos naturales*. Las
    fotografías de catálogo son hoy el mayor flujo de recursos que nuestra empresa pone en circulation:
    254 de los 300 MB del bucket. Aplicar los principios del ecodiseño (UD4) al flujo de subida de
    imágenes es llevar la economía circular al diseño del producto digital.

=== "ODS 9 · Industria, innovación e infraestructura"

    La meta 9.4 pide *modernizar los sistemas de información y las redes con tecnologías de bajo coste y
    APIs abiertas*. Aquí el coste no es monetario sino energético: cada megabyte que entregamos es
    electricidad consumida en tres puntos de la cadena (datacenter, red y dispositivo). Reducir el peso
    un 59 % es aplicar la meta 9.4 a un producto web: más eficiencia por unidad de servicio.

=== "ODS 13 · Acción por el clima"

    La meta 13.2 pide *integrar medidas de cambio climático en las políticas, estrategias y planificación
    de las organizaciones*. A escala de empresa, esto significa que las decisiones técnicas del equipo
    —qué formato de imagen, cómo troceamos el bundle, cuántas consultas hacemos a la base de datos— se
    tomen con las emisiones como variable. Este plan lo convierte en un procedimiento, no en una
    intención.

### Impacto ASG

| Dimensión | Impacto |
|---|---|
| **Ambiental** | Consumo energético innecesario en la cadena de entrega de contenido: centros de datos, redes y dispositivos. Con la fórmula SWDM v4 (0,148 g CO₂e/MB), el producto genera **1,35 t CO₂e al año** solo en la entrega de contenido, más **233 kg CO₂e/año** del VPS. A esto se añade la fabricación de los dispositivos de los usuarios, que representa el 51 % de las emisiones del sistema (SWDM v4) |
| **Social** | La tienda no es accesible en condiciones de recursos limitados: con 4,6 MB y LCP de 4,1 s, la tasa de abandono en redes lentas es alta y el producto queda fuera del alcance de usuarios con equipos antiguos. La auditoría de accesibilidad da 68/100 y no se ha revisado contra WCAG 2.1. Además, cargamos cookies de terceros que recogen datos de navegación de los clientes sin base jurídica clara |
| **Gobernanza** | No existe ningún registro de emisiones del producto, lo que impide reportar a los clientes que lo exigen y deja a la empresa expuesta ante el endurecimiento normativo que anticipa UD3. Tampoco hay procedimiento de retirada de equipos: el fin de vida del material no se gestiona |

## 1.2 Análisis de la situación actual

!!! note "Decisión que se toma aquí"

    Se eligen **cuatro problemas de los cinco posibles** porque son los que se pueden localizar con
    datos. El quinto (las dependencias) se descarta aquí y se deja anotado como margen de mejora.

### Problemas concretos detectados

1. **Las imágenes de catálogo se suben sin optimizar.** 1.240 ficheros de media 210 KB en PNG y JPEG, a
   3000 px de ancho, aunque el catálogo los muestra en 400 px. Ocupan 254 MB y son el 70 % del peso de
   una página de producto.
2. **No hay carga diferida, formatos modernos ni *code splitting*.** Las 1.240 imágenes se sirven en su
   formato original y el bundle de JavaScript es un único archivo de 640 KB: 94 peticiones HTTP en la
   carga inicial, LCP de 4,1 s y puntuación de Lighthouse de 41.
3. **El servidor está sobredimensionado y la base de datos no está ajustada.** La instancia de 4 vCPU y
   8 GB está dimensionada para el pico de Black Friday, pero funciona así los diez meses restantes: el
   uso medio de CPU es del 19 %. Las 34 consultas por página de producto responden a la ausencia de
   caché y de índices.
4. **No hay gestión del residuo electrónico.** Tres equipos retirados siguen en un armario de la oficina;
   en 18 meses no se ha gestionado ninguna baja con un gestor autorizado.

### KPI con línea base

| KPI | Línea base | Método |
|---|---|---|
| **Peso medio de la página de inicio** | **4,6 MB** | Lighthouse 12.4, Chrome 130, perfil *Mobile* (Moto G Power), 5 ejecuciones, mediana del campo *Total Byte Weight* |
| **Emisiones por visita** | **0,68 g CO₂e** | Fórmula SWDM v4: 4,6 MB × 0,148 g CO₂e/MB, con factor global de 494 g CO₂e/kWh |
| **Emisiones anuales de la entrega de contenido** | **1,35 t CO₂e/año** | 0,68 g CO₂e/visita × 165.000 p.v./mes × 12 meses ÷ 1.000.000 g/t |
| **Core Web Vitals** | **LCP 4,1 s** · CLS 0,18 · INP 210 ms | Lighthouse 12.4, perfil *Mobile* |
| **Consultas a la base de datos por página de producto** | **34** | Registro de consultas de PostgreSQL |
| **Uso medio de CPU del VPS** | **19 %** | Panel del proveedor, media de 90 días |
| **RAEE gestionado por gestor autorizado** | **0 equipos en 18 meses** | Registro interno de bajas |

### Grupos de interés

| Tipo | Grupo | Qué le afecta | Cómo lo implicamos |
|---|---|---|---|
| **Interno** | Equipo de desarrollo (6 devs) | Cambios en su flujo de trabajo y revisiones que bloquean despliegues | El script de compresión se integra en el `pre-build`: no depende de que alguien se acuerde |
| **Interno** | Dirección | Coste del VPS, riesgo reputacional ante clientes que piden reportabilidad ASG | Justificación económica y de acceso a mercado |
| **Interno** | Atención al cliente (2 personas) | Velocidad de carga y disponibilidad | Se mide LCP, que es lo que más les afecta |
| **Externo** | Clientes finales | Velocidad de carga y privacidad | Métrica de rendimiento + eliminación de cookies de terceros |
| **Externo** | Proveedor de hosting | Consumo de CPU y ancho de banda | Redimensionado de la instancia y uso del escalado automático |
| **Externo** | Clientes con recursos limitados | Imposibilidad de completar la compra | Justificación social del objetivo de peso |
| **Externo** | Administradores de residuos | Correcta gestión de los RAEE entregados | Acuerdo con el punto limpio municipal |

---

# FASE 2 · Propuestas de mejora

## 2.1 Tres objetivos SMART

!!! note "Decisión que se toma aquí"

    Cada objetivo sale de un problema distinto de la fase 1, y cada uno ataca un frente diferente: el
    cliente, el servidor y el equipo. Así ningún objetivo repite al anterior y cada uno puede llevar su
    propio indicador.

### Objetivo 1 · Peso de la página

> **Reducir el peso medio de la página de inicio de 4,6 MB a 1,9 MB y el de la página de producto de
> 5,8 MB a 2,5 MB, mediante la conversión de las 1.240 imágenes de catálogo a WebP, la carga diferida,
> el troceado del bundle de JavaScript y el redimensionado a 2× la resolución de visualización, antes
> del 15 de diciembre.**

| Criterio | Verificación |
|---|---|
| **Específico** | Qué cambia: formato, carga diferida, *code splitting*, resolución. En qué: las 1.240 imágenes y el bundle. Cuánto: 4,6 → 1,9 MB y 5,8 → 2,5 MB |
| **Medible** | Kilobytes, medidos con la misma herramienta de la línea base (Lighthouse) |
| **Alcanzable** | Un script de conversión en el `pre-build` más una regla de subida y un ajuste de imports: unas 40 horas repartidas entre 2 devs, un objetivo realista para un trimestre |
| **Relevante** | Actúa sobre el 70 % del peso de la página y sobre las metas 9.4 y 12.4 |
| **Temporal** | Antes del 15 de diciembre, con el margen de la campaña de Black Friday ya incorporado |

### Objetivo 2 · Rendimiento y consultas

> **Reducir el LCP de la página de producto de 4,1 s a menos de 2,5 s y el número de consultas a la
> base de datos por página de 34 a 6, mediante el troceado del bundle, la caché de consultas y el
> ajuste de índices, antes del 15 de diciembre.**

| Criterio | Verificación |
|---|---|
| **Específico** | Qué: LCP de 4,1 s a < 2,5 s; consultas de 34 a 6. Cómo: *code splitting*, caché e índices |
| **Medible** | Milisegundos y número de consultas, ambos verificables con herramientas del ciclo |
| **Alcanzable** | Es trabajo de entorno servidor y cliente, sin cambio de infraestructura; unas 30 horas |
| **Relevante** | Menos consultas y menos JavaScript significa menos CPU en el servidor y menos batería en el dispositivo: conecta con las metas 9.4 y 13.2 |
| **Temporal** | Antes del 15 de diciembre, deploying en staging durante la primera quincena |

### Objetivo 3 · Residuo electrónico y despliegue

> **Retirar del servicio los 5 equipos que queden obsoletos en los próximos 6 meses —2 portátiles
> de trabajo, el sobremesa de diseño, el portátil de pruebas, la tablet de showroom y el servidor de
> desarrollo local— y devolverlos al uso a través del programa de donación de equipos de segunda mano de
> la empresa, de modo que el 100 % de las bajas se gestionen por un circuito acreditado y ninguno acabe
> en el armario de la oficina; y reducir el consumo energético del pipeline de despliegue un 30 %
> mediante la caché de dependencias, antes del 15 de diciembre.**

| Criterio | Verificación |
|---|---|
| **Específico** | Qué: 5 equipos (2 portátiles, el sobremesa de diseño, el portátil de pruebas, la tablet de showroom y el servidor de desarrollo local). A qué circuito: donación a empresas de la zona. Dónde acaba: gestor autorizado de RAEE. Y un segundo frente: 30 % menos de energía en el pipeline |
| **Medible** | Porcentaje de bajas gestionadas por circuito acreditado, y kWh por *build* |
| **Alcanzable** | Es una decisión de gestión más un ajuste de configuración de GitHub Actions; sin coste de software |
| **Relevante** | Activa la economía circular en el hardware (UD4, meta 12.4) y reduce el consumo del despliegue (módulo 0614). Evitar 5 equipos nuevos ahorra ~1 t CO₂e |
| **Temporal** | 6 meses |

## 2.2 Plan de acciones

### Acciones del Objetivo 1

| # | Acción | Recursos | Responsable | Plazo | Principio del Pacto Mundial |
|---|---|---|---|---|---|
| 1.1 | Crear un script Node que convierta las imágenes a WebP (calidad 82) y las redimensione a 2× el tamaño de visualización, ejecutándose en el `pre-build` | Script propio con `sharp`; 16 h; conocimiento de WebP y `srcset` | Dev frontend | Sept. – Oct. | **9** (favorecer el desarrollo y difusión de tecnologías respetuosas con el medio ambiente), **8** |
| 1.2 | Añadir `loading="lazy"` y `decoding="async"` a las imágenes bajo el pliegue mediante un componente único de imagen en React, y activar `srcset` para servir la resolución adecuada a cada dispositivo | 10 h; reutilización del componente en las 2 plantillas | Dev frontend | Oct. | **9**, **8** |
| 1.3 | Configurar una regla en el panel de administración que rechace archivos de más de 150 KB y exija resolución máxima de 1200 px, e informar al equipo de fotografía del nuevo flujo | Regla en el CMS; 6 h; 2 h de formación | Dev backend + diseño | Oct. – Nov. | **7** (enfoque preventivo: se evita el problema en origen), **8** |

### Acciones del Objetivo 2

| # | Acción | Recursos | Responsable | Plazo | Principio del Pacto Mundial |
|---|---|---|---|---|---|
| 2.1 | Trocear el bundle por ruta con *code splitting* y cargar los módulos pesados de forma diferida, reduciendo el JavaScript inicial de 640 KB | `React.lazy` y `Suspense`; 14 h | Dev frontend | Oct. | **9**, **8** |
| 2.2 | Cachear en servidor las consultas de catálogo y de precios (Redis) y añadir índices a las columnas de búsqueda por facetas, reduciendo las consultas por página de 34 a 6 | Redis en la misma instancia; 12 h; revisión de índices con `EXPLAIN` | Dev backend | Oct. – Nov. | **9**, **7** |
| 2.3 | Sustituir las cookies de terceros por un módulo propio de medición de 4 KB que registre solo páginas vistas agregadas, y actualizar la política de privacidad | 12 h de desarrollo; revisión legal de la política | Dev fullstack | Oct. – Nov. | **1** y **2** (no ser cómplice en la recogida de datos de navegación), **8** |
| 2.4 | Publicar en la web la metodología de cálculo de emisiones (fórmula SWDM v4, factor empleado y periodicidad de revisión) | 4 h; página de transparencia | Dev backend | Nov. | **8**, **10** (transparencia y rendición de cuentas) |

### Acciones del Objetivo 3

| # | Acción | Recursos | Responsable | Plazo | Principio del Pacto Mundial |
|---|---|---|---|---|---|
| 3.1 | Aplicar escalado automático con un mínimo de 2 vCPU y 8 GB durante la campaña de noviembre, y 2 vCPU / 4 GB el resto del año, con reversión documentada | Configuración del panel del proveedor; 3 h | Responsable de operaciones | Oct. | **9**, **7** |
| 3.2 | Cachear las dependencias npm en GitHub Actions y usar una imagen base más ligera para el *build*, reduciendo su consumo energético un 30 % | `actions/cache`; 3 h | Dev fullstack | Oct. | **9**, **8** |
| 3.3 | Firmar un acuerdo con el punto limpio municipal para la entrega de RAEE y registrar cada baja en un inventario de equipos | Acuerdo con el gestor; 3 h; registro interno | Dirección + administración | Sept. | **8**, **9** |
| 3.4 | Destinar 3 de los 5 equipos retirados a un programa de donación a empresas locales y los 2 restantes a un circuito de reacondicionamiento | Búsqueda de destino; 4 h; ficha de estado de cada equipo | Dirección + administración | Oct. – Dic. | **8**, **9** |

---

# FASE 3 · Medición del impacto

## 3.1 Los indicadores

!!! note "Decisión que se toma aquí"

    Se eligen cuatro indicadores en vez de tres para que **cada objetivo tenga el suyo**: el O1 necesita
    dos (el peso y su traducción en emisiones), el O2 uno (las consultas) y el O3 uno (los equipos).

| # | Nombre | Objetivo | Línea base | Meta | Método de medición |
|---|---|---|---|---|---|
| 1 | **Peso medio de la página de inicio y de producto** | O1 | 4,6 MB y 5,8 MB | ≤ 1,9 MB y ≤ 2,5 MB | Lighthouse 12.4, Chrome 130, perfil *Mobile*, 5 ejecuciones por plantilla y mediana del campo *Total Byte Weight*. Revisión en cada despliegue y en el informe trimestral |
| 2 | **Emisiones estimadas por visita** | O1 | 0,68 g CO₂e | ≤ 0,28 g CO₂e | Fórmula SWDM v4: MB transferidos × 0,148 g CO₂e/MB, con factor global de 494 g CO₂e/kWh. Se recalcula cada trimestre con el peso real medido por Lighthouse |
| 3 | **Consultas a la base de datos por página de producto** | O2 | 34 | ≤ 6 | Registro de consultas de PostgreSQL (`pg_stat_statements`) sobre una semana de producción, media por página de producto. Revisión mensual tras cada despliegue |
| 4 | **Equipos retirados con circuito acreditado** | O3 | 0 de 3 (en 18 meses) | 5 de 5 (en 6 meses) | Registro interno de bajas con el justificante del gestor, el acta de donación o el certificado de reacondicionamiento. Revisión trimestral |

!!! info "Cuatro indicadores distintos y cada uno asociado a un objetivo"

    Uno mide peso, otro las emisiones derivadas del primero, otro el coste de las consultas al servidor
    y el último la gestión de residuos. No son cuatro formas de medir lo mismo.

    **Sobre el LCP:** la mejora de rendimiento (de 4,1 s a menos de 2,5 s) se **verifica** con Lighthouse
    en la auditoría de cada despliegue, pero no se eleva a KPI propio porque el peso de página ya lo
    explica: el LCP es consecuencia del peso de las imágenes y del JavaScript inicial. Añadirlo como
    indicador independiente sería medir dos veces lo mismo.

## 3.2 Impacto esperado

### Beneficios esperados

**Ambientales.** Con el peso de 4,6 a 1,9 MB, las emisiones por visita pasan de 0,68 a 0,28 g CO₂e. Sobre
165.000 páginas vistas al mes:

```
(0,68 − 0,28) g CO₂e/visita × 165.000 p.v./mes × 12 meses = 0,79 t CO₂e/año
```

La entrega de contenido pasa de **1,35 t a 0,56 t CO₂e al año**, una reducción del **59 %**. Sumando el
redimensionado del VPS (de 4 a 2 vCPU fuera de campaña, un 50 % de ahorro en sus 233 kg CO₂e anuales,
unos 117 kg) y la reducción de consultas a la base de datos (unos 35 kg CO₂e/año), el ahorro total anual
del plan se sitúa en torno a **0,94 t CO₂e**. A esto se añade el margen de la reutilización de equipos:
**5 equipos reutilizados evitan ~1 t CO₂e** de fabricación.

En términos de ancho de banda, la reducción equivale a unos **5.200 GB anuales menos**, lo que además
reduce el coste de salida.

**El efecto del objetivo 2 en el servidor.** Reducir las consultas de 34 a 6 por página de producto
supone multiplicar por algo más de cinco la eficiencia de la capa de datos: con el mismo volumen de
peticiones, la CPU dedicada a PostgreSQL se reduce en torno al **82 %** (28 consultas menos por
página). Sobre los 233 kg CO₂e anuales del VPS, esa mejora del lado de la aplicación se estima en unos
**35 kg CO₂e/año adicionales**, al margen del propio consumo de energía del servidor.

**El efecto del objetivo 3 en el despliegue.** El pipeline de GitHub Actions ejecuta unos 180 builds al
mes, con un consumo estimado de 1,7 kWh mensuales. La caché de dependencias y la imagen base más ligera
lo reducen un 30 %, es decir, unos **0,9 kg CO₂e/año**: una cifra marginal comparada con las 1,35 t de la
entrega de contenido, pero que conviene conocer y publicar precisamente por ser pequeña.

**Sociales.** Una tienda que carga 1,9 MB con un LCP por debajo de 2,5 s se convierte en utilizable en
redes 3G y en equipos de más de cinco años, que es un segmento real y creciente de nuestros clientes.
El módulo propio de medición significa que **ninguna cookie de terceros recoge datos de navegación de
nuestros clientes sin base jurídica clara**. La publicación de la metodología de cálculo de emisiones
es además un elemento de transparencia que nuestros clientes B2B valoran.

**De gobernanza.** Por primera vez la empresa tiene un registro de emisiones de su producto, un
procedimiento de gestión de residuos electrónicos y una metodología documentada y publicada. Eso
permite responder a las exigencias de reportabilidad ASG de los clientes corporativos y abre la puerta a
licitaciones con criterios de sostenibilidad (UD3).

### Riesgos y oportunidades

| Tipo | Riesgo u oportunidad |
|---|---|
| **Riesgo** | La conversión a WebP puede degradar la calidad visual del catálogo, especialmente en fichas de producto con mucho detalle. **Mitigación**: aplicar con calidad 82 en lugar de 100 y hacer una revisión visual con el equipo de fotografía antes de pasarlo a producción |
| **Riesgo** | La regla de subida rechazando archivos grandes requiere cambiar el flujo de trabajo del equipo de fotografía; sin formación, el equipo busca atajos y la regla se incumple. **Mitigación**: formar al equipo en septiembre e incluir la regla en el acta de entrega de cada proyecto |
| **Riesgo** | Reducir el servidor a 2 vCPU fuera de campaña podría provocar saturación en un pico puntual no previsto. **Mitigación**: configurar alerta de CPU al 70 % y documentar el procedimiento de reversión a 4 vCPU en 10 minutos |
| **Riesgo** | El *code splitting* puede introducir errores de carga diferida en rutas poco visitadas, que se escapan a las pruebas. **Mitigación**: incorporar la verificación de rutas al pipeline de GitHub Actions |
| **Oportunidad** | El ahorro de ~5.200 GB anuales reduce el coste de salida de datos y libera presupuesto para la campaña de noviembre |
| **Oportunidad** | Publicar el informe de emisiones por cliente convierte un coste operativo en un producto de valor, y habilita el acceso a **contratos públicos con criterios ASG** (UD3) |
| **Oportunidad** | El programa de donación de equipos a empresas locales abre una línea de **empleo verde** local y mejora la reputación de la empresa ante su comunidad (ODS 8 y 10) |

---

## Criterios que guían estas decisiones

| Qué hace que la decisión sea sólida | Qué la haría frágil |
|---|---|
| **La coherencia interna:** la ficha dice 12 personas y 165.000 p.v./mes; todo lo demás debe cuadrar | Copiar este ejemplo: los datos son de otra empresa |
| **Las cuentas a la vista:** «0,68 − 0,28 × 165.000 × 12 = 0,79 t» es una demostración; «reduciremos un 59 %» es una afirmación | Inventar un PUE o un factor de emisión sin decir de dónde |
| **Que las acciones sean de DAW:** conversor de imágenes, *code splitting*, caché e índices, caché de dependencias, gestión de RAEE (módulos 0612, 0613 y 0614 del ciclo) | Hablar de RAID, DNS o Active Directory: ese es el perfil de ASIR, no el tuyo |
| **La honestidad sobre el peso de cada palanca:** el CI/CD y las 187 dependencias son marginales frente al peso de página; dilo | Presentar las cinco palancas como si fueran igual de importantes |
| **El riesgo real:** «el cliente puede no aceptar» es de manual; «la regla de subida cambia el flujo del equipo de fotografía» es real | Plan desproporcionado: una empresa de 12 personas no instala su propio datacenter |
| **Un plan modesto:** 3 objetivos bien ejecutados valen más que 10 que nadie va a hacer | Indicadores sin línea base, o metas del 95 % en un trimestre |

!!! question "Sobre el número de indicadores"

    Aquí se usan **cuatro**, porque el objetivo 3 abarca dos frentes distintos (equipos y despliegue) y
    el objetivo 2 necesita su propio indicador de consultas.

    La alternativa sería **fusionar RAEE y despliegue en un único objetivo** (por ejemplo: «gestionar el
    ciclo de vida de los equipos y del pipeline») y dejar un solo indicador para ese objetivo. Lo que no
    es negociable es que **cada objetivo tenga su indicador y que los indicadores midan cosas
    distintas**.

