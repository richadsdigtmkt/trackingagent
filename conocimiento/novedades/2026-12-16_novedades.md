---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-16
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 3
relevancia_alta: 0
tags: [GA4, Meta Pixel, server-side, QA, consent/privacy]
---

# Novedades del sector — 2026-12-16

- **Con novedades hoy:** ObservePoint Blog, PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (2)

### Safari elimina evento unload: fetchLater() es la alternativa para analytics

- **Fuente:** PPC Land · **Area:** GA4, Meta Pixel, server-side
- **Implicacion:** El evento unload dejará de funcionar en Safari (timing desconocido). Revisar GA4 y pixel implementations que dependan de unload; evaluar migración a fetchLater() o Beacon API para garantizar envío de datos en salida de página.
- **Deja obsoleto:** Implementaciones de analytics que usan unload event para tracking de salida quedarán obsoletas en Safari.
- **Enlace:** https://ppc.land/apples-safari-preview-drops-the-unload-event-that-analytics-scripts-used/

### Microsoft Ad Selection API: Edge trial finaliza nov 2025, alternativa post-cookie

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Seguir evolución de Ad Selection API como alternativa viable a cookies de terceros. No es cambio inmediato pero afecta roadmap de tracking post-cookie en Edge. Monitorizar si genera tráfico significativo en DACH/Spain/UK.
- **Enlace:** https://ppc.land/cookies-are-shaky-at-the-best-of-times-says-microsofts-ad-privacy-lead/

## Relevancia baja (1)

### Criptografía post-cuántica: NSA aconseja migración futura

- **Fuente:** ObservePoint Blog · **Area:** QA
- **Implicacion:** Aviso de planificación a largo plazo sobre seguridad de comunicaciones. No requiere acción inmediata en implementaciones de tracking; relevante solo si tu infraestructura gestiona datos sensibles con requerimientos de seguridad de alto nivel.
- **Enlace:** https://www.observepoint.com/blog/post-quantum-cryptography-for-websites/
