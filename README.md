# GTM Demo Project

Google Tag Manager demo project with just 3 events.

## Stack
- Google Tag Manager (GTM-XXXXXXX)
- HTML estático

## Eventos implementados

### 1. Pageview
- Trigger: All Pages
- Propósito: Registrar cada visita a cualquier página

### 2. Click en CTA
- Trigger: Click en botón #cta-button
- Propósito: Trackear clicks en el botón principal de conversión

### 3. Conversión — Thank you page
- Trigger: Page URL contains 'gracias'
- Propósito: Registrar cuando el usuario completa el formulario y llega a la página de confirmación
- Incluye dataLayer.push con conversion_type

## Por qué GTM

GTM permite gestionar todos los pixels y scripts de tracking desde una interfaz centralizada, sin modificar el código de la web cada vez. Esencial para:
- Instalar pixels de Meta, Google Ads, TikTok sin tocar el código
- Configurar eventos de conversión específicos
- Gestionar versiones y hacer rollback si algo falla
- Separar el trabajo de marketing del de desarrollo

## dataLayer

El dataLayer es el canal de comunicación entre la web y GTM. Con dataLayer.push() mandas información estructurada a GTM que puede usarse en tags y triggers.