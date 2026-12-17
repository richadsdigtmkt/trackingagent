---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-17
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 10
relevancia_alta: 0
tags: [GA4, consent/privacy, otros, server-side]
---

# Novedades del sector — 2026-12-17

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (5)

### Amazon DSP reporta rechazos de anuncios a nivel de pixel/segundo

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Amazon expone datos granulares de rechazos de ads (DSP + sponsored) a software de anunciantes. Útil para debugging de campañas, pero no es cambio de política de tracking o consent que afecte GTM/GA4/pixels. Monitorear si afecta atribución en server-side.
- **Enlace:** https://ppc.land/amazon-now-tells-advertisers-software-which-publishers-rejected-an-ad/

### Safari 27.3 permite cookies más allá de 7 días en dominios Google

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Google obtiene trato especial en Safari mientras otros sitios siguen limitados. Monitorea si Safari extiende esta excepción a otras plataformas de tracking; podría afectar duraciones de sesión en GA4 y Meta Pixel en tráfico Safari.
- **Enlace:** https://ppc.land/safari-27-3-lifts-a-7-day-cookie-cap-for-google-com-subdomains/

### Amazon migra de Conversions API a Events API para ventas fuera de plataforma

- **Fuente:** PPC Land · **Area:** server-side
- **Implicacion:** Amazon está reemplazando su Conversions API con Events API para trackear ventas off-Amazon en US y UK. Revisa si tienes implementaciones con Conversions API y planifica migración; audiences se deben reconstruir.
- **Deja obsoleto:** Amazon Conversions API para off-Amazon sales queda deprecada (sin fecha de fin anunciada, pero guías ya no la recomiendan)
- **Enlace:** https://ppc.land/amazons-help-pages-drop-the-conversions-api-for-its-events-api/

### Google reembolsa a usuarios de YouTube Premium en Polonia por cambios de precio sin consentimiento explícito

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Precedente regulatorio en DACH/UE sobre consentimiento explícito para cambios de precio. Revisa si tus clientes con YouTube Premium o servicios de suscripción en Polonia/UE necesitan reforzar flujos de consentimiento affirmative.
- **Deja obsoleto:** Implementaciones de consentimiento basadas en 'silencio es consentimiento' quedan bajo presión regulatoria en mercados DACH/UE.
- **Enlace:** https://ppc.land/silence-isnt-consent-google-repays-polish-youtube-premium-users-pln-33m/

### GA4 pierde atribución de tráfico desde plataformas (Claude, Vimeo, Twitch)

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** GA4 está subcreditando o no atribuyendo tráfico desde ciertas fuentes (Claude, Vimeo, Twitch, Slack). Revisar UTM params, session management y cross-domain tracking; verificar si es falta de parámetros o limitación de GA4 con referrers no estándar.
- **Enlace:** https://ppc.land/claude-sent-63-visits-google-analytics-credited-none-of-them/

## Relevancia baja (5)

### LinkedIn lanza tiers pagos para seguimiento de posts ejecutivos

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Cambio en la plataforma de LinkedIn que afecta a tracking de contenido ejecutivo, pero no impacta directamente en GTM, GA4, Meta Pixel, server-side o consent mode. Monitorear si afecta a estrategias de attribution en LinkedIn Ads.
- **Enlace:** https://ppc.land/linkedins-paid-page-tiers-rank-executives-posts-then-sell-ads-on-them/

### App Store: suscripciones compartidas por asientos desde dic 14

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Afecta solo a apps con modelo de suscripción grupal en App Store. No impacta tracking de conversión en web ni infraestructura GTM/GA4/Pixel; relevante si cliente tiene app con este modelo y necesita trackear ingresos por asiento.
- **Enlace:** https://ppc.land/one-pays-up-to-99-join-app-store-subscriptions-now-sell-by-the-seat/

### UK regulación IA: guardrails para startups, sin impacto directo en tracking

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Noticia sobre política de IA en servicios públicos británicos. No afecta directamente implementaciones de GTM, GA4, Meta Pixel o consent mode en DACH/España/UK a corto plazo.
- **Enlace:** https://ppc.land/burnham-promises-a-human-to-fix-ai-mistakes-in-britains-public-services/

### Holanda: límite de 3 llamadas/día y restricciones telemarketing

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Afecta solo a campañas de telemarketing directo en Holanda (no tracking/conversion). Verificar compliance en clientes NL con estrategias de outbound calling, pero no impacta GTM, GA4 ni pixels.
- **Enlace:** https://ppc.land/dutch-ad-code-bans-telemarketing-calls-after-5pm-on-new-years-eve/

### Polonia multa a lender por dark patterns en UX; sin impacto directo en tracking

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Caso de enforcement de UX deceptiva (dark patterns), no de tracking o consent. Monitorea si afecta políticas de disclosure de costos en ads/landing pages, pero no requiere cambios inmediatos en GTM, GA4 o Pixel.
- **Enlace:** https://ppc.land/poland-fines-kredytok-lender-pln-31-5m-over-costs-borrowers-never-heard/
