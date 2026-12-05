# 09 — BPM, SOA Y CALIDAD

## IDEA CENTRAL

**BPM** define y gestiona los procesos de negocio; **SOA** los implementa como servicios desacoplados; **calidad** asegura que todo eso cumpla requisitos y mejore continuamente. Tres capas del mismo problema: qué hacer, cómo ejecutarlo y cómo garantizar que sirva.

## 9.1 BPM

**Business Process Management**: disciplina para gestionar sistemáticamente los procesos de negocio y mejorar eficiencia, calidad y agilidad.

- **iBPM**: incorpora IA, analítica avanzada y RPA.
- **BPMN**: notación estándar para modelar procesos (y servicios web).

**Elementos de BPMN:**

| Grupo | Elementos |
|---|---|
| Objetos de flujo | Activity, Event, Gateway |
| Objetos de conexión | Sequence Flow, Message Flow, Association |
| Swimlanes | Pool, Lane |
| Artefactos | Data Object, Group, Annotation |

**Beneficios:** elimina duplicados, reduce errores/tiempos, asegura reglas, garantiza SLA y facilita el cambio.

## 9.2 MDA

**Model Driven Architecture** (OMG): desarrollar a partir de modelos, separando negocio y tecnología.

| Nivel | Foco |
|---|---|
| **CIM** | Negocio: procesos, reglas, flujo. |
| **PIM** | Software independiente de plataforma: casos de uso, UML, requisitos, arquitectura lógica. |
| **PSM** | Plataforma real: base de datos, API, arquitectura física. |

## 9.3 SOA

**Service-Oriented Architecture**: modelo de diseño que organiza el sistema en **servicios independientes, reutilizables y con interfaces definidas**, que se comunican por protocolos estándar.

**Tres conceptos centrales:**

1. **Servicios**: funcionalidad de negocio autocontenida.
2. **Interoperabilidad vía ESB**: bus que conecta sistemas y tecnologías.
3. **Acoplamiento débil**: reduce dependencias y fallos en cascada.

SOA **no es** una tecnología, producto, protocolo ni estándar: es un modelo de referencia. Los **web services** son una forma técnica de implementarlo (XML, SOAP, WSDL, BPEL).

**Ventajas:** integra aplicaciones heterogéneas, flexibilidad, interoperabilidad, reutilización, independencia de plataforma.

**Infraestructura:**

| Componente | Función |
|---|---|
| **ESB** | Intercambio de mensajes. |
| **Registry** | Información y localización de servicios. |
| **Broker** | Conecta servicios requeridos por el proceso. |
| **Workflow engine** | Orquesta el proceso, incluidas tareas humanas. |
| **Supervisor** | Monitorea SLA y ejecución. |

**Retos:** seguridad, datos en distintas bases, auditoría y cultura.

## 9.4 BPM + SOA

1. **Identificación**: del modelo BPMN se identifican actividades que serán servicios.
2. **Secuencia**: se conectan por el ESB.
3. **Orquestación**: el motor de workflow coordina servicios, eventos, decisiones y errores.

**BPM define qué hace el proceso; SOA implementa cómo se ejecuta.**

## 9.5 MICROSERVICIOS Y DEVOPS

- **Microservicios**: aplicación como conjunto de servicios pequeños, cada uno en su proceso, con comunicación liviana.
- **Kubernetes**: orquesta contenedores (deploy, scaling, gestión).
- **Docker**: plataforma de contenedores.
- **DevSecOps**: integra seguridad en todo el ciclo de desarrollo y operaciones.

## 9.6 CALIDAD

**Calidad:** cumplimiento de requisitos/objetivos del cliente. Implica comprender requisitos, recursos y planificar para un resultado aceptable con eficiencia económica.

**Evolución:**

1. Inspección.
2. Aseguramiento.
3. Calidad total.
4. Mejora continua.
5. Reingeniería y calidad total.

**ISO 9001:** enfoque basado en procesos para aumentar la satisfacción del cliente; comprender requisitos, pensar en valor, medir desempeño y mejorar.

**Normalización:** formular y aplicar reglas para una actividad, con beneficio y economía óptima.
**Norma:** documento consensuado y aprobado por organismo reconocido.
**Certificación:** auditoría independiente que verifica conformidad.

## 9.7 IMPLANTAR ISO 9001 (8 PASOS)

1. Designar responsable de calidad.
2. Definir objetivos de calidad.
3. Evaluar el trabajo actual.
4. Definir el **POPAR** (Procedimientos, Operaciones, Personal, Adiestramiento, Recursos).
5. Elaborar plan de documentación.
6. Implantar el sistema.
7. Confeccionar manual de calidad.
8. Controlar y mejorar.

**Mnemotecnia:** **DEEPPIMC** (Designar, Establecer, Evaluar, Popar, Plan, Implantar, Manual, Controlar).

**Requisitos:** procedimientos escritos, seguridad documental, eficiencia técnica y evaluación con indicadores.

## TRAMPAS

- BPM no es un software: es una disciplina.
- BPMN no es un proceso: es una notación.
- SOA no es microservicios; SOA suele apoyarse en ESB, microservicios no.
- SOA no es un producto que se compra.
- Calidad no es “lujo”: es cumplir requisitos.
- Certificar no es lo mismo que normalizar.
