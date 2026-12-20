# SIRHA · Sistema de Reasignación de Horarios Académicos

> ⚠️ Estado: ***FINALIZADO*** Versión académica

**Solicitudes de cambio de materia y de grupo para la Escuela Colombiana de Ingeniería**

Los estudiantes piden cambios de materia o de grupo y la decanatura los revisa, aprueba o rechaza en un mismo sistema.

## El problema

Cada semestre los estudiantes necesitan cambiar de materia o de grupo, y la decanatura tiene que revisar cada solicitud contra los grupos abiertos y los prerrequisitos de las materias.

## La propuesta

SIRHA reúne esas solicitudes: el estudiante las crea y sigue su estado, y la decanatura las recibe, las aprueba o las rechaza, y gestiona los planes de estudio, las materias y sus grupos.

## Arquitectura

```mermaid
flowchart LR
    U[Estudiante o decanatura] --> FE[SIRHA-FrontEnd]
    FE -->|REST con JWT| BE[SIRHA-BackEnd]
    BE --> BD[(MongoDB)]
```

Un frontend y una API monolítica. El código del frontend está en la rama `develop` de [SIRHA-FrontEnd](https://github.com/LeanCode-DOSW/SIRHA-FrontEnd/tree/develop); la API incluye Docker, manifiestos de Kubernetes y flujos de CI/CD.

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Roles

| Rol | Qué puede hacer |
|---|---|
| Estudiante | Inscribirse en grupos, pedir cambios de materia o de grupo y consultar sus solicitudes |
| Decanatura | Recibir, aprobar o rechazar solicitudes; gestionar planes de estudio, materias y grupos; registrar estudiantes y decanos |
| Administrador | Lo mismo que la decanatura, y además registrar administradores |

## Limitaciones conocidas

- El frontend nunca se unió a `main`: el código está en `develop` y en `feature/prisma_db`.
- Los despliegues en Vercel ya no están activos (verificado el 2026-12-20).

## Material del proyecto

- **Prototipo:** [Figma](https://www.figma.com/design/TKNUp84l1RozukfoyXDn3s/SHIRA?node-id=0-1)

## Autores

PABLO ANDRÉS MELO GARCÍA  
* [ANDRÉS FELIPE CARDOZO MARTÍNEZ](https://github.com/Andrew7480)
* [JUAN CAMILO CRISTANCHO VELÁSQUEZ](https://github.com/CamilowGod4564)
* [JACOBO DÍAZ ALVARADO](https://github.com/Jacobo2025)
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* [JUAN DIEGO RODRÍGUEZ VELÁSQUEZ](https://github.com/JuanDiegoRV)
* [JUAN DAVID SILVA CAMACHO](https://github.com/JuanSilvaaa)

Desarrollo y Operaciones Software (DOSW-1 LEC y DOSW-101 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios en Ingeniería de Software y Ciencias de la Computación  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2025-2
