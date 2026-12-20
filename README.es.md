# ARA 3150 · Cola de reposición

![ARA 3150](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Calcular pedidos según la demanda durante la entrega y el stock de seguridad.

El `agent.py` original, `examples/`, `test_agent.py` y `.github/workflows/agent.yml` de la primera versión de este repositorio se **mantuvo sin cambios**; este complemento añade la interfaz web, READMEs trilingües separados, changelog, licencia, banner y pruebas de la interfaz.

## Interfaz web

Abre `index.html` en el navegador (o el sitio de GitHub Pages cuando se publique). Edita las filas, pulsa **Calcular** y lee las decisiones. Las filas y la preferencia de idioma quedan solo en tu navegador (`localStorage`); sin cuenta y nada se envía.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `sku` | SKU | texto no vacío |
| `stock` | Stock | entero ≥ 0 |
| `inbound` | En tránsito | entero ≥ 0 |
| `daily` | Consumo diario | entero ≥ 0 |
| `lead_days` | Plazo (días) | entero ≥ 0 |
| `reserve` | Reserva | entero ≥ 0 |
| `pack` | Tamaño del paquete | entero positivo |

## Cómo ejecutar

```sh
python agent.py --lang es examples/input.json
python agent.py --schema
python agent.py --lang es --jsonl < batches.jsonl
python -m unittest -v
node tests/run.mjs
```

## Decisiones del ejemplo incluido

[examples/input.json](examples/input.json) → [examples/expected.json](examples/expected.json)

```json
[
  {
    "sku": "A",
    "packs": 2,
    "units": 8
  }
]
```

## GitHub Actions

En **Actions → Run agent → Run workflow**, elige el idioma y pega un lote JSON. Deja el campo vacío para ejecutar el ejemplo. Descarga el artefacto `decisions` para obtener la salida.

## Límites honestos

Es una calculadora determinista pequeña, no un sistema de inventario: no se conecta a ningún ERP, transportista o marketplace, no valida contra stock real, y las decisiones valen lo que valgan las filas escritas. Los valores monetarios son centavos enteros donde el campo lo indica.
