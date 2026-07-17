# AS400 / RPG Fundamentals

Documentación estructurada de mi experiencia real en sistemas bancarios core sobre IBM i (AS400) — desde los fundamentos arquitectónicos hasta las versiones modernas de RPG, con comparación directa hacia arquitectura de software actual.

## Por qué existe este repositorio

La mayoría de arquitectos backend solo saben construir sistemas nuevos desde cero. Este repositorio documenta el otro lado, igual de crítico y mucho más escaso: entender y modernizar sistemas legacy que sostienen operaciones bancarias reales desde hace décadas.

## Contenido

- [01 - Arquitectura AS400/IBM i](./01-arquitectura-as400) — object-based architecture, single-level storage, qué la hace fundamentalmente distinta
- [02 - RPG II](./02-rpg-ii) — los orígenes, formato fijo columnar
- [03 - RPG III](./03-rpg-iii) — el ciclo de programa RPG
- [04 - RPG IV / RPGLE](./04-rpg-iv-rpgle) — formato libre inicial, subprocedimientos
- [05 - Free-Form RPGLE](./05-free-form-rpgle) — la sintaxis moderna vigente hoy
- [06 - SQL RPGLE](./06-sql-rpgle) — SQL embebido dentro de RPG
- [07 - DDS: archivos físicos y lógicos](./07-dds-archivos-fisicos-logicos) — el "modelo de datos" de AS400
- [08 - DSPF: pantallas 5250](./08-dspf-pantallas-5250) — diseño de interfaces de usuario
- [09 - CL (Control Language)](./09-cl-control-language) — el "shell scripting" de AS400
- [10 - Data Queues](./10-data-queues-mq) — mensajería asíncrona nativa de IBM i
- [11 - Comparación con arquitectura moderna](./11-comparacion-arquitectura-moderna) — el puente conceptual explícito hacia Java/Spring/microservicios

## Proyectos integradores

- [01 - Sistema de inventario RPGLE completo](./proyectos-integrados/01-inventario-rpgle-completo) — DDS + pantalla 5250 + CL + lógica de negocio en Free-Form RPGLE con SQL embebido, de punta a punta.
- [02 - Data Queues: productor/consumidor](./proyectos-integrados/02-data-queues-productor-consumidor) — mensajería asíncrona en RPG, el equivalente legacy directo a RabbitMQ/Kafka.

## Proyecto relacionado

Ver [legacy-bridge](https://github.com/Juan-Marquez-Dev/legacy-bridge) — donde estos conceptos se aplican en un proyecto real de modernización AS400/RPG → Java/Spring Boot, y [java-backend-learning-journal](https://github.com/Juan-Marquez-Dev/java-backend-learning-journal) para el lado moderno del mismo proceso.
