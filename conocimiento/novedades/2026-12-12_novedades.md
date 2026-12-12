---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-12
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 6
relevancia_alta: 0
tags: [GA4, consent/privacy, otros]
---

# Novedades del sector — 2026-12-12

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (3)

### GA4 segmenta clics desde AI Search pero sin sesiones ni eventos

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** Google Analytics ahora reporta tráfico de AI Search (Google) como datos aislados sin vinculación a comportamiento posterior. Revisa tus reportes GA4 desde mayo 2026: identifica ese tráfico y reconfigura atribución/funnel si necesitas medir conversiones post-clic desde AI Search.
- **Deja obsoleto:** Los modelos de atribución multi-touch convencionales no capturan el journey completo desde AI Search; reportes de sesiones estándar pueden infravalorizar este canal.
- **Enlace:** https://ppc.land/google-analytics-shows-ai-search-clicks-but-not-what-visitors-did-next/

### GA4 deduplicación de compras: CRM y server uploads ahora usan transaction ID

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** GA4 ya deduplica compras entre tags y uploads de servidor/CRM usando transaction ID (mantiene timestamp más antiguo). Revisa si tus implementaciones multi-fuente (web tag + server-side + CRM) reportan números correctos; la feature sigue en beta, confirma disponibilidad en tu propiedad.
- **Deja obsoleto:** Obsoleta: contar manualmente duplicados en GA4 cuando se combinen web tags con server-side tracking o CRM uploads.
- **Enlace:** https://ppc.land/google-analytics-drops-duplicate-purchases-across-tags-and-uploads/

### Italia: IP logs no prueban consentimiento en email marketing

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** El regulador italiano rechaza logs de IP como prueba de consentimiento para email marketing. Revisa tus procesos de verificación de consent en campañas de email/SMS y asegura documentación explícita de opt-in; afecta si compras listas o trabajas con proveedores en DACH/EU.
- **Deja obsoleto:** Usar logs de IP como única prueba de consentimiento para marketing directo
- **Enlace:** https://ppc.land/wall-street-english-fined-eur25-000-over-emails-its-suppliers-sent/

## Relevancia baja (3)

### Investigación canadiense a fintech por reviews fraudulentos

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Caso regulatorio aislado de una fintech canadiense sin impacto en infraestructura de tracking. No requiere acción inmediata para implementaciones DACH/España/UK.
- **Enlace:** https://ppc.land/spring-financial-faces-canadian-probe-over-gift-cards-for-positive-reviews/

### Vivaldi radio: plataforma sin algoritmo ni tracking de audición

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Es un servicio de radio (no plataforma publicitaria). No genera cambios en GTM, GA4, Meta Pixel ni consent mode. Relevante solo si cliente es broadcaster que usa Vivaldi.
- **Enlace:** https://ppc.land/vivaldi-hands-listeners-the-dial-over-2-600-stations-no-algorithm/

### Amazon Ads clarifica desglose de tarifas en reportes

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Amazon ha mejorado la transparencia de reportes separando tarifas de Ads Agent y audience. No afecta implementación de tracking ni consent mode en DACH/España/UK.
- **Enlace:** https://ppc.land/amazons-fee-report-guides-now-spell-out-ads-agent-and-audience-fees/
