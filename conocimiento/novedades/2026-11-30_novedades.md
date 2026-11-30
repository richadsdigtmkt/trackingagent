---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2026-11-30
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 9
relevancia_alta: 1
tags: [GTM, consent/privacy, otros]
---

# Novedades del sector — 2026-11-30

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (1)

### Demanda a Royal Caribbean por tracking post-rechazo de cookies

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Sentencia sobre carga de píxeles antes de consentimiento obliga a revisar orden de ejecución de etiquetas (Meta, Google, TikTok). Implementar consent mode v2 con funcionalidad bloqueante real, no solo consentimiento cosmético.
- **Deja obsoleto:** Implementaciones de Consent Mode v1 sin bloqueo previo a consentimiento; métodos que cargan píxeles en GT antes de verificar estado de consentimiento.
- **Enlace:** https://ppc.land/royal-caribbean-sued-for-tracking-website-visitors-who-rejected-cookies/

## Relevancia media (7)

### ECPA (1986) ahora central en demandas contra pixel tracking

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Ley US antigua que prohíbe interceptación de datos está siendo usada en litigios contra tracking pixels. Monitorear si afecta implementaciones en clientes US, especialmente en consent mode y data collection practices.
- **Enlace:** https://ppc.land/electronic-communications-privacy-act/

### Límites de retención de datos: GDPR vs plataformas (GA4, Google Ads 37m)

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Verificar que la retención configurada en GA4 y Google Ads cumple GDPR (storage limitation). Revisar si los 37 meses de Google Ads se alinean con tu política de retención declarada en privacidad.
- **Enlace:** https://ppc.land/data-retention/

### Google Ads: Conversiones con datos de carrito disponibles

- **Fuente:** PPC Land · **Area:** GTM
- **Implicacion:** Permite enviar items, precios y cantidades en conversiones de compra a Google Ads. Revisar si GTM/server-side ya envía estos datos estructurados o si requiere configuración adicional en el píxel.
- **Enlace:** https://ppc.land/conversions-with-cart-data/

### Meta podría enfrentar prohibición en Holanda si las gafas con cámara no cumplen privacidad

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Sentencia esperada en Holanda (dic 2024) sobre consentimiento de terceros en gafas Meta Ray-Ban. Monitorear para ajustar estrategia de tracking en EU si se impone restricción; afecta principalmente si cliente opera en Benelux o depende de datos de video/contexto.
- **Enlace:** https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/

### CNIL recaba datos sobre impacto de regla anti-tracking de email (FR)

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Francia está evaluando el impacto real de su norma de tracking de email (implementada hace 7 meses). Debes monitorizar si CNIL publica resultados o ajusta la regla; afecta directamente a campañas de email con pixel tracking en mercado francés.
- **Enlace:** https://ppc.land/seven-months-into-its-email-tracking-rule-cnil-asks-marketers-what-it-cost/

### AccuWeather demandado por rastrear tras rechazo de cookies

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Sentencia potencial de $10k/visitante por tags que se disparan post-rechazo. Revisa que tu Consent Mode (GTM) bloquee effectivamente pixels de Trade Desk, Yahoo, Google y Comscore tras Reject All; valida en DevTools que no se envíen datos.
- **Deja obsoleto:** Implementaciones de Consent Mode sin bloqueo de scripts third-party post-rechazo quedan expuestas legalmente.
- **Enlace:** https://ppc.land/accuweather-faces-lawsuit-claiming-it-tracked-visitors-who-rejected-cookies/

### Regulador australiano multa por emails a clientes históricos sin consentimiento

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Señal sobre límites de retargeting/win-back: contactar exclientes sin re-consentimiento explícito (13 años después) viola normativas de spam. Revisar políticas de re-engagement en DACH/UK: consentimiento histórico no es indefinido; documentar ventanas de validez.
- **Deja obsoleto:** La práctica de usar listas de exclientes como 'abandonados' sin re-consentimiento reciente es riesgosa en jurisdicciones con GDPR/PECR equivalentes.
- **Enlace:** https://ppc.land/australian-regulator-fines-spintel-653-400-for-spamming-former-customers/

## Relevancia baja (1)

### Conversion annotations: etiquetas de Google Shopping basadas en datos de ventas

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Feature cosmético de Google Shopping que mejora visibilidad de productos populares. No afecta implementación de tracking ni consent mode; revisar si aplica a cuentas de e-commerce con historial de ventas suficiente.
- **Enlace:** https://ppc.land/conversion-annotations/
