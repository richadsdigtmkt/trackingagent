---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-12-17
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 10
relevancia_alta: 1
tags: [GA4, consent/privacy, otros, server-side]
---

# Novedades del sector — 2026-12-17

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (1)

### GA4 pierde atribución de tráfico desde plataformas (Claude, Vimeo, Twitch, Slack)

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** GA4 no está rastreando correctamente visitas desde fuentes específicas (21% de sesiones no atribuidas). Revisar UTM parameters, dominio referrer tracking y configuración de sesiones en GA4; validar si el problema es implementación o limitación de GA4.
- **Enlace:** https://ppc.land/claude-sent-63-visits-google-analytics-credited-none-of-them/

## Relevancia media (4)

### Amazon DSP reporta rechazos de anuncios a nivel de pixel/segundo

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Amazon expone datos granulares de rechazos de ads a través de API DSP (10 ads/call). Útil para debugging y optimización de campañas, pero no afecta directamente GTM/GA4/Meta Pixel ni consent mode. Monitorea si tus clientes usan Amazon DSP y necesitan integrar estos datos en dashboards de conversion tracking.
- **Enlace:** https://ppc.land/amazon-now-tells-advertisers-software-which-publishers-rejected-an-ad/

### Safari 27.3 levanta límite de 7 días para cookies en subdominos google.com

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Google obtiene excepción en Safari para cookies de tracking en sus subdominos (analytics, ads, etc.), mientras otros sitios siguen limitados a 7 días. Monitorea si esta excepción se expande a otros actores (Meta, etc.) y ajusta estrategia de first-party data collection.
- **Enlace:** https://ppc.land/safari-27-3-lifts-a-7-day-cookie-cap-for-google-com-subdomains/

### Amazon migra a Events API: Conversions API deprecada en US/UK

- **Fuente:** PPC Land · **Area:** server-side
- **Implicacion:** Amazon ha reemplazado su Conversions API por Events API (500 eventos/call) en guías US/UK. Revisar si tus clientes usan tracking de ventas fuera-Amazon; migrar antes de que se retire Conversions API (sin fecha anunciada aún) y reconstruir audiences.
- **Deja obsoleto:** Conversions API de Amazon para off-Amazon events (metodología de implementación queda obsoleta)
- **Enlace:** https://ppc.land/amazons-help-pages-drop-the-conversions-api-for-its-events-api/

### Google reembolsa a usuarios de YouTube Premium en Polonia por cambios de precio sin consentimiento explícito

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Precedente regulatorio en DACH/UE sobre validez del consentimiento tácito en cambios de términos. Revisar si tus implementaciones de consent mode en Polonia/UE distinguen entre silent consent (inválido) vs. explicit opt-in para cambios materiales de servicio.
- **Deja obsoleto:** Implementaciones que confían en 'silencio como consentimiento' para cambios de precio o términos en mercados DACH/Polonia quedan bajo riesgo legal; requieren confirmación explícita.
- **Enlace:** https://ppc.land/silence-isnt-consent-google-repays-polish-youtube-premium-users-pln-33m/

## Relevancia baja (5)

### LinkedIn introduce tiers de pago con tracking de posts ejecutivos

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Cambio en modelo de negocio de LinkedIn (plataforma de social ads), no afecta directamente implementación de GTM, GA4, Meta Pixel o consent mode. Monitorear si LinkedIn introduce nuevas APIs de tracking para clientes premium, pero por ahora es ruido de producto.
- **Enlace:** https://ppc.land/linkedins-paid-page-tiers-rank-executives-posts-then-sell-ads-on-them/

### App Store: suscripciones por asientos desde dic 14, impacto mínimo en tracking

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Cambio de modelo de venta en App Store (grupo paga, hasta 99 usuarios). Solo afecta si rastreak ingresos de apps con este modelo; requiere mapeo de new SKU/event en GA4 o Meta si aplica.
- **Enlace:** https://ppc.land/one-pays-up-to-99-join-app-store-subscriptions-now-sell-by-the-seat/

### UK regulación AI: guardrails para startups, sin impacto GTM/GA4

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Noticia política sobre gobernanza de IA en servicios públicos británicos. No afecta directamente implementación de tracking, pixels o consent. Monitorear solo si UK endurece regulación de datos en IA.
- **Enlace:** https://ppc.land/burnham-promises-a-human-to-fix-ai-mistakes-in-britains-public-services/

### Holanda: límites en llamadas de telemarketing (3/día, horario)

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Afecta solo a campañas de telemarketing directo en Holanda, no a tracking digital. Verificar cumplimiento si tienes clientes con estrategias de outbound calling.
- **Enlace:** https://ppc.land/dutch-ad-code-bans-telemarketing-calls-after-5pm-on-new-years-eve/

### Polen multa a lender por dark patterns; sin impacto directo tracking

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Caso de enforcement de UOKiK sobre UX deceptiva (pre-selecciones) en fintech. Relevante solo si gestionas clientes en Poland/lending que necesiten auditoria de consentimiento y dark patterns en forms.
- **Enlace:** https://ppc.land/poland-fines-kredytok-lender-pln-31-5m-over-costs-borrowers-never-heard/
