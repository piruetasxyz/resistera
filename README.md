# resistera

placa para ordenar, guardar y aprender a leer resistencias de agujero pasante (THT).

cada resistencia tiene su lugar en la placa, marcado con su valor, y dos pads de prueba en sus extremos para medirla con el multímetro. la serigrafía incluye una leyenda con el código de colores.

hecho por piruetas.

## revisiones

| revisión | serie | valores | bandas | resistencias | tamaño | estado |
| --- | --- | --- | --- | --- | --- | --- |
| v0.1 rev-a | E12 | 10 Ω – 820 kΩ (5 décadas) | 4 | 60 | 160 × 110 mm | gerbers generados |
| v0.1 rev-b | E24 | 100 Ω – 910 kΩ (4 décadas) | 5 | 96 | 190 × 115 mm | diseño, sin gerbers |

### v0.1 rev-a

- serie E12, 12 valores por década, 5 columnas (una por década).
- leyenda para resistencias de 4 bandas: b1 y b2 son números, b3 es multiplicador y b4 es tolerancia.

### v0.1 rev-b

- serie E24, 24 valores por década. cada década ocupa 2 columnas de 12, así que la placa tiene 8 columnas.
- resistencias en diagonal a 30°, para que quepan 8 columnas en una placa de ancho parecido al de rev-a.
- leyenda para resistencias de 5 bandas: b1, b2 y b3 son números, b4 es multiplicador y b5 es tolerancia.
- pensada para el kit de 30 valores del laboratorio. sus valores usan pasos de E12 y algunos solo de E24 (20, 30, 51). 27 de esos 30 valores caben en la placa. quedan fuera 10 Ω, 22 Ω y 47 Ω (abajo de 100 Ω) y 1 MΩ (arriba de 910 kΩ).

| columna | valores |
| --- | --- |
| 1 | 100 – 300 Ω |
| 2 | 330 – 910 Ω |
| 3 | 1k – 3k |
| 4 | 3k3 – 9k1 |
| 5 | 10k – 30k |
| 6 | 33k – 91k |
| 7 | 100k – 300k |
| 8 | 330k – 910k |

## series E12 y E24

| serie | valores por década |
| --- | --- |
| E12 | 10, 12, 15, 18, 22, 27, 33, 39, 47, 56, 68, 82 |
| E24 | 10, 11, 12, 13, 15, 16, 18, 20, 22, 24, 27, 30, 33, 36, 39, 43, 47, 51, 56, 62, 68, 75, 82, 91 |

## código de colores

| color | número | multiplicador | tolerancia |
| --- | --- | --- | --- |
| negro | 0 | × 1 | |
| café | 1 | × 10 | 1 % |
| rojo | 2 | × 100 | 2 % |
| naranja | 3 | × 1k | |
| amarillo | 4 | × 10k | |
| verde | 5 | × 100k | 0.5 % |
| azul | 6 | × 1M | 0.25 % |
| violeta | 7 | × 10M | 0.1 % |
| gris | 8 | × 100M | |
| blanco | 9 | × 1G | |
| dorado | | × 0.1 | 5 % |
| plateado | | × 0.01 | 10 % |

- 4 bandas: número, número, multiplicador, tolerancia. ejemplo: amarillo, violeta, rojo, dorado = 47 × 100 = 4k7, 5 %.
- 5 bandas: número, número, número, multiplicador, tolerancia. ejemplo: amarillo, violeta, negro, café, café = 470 × 10 = 4k7, 1 %.

los valores E12 y E24 tienen solo dos cifras significativas, así que en una resistencia de 5 bandas la tercera banda siempre es negra.

## estructura del repositorio

```text
branding/                       logo de piruetas
hardware/
  resistera-v-0-rev-a/          proyecto KiCad rev-a
  resistera-v-0-rev-a-fab/      gerbers y taladros rev-a
  resistera-v-0-rev-b/          proyecto KiCad rev-b
```

## herramientas

- [KiCad](https://www.kicad.org/) 10.
- tipografías de la serigrafía: IBM Plex Mono SemiBold y Talagante.

## fabricación

los gerbers se generan desde KiCad (Fabrication Outputs > Gerbers y Drill Files) en la carpeta `hardware/resistera-v-0-rev-X-fab/`. el zip de esa carpeta no se sube al repositorio (está en `.gitignore`).

## ver también

- [cuatrera](https://github.com/piruetasxyz/cuatrera): placa para armar y medir las 10 formas de conectar 4 componentes iguales en serie y en paralelo.
