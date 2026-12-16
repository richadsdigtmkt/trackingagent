---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-16
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 1
relevancia_alta: 0
tags: [GA4]
---

# Novedades del sector — 2026-12-16

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (1)

### Safari elimina evento unload; fetchLater() como alternativa para analytics

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** El evento unload que usaban scripts de analytics para enviar datos al abandonar página dejará de funcionar en Safari. Revisar implementaciones de GA4 y Meta Pixel que dependan de unload; evaluar migración a fetchLater() o sendBeacon(). Impacto gradual: cambio en preview, fecha de producción aún desconocida.
- **Deja obsoleto:** Implementaciones de analytics que se basan exclusivamente en el evento unload para capturar datos de salida de página.
- **Enlace:** https://ppc.land/apples-safari-preview-drops-the-unload-event-that-analytics-scripts-used/

## Relevancia baja (0)

_Nada en esta categoria._
