---
type: ProjectLayout
title: Why Only White
colors: colors-a
date: '2026-09-30'
client: Why Only White (WOW) — via DrWolf
description: >-
  Spatial Augmented Reality platform that transforms physical products into interactive phygital assets. I manage the backend for asset management and real-time multi-client coordination.
featuredImage:
  type: ImageBlock
  url: /images/project-whyonlywhite.jpg
  altText: Spatial Augmented Reality projection mapping onto a minimalist white 3D object
media:
  type: ImageBlock
  url: /images/project-whyonlywhite.jpg
  altText: Spatial Augmented Reality projection mapping onto a minimalist white 3D object
---

**[Why Only White (WOW)](https://www.whyonlywhite.com/)** is an innovative startup and official spin-off of the Politecnico di Milano specializing in **Spatial Augmented Reality (SAR)**. Their projection-based platform recognizes 3D physical objects and projects real-time colors, textures, patterns, and aesthetic variations directly onto them—no headsets or glasses required—accelerating design workflows and reducing physical prototyping waste across fashion, interior design, packaging, and HMI.

## My Role

I am currently responsible for the **backend platform** powering **asset management** and **real-time coordination across connected clients**, collaborating closely with the frontend and hardware/projection ecosystem.

## Key Contributions & Architecture

* **Asset & Domain Management:** REST APIs for managing companies, products, 3D assets, materials, textures, animations, prototypes, documents, tags, and prototype step workflows.
* **Collaborative Sessions & Client Coordination:** Session lifecycle and state transitions, collaborative whiteboard/annotation flows, participant management, and real-time synchronization between connected clients.
* **Asynchronous Messaging & Real-Time Delivery:** Event-driven communication built on **ActiveMQ Artemis** with a dedicated consumer service bridging messages over **WebSocket / STOMP** to keep frontend clients in sync.
* **Data Persistence & Search:** Relational persistence with **PostgreSQL**, Spring Data JPA, and **Hibernate Envers** auditing, paired with **Elasticsearch** indexing and reporting services.
* **Frontend Integration & Ecosystem:** Contract-first OpenAPI integration supporting the **Angular** web application and its interactive **Three.js** 3D viewer, alongside security, role-based access control, and audit logging.

## Tech Stack

* **Backend:** Java 17, Spring Boot 3, Spring Security, Spring Data JPA, Hibernate Envers, OpenAPI / Springdoc
* **Messaging & Realtime:** ActiveMQ Artemis, WebSocket, STOMP (dedicated Java consumer service)
* **Data & Search:** PostgreSQL, Elasticsearch
* **Frontend Ecosystem:** Angular, TypeScript, Three.js, RxJS, SockJS / STOMP
* **Infrastructure & Tooling:** Docker, Maven, GitHub Actions

---

Official website: [whyonlywhite.com](https://www.whyonlywhite.com/)
