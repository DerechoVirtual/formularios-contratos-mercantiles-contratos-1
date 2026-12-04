---
name: indice
description: "Índice de los 31 formularios de Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos I: índice de formularios

> Plugin `formularios-contratos-mercantiles-contratos-1` · 31 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre empresas del día a día: compraventa mercantil e internacional, suministro, transporte terrestre, marítimo y aéreo, logística, obra y servicios profesionales, consultoría, publicidad, eventos y turismo, condiciones generales de venta y cláusulas especiales.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-mercantiles-contratos-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-mercantiles`: Escritos de trámite y Comunicaciones y cartas
- `formularios-contratos-mercantiles-contratos-2`: Contratos y pactos II
- `formularios-contratos-mercantiles-contratos-3`: Contratos y pactos III

### Contratos, pactos y cláusulas (31)

| Código | Formulario | Skill |
|---|---|---|
| MER-0518 | Contrato de arrendamiento de servicios entre empresarios | `contrato-arrendamiento-servicios-entre-empresarios-mer-0518` |
| MER-0524 | Contrato de compraventa de una empresa o unidad productiva | `contrato-compraventa-empresa-unidad-productiva-mer-0524` |
| MER-0528 | Contrato de compraventa de cosa mueble con cláusulas generales | `contrato-compraventa-cosa-mueble-clausulas-generales-mer-0528` |
| MER-0529 | Contrato de compraventa internacional con consumidores | `contrato-compraventa-internacional-consumidores-mer-0529` |
| MER-0533 | Contrato de compraventa celebrado fuera del establecimiento mercantil | `contrato-compraventa-celebrado-fuera-establecimiento-mer-0533` |
| MER-0536 | Contrato de asistencia técnica para el seguimiento y control del proyecto (project monitoring) | `contrato-asistencia-tecnica-seguimiento-control-mer-0536` |
| MER-0538 | Contrato de compraventa de cosa futura | `contrato-compraventa-cosa-futura-mer-0538` |
| MER-0539 | Contrato de depósito de mercancías en almacén | `contrato-deposito-mercancias-almacen-mer-0539` |
| MER-0540 | Contrato de compraventa de negocio con arrendamiento del local | `contrato-compraventa-negocio-arrendamiento-local-mer-0540` |
| MER-0542 | Contrato de asesoría fiscal y llevanza de contabilidad | `contrato-asesoria-fiscal-llevanza-contabilidad-mer-0542` |
| MER-0544 | Contrato de compraventa internacional entre importador y exportador | `contrato-compraventa-internacional-entre-importador-mer-0544` |
| MER-0547 | Contrato de compraventa mercantil con entrega y pago aplazados (versión abreviada) | `contrato-compraventa-mercantil-entrega-pago-aplazados-mer-0547` |
| MER-0550 | Compraventa mercantil (al contado versión abreviada) (contrato) | `compraventa-mercantil-contado-version-abreviada-mer-0550` |
| MER-0565 | Contrato de auditoría de las cuentas anuales de una sociedad mercantil | `contrato-auditoria-cuentas-anuales-sociedad-mercantil-mer-0565` |
| MER-0569 | Condiciones del contrato de pasaje marítimo | `condiciones-contrato-pasaje-maritimo-mer-0569` |
| MER-0570 | Cláusulas especiales de compraventa sobre pago, garantías, representación y compra a prueba | `clausulas-especiales-compraventa-sobre-pago-garantias-mer-0570` |
| MER-0571 | Contrato de compraventa con expedición de la mercancía (versión abreviada) | `contrato-compraventa-expedicion-mercancia-version-mer-0571` |
| MER-0574 | Cláusulas habituales de los contratos de transporte marítimo de mercancías | `clausulas-habituales-contratos-transporte-maritimo-mer-0574` |
| MER-0575 | Cláusulas mínimas del contrato de viaje combinado | `clausulas-minimas-contrato-viaje-combinado-mer-0575` |
| MER-0576 | Condiciones del contrato de pasaje aéreo | `condiciones-contrato-pasaje-aereo-mer-0576` |
| MER-0580 | Contrato de depósito de mercancías en almacenes generales | `contrato-deposito-mercancias-almacenes-generales-mer-0580` |
| MER-0586 | Contrato de cesión de espacios publicitarios en un medio de difusión | `contrato-cesion-espacios-publicitarios-medio-difusion-mer-0586` |
| MER-0587 | Contrato de compraventa sujeta a prueba o ensayo previo | `contrato-compraventa-sujeta-prueba-ensayo-previo-mer-0587` |
| MER-0590 | Contrato de compraventa mercantil sobre muestras o calidad conocida | `contrato-compraventa-mercantil-sobre-muestras-calidad-mer-0590` |
| MER-0591 | Contrato de cesión de uso de un stand en un recinto ferial | `contrato-cesion-uso-stand-recinto-ferial-mer-0591` |
| MER-0592 | Condiciones generales de venta de una empresa | `condiciones-generales-venta-empresa-mer-0592` |
| MER-0594 | Contrato de alquiler de un soporte publicitario | `contrato-alquiler-soporte-publicitario-mer-0594` |
| MER-0604 | Contrato de creación y difusión de una campaña publicitaria con una agencia | `contrato-creacion-difusion-campana-publicitaria-agencia-mer-0604` |
| MER-0605 | Cláusulas de reparto de responsabilidades laborales y sociales en obra o servicios con subcontrata | `clausulas-reparto-responsabilidades-laborales-sociales-mer-0605` |
| MER-0608 | Contrato de calificación crediticia (rating) de una emisión de renta fija | `contrato-calificacion-crediticia-rating-emision-renta-mer-0608` |
| MER-0614 | Contrato de compraventa de una empresa o negocio en su conjunto | `contrato-compraventa-empresa-negocio-conjunto-mer-0614` |
