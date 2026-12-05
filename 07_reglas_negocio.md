# 07 — REGLAS DEL NEGOCIO

## IDEA CENTRAL

Las reglas del negocio son el **orden explícito** que permite a la organización decidir y actuar de forma consistente. Deben estar separadas de los procesos para poder cambiar sin rediseñar todo.

## 7.1 DEFINICIÓN

Expresión concreta que:

- Regula conductas y decisiones.
- Define condiciones, restricciones u obligaciones.
- Tiene un motivo y una consecuencia si no se cumple.
- Permite actuar de forma consistente.

**Ejemplos:**

- “Un cliente al que se le factura más de $1.000.000 al año es tipo A.” (clasificación)
- “A los clientes tipo A se les aplica 10 % de descuento en pedidos > $300.000.” (decisión/acción)

Ambas pueden automatizarse: son **mecánicas**.

## 7.2 CLASIFICACIÓN

**Por forma de expresión:**

| Tipo | Qué es |
|---|---|
| **Textual** | Lenguaje natural; requiere interpretación humana. |
| **Mecánica** | Formalizada; puede ejecutarla un sistema. |

**Por documentación:**

| Tipo | Dónde está |
|---|---|
| **Explícita** | Políticas, procedimientos, manuales, normativas. |
| **Implícita** | Cultura, hábitos, conocimiento tácito. |

Las implícitas dificultan consistencia, control y auditoría. Por eso hay que identificarlas y formalizarlas.

## 7.3 INDEPENDENCIA REGLAS-PROCESOS

Separar reglas de procesos permite:

- **Cambios funcionales**: cambia una regla (homeostasis).
- **Cambios estructurales**: cambia el proceso (morfogénesis).

Si cada cambio de política obligara a rediseñar el proceso, la organización perdería adaptabilidad.

## 7.4 DICCIONARIO DE REGLAS

Atributos mínimos:

- Nombre.
- Descripción.
- Tipo (textual/mecánica).
- Proceso donde interviene.
- Categoría/familia.
- Condiciones de aplicación.
- Naturaleza (explícita/implícita).

Sirve para trazabilidad, coherencia, mantenimiento, auditoría y evitar duplicados/contradicciones.

## 7.5 BRMS

**Business Rules Management System**: herramienta para centralizar y gestionar reglas.

Funciones:

- Centralizar reglas.
- Editar sin tocar código.
- Versionar cambios.
- Automatizar decisiones.
- Evitar reglas ocultas en sistemas o personas.

Ejemplo: **Drools**.

## 7.6 RMM (RULE MATURITY MODEL)

| Nivel | Estado |
|---|---|
| 0 | Reglas ocultas en documentos, sistemas o personas. |
| 1 | Primera identificación separada del código. |
| 2 | Reglas documentadas y mantenibles. |
| 3 | Reglas estandarizadas, con coherencia y control. |
| 4 | Reglas usadas en análisis y simulación. |
| 5 | Gestión proactiva; reglas como activo estratégico. |

El RMM muestra el paso de “nadie sabe dónde están” a “son visibles, controladas y estratégicas”.

## 7.7 RELACIÓN CON EL SISTEMA

Para entender un sistema no alcanza la estructura: también hay que estudiar su **organización**, que en organizaciones humanas se expresa en las reglas. Las reglas son la manifestación del orden que permite actuar coherentemente.

## TRAMPAS

- Regla implícita no es “regla que no existe”: existe y condiciona.
- Regla textual no es automática; requiere interpretación.
- Regla mecánica debe ser formalizable y ejecutable.
- Reglas y procesos deben poder cambiar por separado.
- Un BRMS no piensa: ejecuta reglas definidas.
