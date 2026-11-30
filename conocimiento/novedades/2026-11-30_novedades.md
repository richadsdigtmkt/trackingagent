---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-11-30
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 9
relevancia_alta: 1
tags: [GA4, consent/privacy, otros]
---

# Novedades del sector — 2026-11-30

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (1)

### Demanda contra Royal Caribbean por rastreo post-rechazo de cookies

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Caso legal que evidencia que cargar trackers ANTES del consentimiento (incluso si se rechazan) expone a sanciones. Revisar implementación de Consent Mode v2 y asegurar que Meta, Google, TikTok no se disparen hasta post-consentimiento explícito.
- **Deja obsoleto:** Implementaciones que cargan píxeles/tags sin esperar consentimiento previo quedan legalmente insostenibles en DACH/España/UK.
- **Enlace:** https://ppc.land/royal-caribbean-sued-for-tracking-website-visitors-who-rejected-cookies/

## Relevancia media (7)

### ECPA 1986: base legal para demandas contra pixel tracking

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Es contexto regulatorio para litigios de tracking en US, pero no cambia implementación técnica. Monitorear si afecta clientes con audiencias US o socios con exposición legal.
- **Enlace:** https://ppc.land/electronic-communications-privacy-act/

### Límites de retención de datos: GDPR vs ventanas de plataforma

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Conocer que GA4 y Google Ads retienen datos 37 meses máximo y que GDPR impone limites adicionales es crítico para compliance. Revisar políticas de retención en implementaciones actuales y documentar ciclos de eliminación.
- **Enlace:** https://ppc.land/data-retention/

### Google Ads: Conversions with Cart Data para tracking de productos

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** Feature nativo de Google Ads que enriquece eventos de compra con detalles de items, precios y cantidades. Implementable vía GTM/GA4 si ya tienes ecommerce tracking; revisa si tus conversiones actuales incluyen esta información y si compensa el setup adicional.
- **Enlace:** https://ppc.land/conversions-with-cart-data/

### Meta podría enfrentar prohibición en Holanda si no resuelve privacidad de Ray-Bans

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Sentencia esperada en diciembre sobre grabación de terceros sin consentimiento en gafas Meta. Monitorear el fallo para anticipar restricciones en DACH/UK sobre tracking visual y consentimiento de bystanders.
- **Enlace:** https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/

### CNIL solicita datos sobre impacto de regla de tracking de email

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Francia (CNIL) recopila métricas de impacto de su norma de tracking de email a través de reportes vencimiento 3 dic. Conviene monitorear si esto genera cambios normativos que afecten implementaciones de tracking en DACH/ES/UK.
- **Enlace:** https://ppc.land/seven-months-into-its-email-tracking-rule-cnil-asks-marketers-what-it-cost/

### AccuWeather demandada por rastrear tras rechazar cookies

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Sentencia sobre banner roto que sigue rastreando después de Reject All expone riesgo legal real. Revisar que tus implementaciones de consent mode y pixel firing respeten decisiones de usuario en GTM/GA4/Meta.
- **Enlace:** https://ppc.land/accuweather-faces-lawsuit-claiming-it-tracked-visitors-who-rejected-cookies/

### Australia multa por emails a clientes antiguos: límite de retención de consentimiento

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Aclaración regulatoria sobre cuánto tiempo es válido un consentimiento histórico para contactar (el caso sugiere >13 años es excesivo). Revisar políticas de retención de datos y ventanas de recontacto en Australia; aplicable indirectamente a DACH/UK si opera allí.
- **Enlace:** https://ppc.land/australian-regulator-fines-spintel-653-400-for-spamming-former-customers/

## Relevancia baja (1)

### Google Shopping: etiquetas de anotación de conversiones

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Feature cosmética de Google Shopping que enriquece el anuncio con señales de popularidad (1K+ compraron recientemente). No afecta implementación de tracking ni consent mode; es un añadido visual opcional en merchant feed.
- **Enlace:** https://ppc.land/conversion-annotations/
