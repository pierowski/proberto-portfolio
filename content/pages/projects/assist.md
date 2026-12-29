---
type: ProjectLayout
title: ASSIST
colors: colors-a
date: '2026-12-11'
client: Mecoil Diagnosi Meccaniche — via DrWolf
description: >-
  Automation Spectrometric System Interface to Speed up Testing. I develop the backend orchestrator managing the 6-axis collaborative robotic arm and laboratory spectrometer workflows.
featuredImage:
  type: ImageBlock
  url: /images/project-assist.jpg
  altText: Collaborative 6-axis robotic arm handling a laboratory oil sample vial
media:
  type: ImageBlock
  url: /images/project-assist.jpg
  altText: Collaborative 6-axis robotic arm handling a laboratory oil sample vial
---

**[ASSIST](https://www.mecoil.net/tag/assist/)** (*Automation Spectrometric System Interface to Speed up Testing*) is an R&D project by **Mecoil Diagnosi Meccaniche** designed to automate and accelerate spectrometric lubricating oil testing for predictive maintenance. It combines a 6-axis collaborative robotic arm/autosampler, a **Spectroil 100** spectrometer, and AI-driven computer vision for sub-millimetric positioning and consumable verification.

## My Role

I develop the **backend orchestrator** that coordinates the robotic arm and the spectrometer throughout automated testing cycles, exposing structured APIs consumed by the operator web interface.

## Key Contributions & Architecture

* **Robotic Arm & Spectrometer Orchestration:** Core service layer coordinating batch queues, oil samples, analysis sequences, measurements, calibration routines, and sensor telemetry between the robotic arm controller and the spectrometer via typed **OpenAPI REST clients**.
* **Reliability & Scheduling:** Scheduled execution workflows, command state management, fault-tolerance policies (SmallRye Fault Tolerance), and structured operational logging to keep automated lab runs reliable.
* **Configuration & Security:** JWT-based authentication and JPA-backed authorization, user/profile management, system settings, and network configuration endpoints.
* **Operator Web Interface Integration:** Contract-first OpenAPI client generation powering the **Angular** control dashboard for batch monitoring, calibration, image verification, and tabular analysis views.

## Tech Stack

* **Backend:** Java 17, Quarkus 3, Hibernate ORM with Panache, REST Client Jackson, SmallRye OpenAPI, SmallRye JWT, SmallRye Fault Tolerance, Quarkus Scheduler
* **Data:** PostgreSQL, OpenCSV
* **Frontend Ecosystem:** Angular 17, TypeScript, Angular Material, AG Grid, RxJS
* **Tooling:** Maven, Docker, Bitbucket Pipelines, OpenAPI

---

Project page: [mecoil.net/tag/assist](https://www.mecoil.net/tag/assist/)
