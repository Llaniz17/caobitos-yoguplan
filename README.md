# Caobitos — Planificador de producción de yogur

Aplicación web estática para la asignatura **Gestión de la producción** (parcial tercer corte).  
Calcula **cuánto producir** (volumen bruto, lotes, horas) y **cuánta materia prima** (BOM) a partir de un pedido de cliente.

**Empresa ficticia:** Caobitos — yogur batido con fruta (fresa, mora, melocotón).

## Usar la app

- En línea (GitHub Pages): ver la URL del repositorio → pestaña **Settings → Pages**, o el enlace publicado tras el deploy.
- En local: abre `index.html` en el navegador (o sirve la carpeta con cualquier servidor estático).

## Qué hace

1. Ingresas cantidad, presentación (250 mL / 500 mL / 1 L), sabor y parámetros (merma proceso, merma empaque, capacidad de tanque, horas/lote).
2. La app calcula volumen neto/bruto, masa, lotes, horas/turnos e insumos de empaque.
3. La ficha técnica (BOM) reparte la masa bruta según la receta % p/p de cada sabor.
4. Puedes consolidar varios SKU, exportar CSV e imprimir orden de producción.
5. La pestaña **Fórmulas y Validación** muestra el caso de prueba verificado y los prompts de IA usados.

## Caso de prueba verificado

| Parámetro | Valor |
|-----------|--------|
| Sabor | Fresa |
| Presentación | 500 mL |
| Unidades | 1 200 |
| Merma proceso | 4 % |
| Merma empaque | 2 % |
| Tanque | 500 L |
| Horas/lote | 6 h |

Resultados esperados: **V neto 600 L**, **V bruto 625 L**, **M bruta 656,25 kg**, **2 lotes**, **12 h**, **1 225 envases**.

## Despliegue

Repositorio pensado para **GitHub Pages** (rama `main`, carpeta `/`).

```bash
# Tras clonar
# Settings → Pages → Deploy from branch: main / root
```

## Estructura

```
index.html          # App completa (HTML/CSS/JS)
assets/logo.svg     # Logo vectorial Caobitos
assets/caobitos-logo.jpg  # Logo generado (marca)
README.md
```
