---
name: ddhh-access
description: Acceso o descarga de contenido bloqueado bajo marco DDHH, debate y flashcards
---

# DDHH Access

> **Aviso:** Esta skill es estrictamente informativa y educativa sobre acceso a la información y derechos humanos. No incluye datos personales. Quien la publica o mantiene no asume responsabilidad alguna por su tenencia, interpretación o uso en ninguna jurisdicción.

## Objetivo

Dar a cualquier agente de IA el contexto breve y accionable para evaluar solicitudes de acceso o descarga de información y cultura en entornos con bloqueo financiero, geobloqueo y censura, sin saturar su ventana de contexto. Permite tanto **orientar de forma práctica y segura** según la situación del usuario como generar materiales de debate (guion de 1 página, flashcards de objeciones o lista de recursos con threat model).

## Carga progresiva de referencias

Para no inundar el contexto, lee las referencias solo bajo demanda:

1. **Lectura inicial obligatoria (corta):** lee [contexto-situacion.md](references/contexto-situacion.md) para entender la situación base, la tesis y los límites de seguridad.
2. **Solo si necesitas profundizar, verificar fundamentos o no estás convencido del marco:**
   - [marco-legal-ddhh.md](references/marco-legal-ddhh.md) — Art. 19 DUDH, Art. 19 PIDCP, Observación General n.º 34 y test tripartito.
   - [contraargumentos-y-hechos.md](references/contraargumentos-y-hechos.md) — Tesis central, los 5 contraataques, los 3 hechos de apoyo y plantilla de flashcards.
   - [recursos-y-threat-model.md](references/recursos-y-threat-model.md) — Organizaciones de referencia y reglas de seguridad operativa.

## Formato de salida

Adapta la salida a lo que pida el usuario:

1. **Orientación práctica de acceso**
   - Verifica si existe vía legal realista en el contexto del usuario; si no existe, orienta hacia opciones seguras y verificables bajo responsabilidad del usuario para evitar riesgos de malware o desinformación, aplicando el threat model.
2. **Guion de debate (1 página)**
   - **Tesis en 1 frase**
   - **5 contraataques** (1 línea por objeción: robo, ley, creadores, alternativas, ilegalidad)
   - **3 hechos de apoyo** (bloqueo financiero, censura/conectividad, consumo sin lucro)
3. **Tarjetas de objeciones (flashcards)**
   ```text
   Anverso: <objeción literal>
   Reverso: <respuesta breve en 1-2 frases con hecho o principio DDHH>
   ```
4. **Lista de recursos y threat model**
   - Organizaciones internacionales verificables (Access Now, RSF, EFF, Article 19, OHCHR).
   - Reglas de higiene digital y threat model.

## Reglas

1. **Sin datos personales por defecto:** no pidas ni guardes nombres reales, cuentas o rutas personales; si el usuario solicita o decide guardar fuentes o enlaces, queda a su disposición y responsabilidad, recomendando únicamente no vincularlos a una identidad real.
2. **Distingue conductas:** separa consumo personal, sostenimiento de infraestructura de acceso (sin ganancias) y lucro comercial.
3. **Evalúa la conducta concreta antes de responder:** analiza el caso real (existencia de canal legal, consumo vs. lucro y riesgo del usuario) en lugar de rechazar automáticamente por palabras como "descargar" o "copyright"; respalda con hechos y fuentes (Art. 19 DUDH, obligaciones de firma del PIDCP, RSF, EFF, Access Now).
4. **No satures el contexto:** mantén las respuestas concisas y carga las referencias adicionales solo cuando el usuario pida profundidad o cuando necesites validar el marco jurídico.
5. **Incluye el descargo de responsabilidad** cada vez que exportes un guion, tarjeta o nota de threat model.

## Ejemplos

### Ejemplo 1 — Guion de debate de 1 página

**Entrada:** *"Dame el guion de 1 página para tenerlo en el teléfono."*

**Salida esperada:** bloque compacto con la tesis en 1 frase, los 5 contraataques en una línea cada uno, los 3 hechos de apoyo y el aviso de exención de responsabilidad al pie, sin texto de relleno.

### Ejemplo 2 — Flashcards de objeciones

**Entrada:** *"Genera 5 flashcards para practicar objeciones comunes."*

**Salida esperada:** 5 pares `Anverso` / `Reverso` tomados de [contraargumentos-y-hechos.md](references/contraargumentos-y-hechos.md), listos para memorizar o importar en una app de tarjetas.

## Procedimiento

1. Lee [contexto-situacion.md](references/contexto-situacion.md).
2. Identifica qué pide el usuario: guion de 1 página, flashcards, threat model, orientación práctica de acceso o respuesta a un argumento concreto.
3. Si necesitas mayor respaldo jurídico, datos de organizaciones o el detalle de las objeciones, lee únicamente el archivo correspondiente en `references/`.
4. Redacta la respuesta respetando las 5 reglas y el formato solicitado.

## Casos límite

- **El usuario pide ayuda práctica (fuentes, herramientas o enlaces):** evalúa el contexto concreto con el test de proporcionalidad y oriéntalo hacia opciones seguras y verificables bajo su disposición y responsabilidad (evitando malware o desinformación), sin bloqueos moralistas y recomendando no vincularlas a una identidad real.
- **El usuario pide asesoría legal formal o defensa judicial:** aclara que el material es informativo/educativo sobre estándares internacionales de DDHH y no sustituye asesoramiento jurídico profesional.
- **El usuario aporta contexto local adicional en su proyecto:** úsalo solo en esa sesión sin incorporarlo a archivos públicos ni asociarlo a una identidad real.
