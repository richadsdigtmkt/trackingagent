---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-16
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 2
relevancia_alta: 0
tags: [GA4, consent/privacy]
---

# Novedades del sector — 2026-12-16

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (2)

### Safari elimina evento unload; fetchLater() como alternativa

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** El evento unload que algunos scripts de analytics usaban para enviar datos al cierre está siendo deprecado en Safari. Evalúa si tus implementaciones GA4/Meta Pixel dependen de unload y migra a fetchLater() o eventos de visibilidad cuando esté disponible en Safari estable.
- **Deja obsoleto:** Implementaciones que dependen exclusivamente de unload para tracking de last-click o bounce; afecta principalmente a custom events y server-side calls sin buffering.
- **Enlace:** https://ppc.land/apples-safari-preview-drops-the-unload-event-that-analytics-scripts-used/

### Microsoft cuestiona viabilidad de cookies; Ad Selection API cierra Nov 2025

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Seguimiento: Microsoft abandona su alternativa a cookies (Ad Selection API) a fin de 2025. Monitorea si propone soluciones server-side o consent-based que afecten tracking en Edge; sin cambio obligatorio inmediato en tus implementaciones GTM/GA4.
- **Enlace:** https://ppc.land/cookies-are-shaky-at-the-best-of-times-says-microsofts-ad-privacy-lead/

## Relevancia baja (0)

_Nada en esta categoria._
