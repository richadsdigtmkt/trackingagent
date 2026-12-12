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

### GA4 segmenta clics de búsqueda IA sin atribuir eventos posteriores

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** GA4 ahora aísla tráfico desde búsqueda IA (vinculado a Search Console desde mayo 2026) en datos de página/país/dispositivo, pero sin sesiones ni eventos clave. Revisar dashboards de atribución y verificar si esta segmentación afecta KPIs de conversión en clientes con alto tráfico desde búsqueda IA.
- **Enlace:** https://ppc.land/google-analytics-shows-ai-search-clicks-but-not-what-visitors-did-next/

### GA4 deduplicación de compras entre tags y uploads por transaction ID

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** GA4 ahora deduplica automáticamente compras cuando llegan por múltiples rutas (tags + server uploads) usando transaction ID y timestamp. Verifica si afecta a tu setup de server-side tracking y CRM uploads; revisa el estado beta en la documentación oficial antes de dar por sentado el comportamiento.
- **Deja obsoleto:** No obsoleta prácticas previas, pero simplifica la necesidad de deduplicación manual en implementaciones híbridas tag + server-side.
- **Enlace:** https://ppc.land/google-analytics-drops-duplicate-purchases-across-tags-and-uploads/

### Italia: IP log no prueba consentimiento; multas por email de proveedores

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Las IP logs no son válidas como prueba de consentimiento en Italia (GPDP). Si compras listas de email, eres responsable de verificar que el consentimiento sea legítimo antes de usarlas; revisar políticas de proveedores y documentación de consentimiento.
- **Enlace:** https://ppc.land/wall-street-english-fined-eur25-000-over-emails-its-suppliers-sent/

## Relevancia baja (3)

### Investigación canadiense a Spring Financial por prácticas de reseñas

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Caso regulatorio sobre consentimiento y prácticas comerciales engañosas en Canadá. No afecta directamente implementación de tracking ni consent mode en DACH/España/UK.
- **Enlace:** https://ppc.land/spring-financial-faces-canadian-probe-over-gift-cards-for-positive-reviews/

### Vivaldi radio: servicio sin algoritmo ni tracking de escucha

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Es un producto de radio (Vivaldi) que no requiere cuenta ni tracking propio, pero las emisoras pueden setear cookies. No afecta a GTM/GA4/Meta Pixel ni compliance en DACH/UK/España.
- **Enlace:** https://ppc.land/vivaldi-hands-listeners-the-dial-over-2-600-stations-no-algorithm/

### Amazon Ads clarifica estructura de fees en reportes (Ads Agent, audience)

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Cambio administrativo en transparencia de reportes de Amazon Ads. Revisar si afecta a clientes con cuentas activas en plataforma, pero no impacta implementación de tracking GTM/GA4/Meta.
- **Enlace:** https://ppc.land/amazons-fee-report-guides-now-spell-out-ads-agent-and-audience-fees/
