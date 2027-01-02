---
tema: conversion tracking (GTM, GA4, Meta Pixel, server-side, consent/privacy)
fecha: 2027-01-02
fuentes_escaneadas: 5
fuentes_caidas: 0
novedades: 18
relevancia_alta: 0
tags: [GA4, GTM, Meta Pixel, consent/privacy, otros, server-side]
---

# Novedades del sector — 2027-01-02

- **Con novedades hoy:** PPC Land
- **Leidas sin novedades (OK, sin publicaciones en la ventana):** Simo Ahava, David Vallejo (Thyngster), ObservePoint Blog, Google Analytics Blog
- **Caidas / no leidas (revisar URL si persiste):** ninguna

## Relevancia alta (0)

_Nada en esta categoria._

## Relevancia media (13)

### Universal Event Tracking (UET): tag de Microsoft para tracking de conversiones

- **Fuente:** PPC Land · **Area:** server-side
- **Implicacion:** Relevante si gestionas campañas en Microsoft Ads. UET es el equivalente a Google Ads conversion tracking; requiere implementación del tag en web y configuración de conversiones. Revisa si es necesario para tus clientes DACH/España/UK con presupuesto en Microsoft.
- **Enlace:** https://ppc.land/universal-event-tracking/

### Amazon Ad Tag: tracking de conversiones en web propia

- **Fuente:** PPC Land · **Area:** Meta Pixel
- **Implicacion:** Nuevo pixel de Amazon para reportar conversiones (visitas, signups, ventas) desde sitio propio. Revisar si aplica a clientes con campaigns en Amazon Ads y evaluar integración en GTM + compatibilidad con Consent Mode.
- **Enlace:** https://ppc.land/amazon-ad-tag/

### Amazon Consent Signal: nuevo sistema de señales de consentimiento

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Amazon Ads implementa un mecanismo de señal de consentimiento similar a Google Consent Mode. Evaluar si aplica a clientes con tráfico Amazon y ajustar implementación de consent en GTM/server-side para incluir señales de Amazon (country code, deadline 2026).
- **Enlace:** https://ppc.land/amazon-consent-signal/

### Global Privacy Platform: protocolo IAB para consent unificado

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Nuevo estándar IAB Tech Lab que consolida consent/opt-out de múltiples leyes en un string único enviado con cada ad request. Revisar si afecta tu implementación de Consent Mode y cómo se integra con Meta Pixel/GA4 en DACH/UK/España.
- **Enlace:** https://ppc.land/global-privacy-platform/

### Session replay ahora requiere consentimiento explícito en Francia

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** La CNIL francesa obliga a obtener consentimiento previo para session replay. Revisar implementaciones en clientes franceses y ajustar consent banners para incluir esta categoría explícitamente antes de cargar herramientas de replay.
- **Deja obsoleto:** La implementación de session replay sin consentimiento en Francia queda prohibida; se requiere consentimiento previo (no retroactivo).
- **Enlace:** https://ppc.land/session-replay/

### Importación de conversiones offline en plataformas de ads

- **Fuente:** PPC Land · **Area:** server-side
- **Implicacion:** Validar si tus clientes usan offline conversion import (Meta, Google Ads). Si lo hacen, revisar mapeo de datos, consent mode y que no envíen PII sin encriptación server-side.
- **Enlace:** https://ppc.land/offline-conversion-import/

### TCF de IAB Europe: recordatorio de marco normativo de consentimiento

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** El TCF es el estándar de facto en DACH/España/UK para gestionar consentimiento en ads. Revisar que tu implementación de Consent Mode en GTM y pixel tags respeta las reglas TCF (CMP integrado, passing consent signals correctamente). No es un cambio, es confirmación de lo que ya debes hacer.
- **Enlace:** https://ppc.land/transparency-and-consent-framework/

### First-party cookies como identificador principal en ads post-3PCC

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Confirma shift estratégico hacia first-party data que ya está en curso. Revisar que GTM, GA4 y Meta Pixel estén capturando y enviando first-party identifiers correctamente; verificar consent mode v2 permite activación de cookies de publicidad.
- **Deja obsoleto:** Métodos de atribución basados exclusivamente en third-party cookies están obsoletos; requerirá transición completa a first-party si no está hecha.
- **Enlace:** https://ppc.land/first-party-cookie/

### Assisted conversions: cómo se cuentan y por qué los totales engañan

- **Fuente:** PPC Land · **Area:** GA4
- **Implicacion:** Necesitas entender cómo GA4 y plataformas de ads atribuyen assists vs last-click para interpretar correctamente el ROI multicanal. Revisa tu modelo de atribución actual y cómo reportas conversiones asistidas en dashboards.
- **Enlace:** https://ppc.land/assisted-conversion/

### Google Tag: consolidación de código para Google Ads, Analytics y productos Google

- **Fuente:** PPC Land · **Area:** GTM
- **Implicacion:** Familiarizarse con la evolución del Google Tag como contenedor unificado para Google Ads y GA4. Evaluar si tu arquitectura GTM actual necesita adaptarse para aprovechar esta consolidación o simplificar mantenimiento.
- **Enlace:** https://ppc.land/google-tag/

### Transaction ID: implementación correcta para evitar duplicados en conversiones

- **Fuente:** PPC Land · **Area:** Meta Pixel
- **Implicacion:** Verificar que todos los píxeles (Meta, Google Ads) reciben Transaction ID único por pedido para evitar conteos duplicados de conversiones. Revisar si GTM/server-side están pasando este parámetro correctamente en eventos de compra.
- **Enlace:** https://ppc.land/transaction-id/

### CIPA Sec. 631: wiretapping law now applies to pixels y tracking

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** California interpreta la ley anti-escucha como prohibición a leer datos en tránsito sin consentimiento explícito. Revisar implementaciones de pixels y server-side tracking en clientes CA; puede requerir ajustes en consent flow y data transmission.
- **Deja obsoleto:** Implementaciones de pixels/tracking sin consentimiento explícito en California pueden quedar ilegales bajo esta interpretación
- **Enlace:** https://ppc.land/cipa-section-631/

### Party exception en wiretap laws: impacto en pixels y tracking

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Analizar si la jurisprudencia sobre 'party exception' (consentimiento implícito de participantes) afecta a la legitmidad de first-party tracking en DACH/UK/ES. Revisar si cambia la interpretación de consentimiento en pixels y server-side.
- **Enlace:** https://ppc.land/party-exception/

## Relevancia baja (5)

### Definición de third-party cookies en PPC Land

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Es una explicación conceptual de qué son las third-party cookies. Ya conoces su desaparición progresiva (Chrome deprecation, Privacy Sandbox). Úsalo solo como referencia pedagógica si necesitas educar a clientes.
- **Enlace:** https://ppc.land/third-party-cookie/

### Push notifications: mecanismo de entrega y consentimiento

- **Fuente:** PPC Land · **Area:** consent/privacy
- **Implicacion:** Contenido educativo sobre push notifications (entrega, consentimiento, límites). No es cambio de plataforma ni política que afecte tracking actual.
- **Enlace:** https://ppc.land/push-notification/

### Explicación técnica de request body en mensajes web

- **Fuente:** PPC Land · **Area:** server-side
- **Implicacion:** Contenido educativo sobre conceptos fundamentales de HTTP. No requiere acción inmediata a menos que sea para refrescar conocimientos básicos de implementación server-side.
- **Enlace:** https://ppc.land/request-body/

### Modo incógnito: comportamiento de cookies y tracking

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Aclaración técnica sobre incognito (no bloquea tracking a nivel servidor). Relevante solo si clientes preguntan sobre impacto en medición; no cambia estrategia de implementación.
- **Enlace:** https://ppc.land/incognito-mode/

### HTTP headers: conceptos basicos de peticiones web

- **Fuente:** PPC Land · **Area:** otros
- **Implicacion:** Contenido educativo sobre mecanica HTTP. Util como referencia para entender headers en server-side tracking, pero no es cambio de plataforma ni politica que obligue a actuar.
- **Enlace:** https://ppc.land/http-headers/
