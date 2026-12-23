<h1 align="center">PlacApi</h1>

<p align="center">
  <strong>Los datos vehiculares de Colombia, en JSON.</strong><br>
  RUNT · SIMIT · SOAT · Tecnomecánica · FASECOLDA · Pico y placa
</p>

<p align="center">
  <a href="https://placapi.com"><img alt="Sitio" src="https://img.shields.io/badge/web-placapi.com-006d37?style=flat-square"></a>
  <a href="https://placapi.com/docs"><img alt="Docs" src="https://img.shields.io/badge/docs-referencia-4f6073?style=flat-square"></a>
  <a href="https://placapi.com/openapi.json"><img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI-3.1-006d37?style=flat-square"></a>
  <img alt="Endpoints" src="https://img.shields.io/badge/endpoints-90-4f6073?style=flat-square">
</p>

---

Consultar el RUNT en Colombia significa hoy resolver un captcha, esperar un portal que se cae
a ratos, y repetirlo en otros cuatro sitios distintos para el SOAT, las multas, el impuesto y
el avalúo. No hay API pública oficial para desarrolladores en ninguna de esas fuentes.

**PlacApi es esa API.** Una llamada REST, un JSON, sin captchas.

```bash
curl -X POST 'https://placapi.com/api/consulta' \
  -H 'x-api-key: pk_live_TU_CLAVE' \
  -H 'content-type: application/json' \
  -d '{"placa":"ABC123","docType":"CC","docNumber":"1020304050"}'
```

## Repositorios

| | |
|---|---|
| **[placapi-openapi](https://github.com/placapi/placapi-openapi)** | Especificación OpenAPI 3.1 y colección de Postman. Genera un cliente en cualquier lenguaje. |
| **[placapi-node](https://github.com/placapi/placapi-node)** | Cliente oficial para Node.js y TypeScript. Sin dependencias. |
| **[placapi-mcp](https://github.com/placapi/placapi-mcp)** | Servidor MCP: las 89 consultas como herramientas para Claude, Cursor, VS Code y otros agentes de IA. |
| **[placapi-python](https://github.com/placapi/placapi-python)** | Cliente oficial para Python. Sin dependencias. |
| **[placapi-apify](https://github.com/placapi/placapi-apify)** | Actor de Apify para consultar vehículos de Colombia en lote. |
| **[runt-simit-colombia](https://github.com/placapi/runt-simit-colombia)** | Guía abierta sobre qué publica de verdad cada fuente oficial — y qué casi todo el mundo publica mal. |
| **[placapi.github.io](https://github.com/placapi/placapi.github.io)** | El sitio de la referencia abierta: el OpenAPI renderizado en [placapi.github.io](https://placapi.github.io). |

## Qué se puede consultar

**Vehículo** — ficha del RUNT (marca, línea, modelo, cilindraje, motor, chasis, VIN, estado del
registro), SOAT vigente y aseguradora, revisión tecnomecánica y CDA, gravámenes y prendas,
garantías mobiliarias, siniestros y pérdida total, avalúo comercial FASECOLDA, impuesto
vehicular pendiente, apto para traspaso, y pico y placa en **30 ciudades**.

**Multas** — comparendos del SIMIT por placa o cédula, detalle de cada comparendo, acuerdos de
pago, resoluciones y paz y salvo de tránsito.

**Personas** — licencias de conducción, antecedentes disciplinarios, fiscales y judiciales,
listas restrictivas OFAC, verificación SARLAFT, RUES, SISBEN, RUAF, SECOP y rama judicial.

**Fuera de Colombia** — además, vehículos de Perú, Chile, México y Ecuador con la misma API key.

## Cómo se cobra

La mayoría de los endpoints cuesta un crédito por consulta **con datos**. Los créditos se compran por adelantado, **no vencen** y
no hay mensualidad. Una consulta que no encuentra el registro no cobra las primeras diez de
cada mes. Un fallo de la fuente oficial (502) nunca cobra.

Tarifas en **[placapi.com/comprar](https://placapi.com/comprar)** · el registro incluye una
consulta de cortesía.

## Una nota sobre privacidad

El RUNT exige la placa **y** el documento del propietario para devolver la ficha. No es un
obstáculo técnico: es control de privacidad, y esta API lo respeta. Cualquier servicio que
prometa "placa → nombre y cédula del dueño" se lo está saltando, y eso es zona gris de la Ley
1581 de 2012.

---

<p align="center">
  <sub>
    <a href="https://placapi.com/docs">Documentación</a> ·
    <a href="https://placapi.com/fuentes-y-metodologia">Fuentes y metodología</a> ·
    <a href="https://placapi.com/sla">SLA</a> ·
    <a href="https://placapi.com/llms.txt">llms.txt</a>
  </sub>
</p>
