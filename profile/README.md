# Fedatio

**Plataforma de verificación de identidad (KYC/IDV) para México**

[fedatio.com](https://fedatio.com) · [Documentación de la API](https://fedatio.com/docs) · [contact@fedatio.com](mailto:contact@fedatio.com)

---

Construimos infraestructura de identidad. Fedatio le da a desarrolladores y equipos de
producto una sola API para verificar quién es una persona (OCR de documentos, reconocimiento
facial con prueba de vida y consulta de registros gubernamentales) sin construir ni mantener
infraestructura de IA.

Nuestro objetivo: que verificar una identidad sea tan simple como una llamada HTTP.

## Qué construimos

**OCR de documentos**
Extrae datos estructurados de la credencial para votar (INE), pasaportes, comprobantes de
domicilio y más, con un pipeline autohospedado y preprocesamiento por tipo de documento.

**Verificación biométrica**
Comparación facial 1:1, prueba de vida (anti-suplantación), análisis facial y comparación de
huellas, vía REST.

**Verificación de identidad**
Validación de identidad con detección de fraude, lectura de MRZ, validación de CURP ante
RENAPO y verificación contra la lista nominal del INE.

**Onboarding white-label**
Despliega flujos de verificación con tu marca para tus usuarios finales, con firma electrónica
de documentos, eventos de webhook y trazabilidad de auditoría.

## Repositorios

| Repositorio | Descripción |
|---|---|
| `platform` | Plataforma principal: panel React, servidores de API, Face API y microservicio de OCR |
| `docs` | Documentación pública de la API (también en [fedatio.com/docs](https://fedatio.com/docs)) |

## Inicio rápido

```bash
# Extraer datos de una identificación (INE o pasaporte)
curl -X POST https://api.fedatio.com/v1/ocr/extract/id \
  -H "Authorization: Bearer TU_API_KEY" \
  -F "image=@ine.jpg"

# Verificar que dos rostros coinciden
curl -X POST https://api.fedatio.com/v1/face/verify \
  -H "Authorization: Bearer TU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"image1": "<base64>", "image2": "<base64>"}'
```

Obtén tu API key en [fedatio.com](https://fedatio.com); el plan Gratis no requiere tarjeta.

## Precios

| Plan | Mensual | Créditos/mes |
|---|---|---|
| Gratis | $0 | 50 |
| Inicio | $1,900 MXN | 12,000 |
| Crecimiento | $6,900 MXN | 50,000 |
| Empresa | A medida | A medida |

Precios en pesos mexicanos (MXN), IVA no incluido. Los créditos se consumen según el endpoint.

## Contacto

| | |
|---|---|
| General | contact@fedatio.com |
| Ventas / Empresa | sales@fedatio.com |
| Reporte de errores | [GitHub Issues](https://github.com/zaits-id/platform/issues) |

---

*© 2026 Fedatio · Eduardo Dorantes*
