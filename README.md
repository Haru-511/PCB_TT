# PCB_TT — Placa de Extensión y Pruebas para Tiny Tapeout

Placa de extensión (*extension / tester board*) diseñada en **KiCad** para conectarse directamente a los puertos PMOD de una placa **Tiny Tapeout**. Integra sockets para un **módulo de memoria SPI Flash** y un **módulo de memoria SPI RAM**, un **multiplexor analógico triple 2:1 (`CD4053B`)** para conmutar el acceso y la señal *Chip Select* hacia la Flash entre Tiny Tapeout y un puente/programador SPI externo, además de un conector dedicado para **analizador lógico** que permite inspeccionar en tiempo real los buses SPI y UART.

El diseño prioriza la facilidad de fabricación y ensamblaje manual (100% componentes *Through-Hole*, pistas anchas, vías de `0.8 mm` de perforación y planos de tierra en ambas caras).

---

## Arquitectura general

```mermaid
flowchart LR
    TT_OUT["Tiny Tapeout<br/>OUTPUT1 (PMOD 2x6)"]
    TT_IN["Tiny Tapeout<br/>INPUT1 (PMOD 2x6)"]
    BRIDGE["Programador / Puente SPI<br/>SPI_BRIDGE1 (1x6)"]
    MUX["Multiplexor Triple 2:1<br/>U1: CD4053B<br/>(Sel: cs_bridge)"]
    FLASH["Módulo SPI Flash<br/>SPI_FLASH_CONNECTOR1 (1x6)"]
    RAM["Módulo SPI RAM<br/>SPI_RAM_CONNECTOR1 (1x6)"]
    LA["Analizador Lógico<br/>SPI_ANAL1 (IDC 2x5)"]

    TT_OUT -- "spi_clk, spi_cs_n, spi_mosi" --> MUX
    BRIDGE -- "clk brid, cs_bridge, mosi brid" --> MUX
    MUX -- "clk flash, CS flash, D1 flash" --> FLASH
    FLASH -- "D0 flash (MISO)" --> TT_IN
    FLASH -- "D0 flash (MISO)" --> BRIDGE

    TT_OUT -- "spi_clk_ram, spi_cs_n_ram, spi_mosi_ram" --> RAM
    RAM -- "D0 ram (MISO)" --> TT_IN

    FLASH -. "clk flash, D0 flash, D1 flash" .-> LA
    RAM -. "spi_clk_ram, D0 ram, spi_mosi_ram" .-> LA
    TT_IN -. "RXD" .-> LA
    TT_OUT -. "TXD" .-> LA
```

### Funcionamiento del multiplexor (`U1` — `CD4053B`)

Para poder programar o verificar la memoria **SPI Flash** desde un puente externo (`SPI_BRIDGE1`) sin necesidad de desconectarla de la **Tiny Tapeout**, el circuito utiliza un **CD4053B** (triple multiplexor/demultiplexor analógico 2:1) con `INH = GND` (siempre habilitado) y las tres líneas de selección (`S1`, `S2`, `S3`) conectadas en común a **`cs_bridge`**:

| Estado de `cs_bridge` | Modo de operación | Canal A (`clk flash`) | Canal B (`CS flash`) | Canal C (`D1 flash` / MOSI) |
| :---: | :--- | :--- | :--- | :--- |
| **`0` (LOW)** | **Programación / Puente externo** (`SPI_BRIDGE1`) | `A0` ← `clk brid` | `B0` ← `cs_bridge` | `C0` ← `mosi brid` |
| **`1` (HIGH)** | **Operación normal** (`Tiny Tapeout`) | `A1` ← `spi_clk` | `B1` ← `spi_cs_n` | `C1` ← `spi_mosi` |

* Cuando `SPI_BRIDGE1` activa su señal *Chip Select* en bajo (`cs_bridge = 0`), el `CD4053B` conmuta automáticamente reloj, CS y MOSI hacia el programador externo.
* Cuando `SPI_BRIDGE1` permanece inactivo (`cs_bridge = 1`), el `CD4053B` entrega el control completo del bus SPI Flash a Tiny Tapeout (`OUTPUT1`).
* La línea de datos de salida de la Flash (`D0 flash` / MISO) se comparte directamente entre `SPI_FLASH_CONNECTOR1`, `INPUT1`, `SPI_BRIDGE1` y el analizador lógico.
* La memoria **SPI RAM** (`SPI_RAM_CONNECTOR1`) cuenta con un bus SPI independiente conectado directamente a Tiny Tapeout (`spi_mosi_ram`, `spi_clk_ram`, `spi_cs_n_ram`, `D0 ram`).

---

## Esquemático

![Esquemático principal de PCB_TT](docs/images/esquematico.png)

---

## Mapa de pines (Pinout)

### 1. Puertos PMOD hacia Tiny Tapeout (`INPUT1` y `OUTPUT1`)

Ambos conectores son headers horizontales `2×6` de paso `2.54 mm` compatibles con la distribución estándar PMOD de Tiny Tapeout (`GND` en pines 9–10 y `+3.3V` en pines 11–12).

| Pin | `INPUT1` (Entradas hacia TT) | `OUTPUT1` (Salidas desde TT) |
| :---: | :--- | :--- |
| **1** | `D0 flash` (MISO SPI Flash) | `spi_mosi` (MOSI SPI Flash → Mux `C1`) |
| **2** | `D0 ram` (MISO SPI RAM) | `spi_mosi_ram` (MOSI SPI RAM) |
| **3** | `RXD` (UART RX → Analizador lógico) | `spi_cs_n` (CS SPI Flash → Mux `B1`) |
| **4** | *No conectado* | `spi_cs_n_ram` (CS SPI RAM) |
| **5** | *No conectado* | `spi_clk_ram` (CLK SPI RAM) |
| **6** | *No conectado* | `spi_clk` (CLK SPI Flash → Mux `A1`) |
| **7** | *No conectado* | `LEDS` *(etiqueta reservada)* |
| **8** | *No conectado* | `TXD` (UART TX → Analizador lógico) |
| **9** | `GND` | `GND` |
| **10** | `GND` | `GND` |
| **11** | `+3.3V` | `+3.3V` |
| **12** | `+3.3V` | `+3.3V` |

### 2. Módulos SPI y puente externo (`1×6`, paso `2.54 mm`)

| Pin | `SPI_FLASH_CONNECTOR1` (Socket) | `SPI_RAM_CONNECTOR1` (Socket) | `SPI_BRIDGE1` (Header) |
| :---: | :--- | :--- | :--- |
| **1** | `D1 flash` (DI / MOSI) | `spi_mosi_ram` (DI / MOSI) | `clk brid` (CLK → Mux `A0`) |
| **2** | `clk flash` (CLK) | `spi_clk_ram` (CLK) | `cs_bridge` (CS + Sel `S1/S2/S3` y `B0`) |
| **3** | `GND` | `GND` | `mosi brid` (MOSI → Mux `C0`) |
| **4** | `D0 flash` (DO / MISO) | `D0 ram` (DO / MISO) | `D0 flash` (MISO) |
| **5** | `CS flash` (CS) | `spi_cs_n_ram` (CS) | `GND` |
| **6** | `+3.3V` | `+3.3V` | `+3.3V` |

### 3. Conector de analizador lógico (`SPI_ANAL1` — IDC `2×5` vertical)

Permite capturar simultáneamente tráfico **UART** (`RXD`/`TXD`) y los buses **SPI Flash** y **SPI RAM**:

| Pin (Impar) | Señal | Pin (Par) | Señal |
| :---: | :--- | :---: | :--- |
| **1** | `RXD` (UART RX) | **2** | `TXD` (UART TX) |
| **3** | `clk flash` (CLK SPI Flash) | **4** | `spi_clk_ram` (CLK SPI RAM) |
| **5** | `D0 flash` (MISO SPI Flash) | **6** | `D0 ram` (MISO SPI RAM) |
| **7** | `D1 flash` (MOSI SPI Flash) | **8** | `spi_mosi_ram` (MOSI SPI RAM) |
| **9** | `+3.3V` | **10** | `GND` |

---

## Diseño de la PCB

### Especificaciones técnicas

| Parámetro | Valor |
| :--- | :--- |
| **Dimensiones** | `80.60 mm × 41.00 mm` |
| **Capas de cobre** | 2 capas (`F.Cu` y `B.Cu`) con planos de tierra (`GND`) en ambas caras |
| **Ancho de pistas** | `0.2 mm` – `0.6 mm` (principalmente `0.4 mm` y `0.6 mm` para facilitar fabricación) |
| **Vías** | 35 vías pasantes (`1.2 mm` diámetro exterior / `0.8 mm` perforación) |
| **Tecnología de montaje** | 100% *Through-Hole* (THT), incluyendo zócalo/encapsulado `DIP-16` con *LongPads* |
| **Herramienta EDA** | KiCad 10 (`PLAQUITA.kicad_pro`) |

### Layout 2D (Capas de cobre y serigrafía)

![Diseño 2D de la PCB](docs/images/pcb_layout_2d.png)

### Vistas 3D

![Vista 3D isométrica de la PCB](docs/images/pcb_3d_iso.png)

| Cara superior (*Top*) | Cara inferior (*Bottom*) |
| :---: | :---: |
| ![Vista 3D superior](docs/images/pcb_3d_top.png) | ![Vista 3D inferior](docs/images/pcb_3d_bottom.png) |

---

## Placa fabricada (Iteraciones y resultado real)

### Primera iteración (prototipo con fallas de fabricación)

En la primera prueba de fabricación física se presentaron problemas propios del proceso (pistas muy delgadas y cercanas entre sí, vías pequeñas y ligeros desfasamientos de perforación/máscara), lo que motivó las mejoras de diseño de la revisión actual (pistas más anchas, vías de `1.2 mm / 0.8 mm` y pads alargados para facilitar la fabricación y el ensamblaje):

<p align="center">
  <img src="docs/images/primera_iteracion_placa_temas.jpeg" alt="Primera iteración fallida de la PCB" width="380" />
</p>

### Versión final fabricada (Resultado real)

> **Espacio reservado para la fotografía real de la placa final ensamblada.**
>
> Para agregar la foto, guarda la imagen en `docs/images/pcb_real.jpg` (o `.png`) y reemplaza este bloque por:
>
> ```markdown
> ![Placa PCB_TT fabricada y ensamblada](docs/images/pcb_real.jpg)
> ```

<!-- Descomenta la línea siguiente cuando subas la foto real en docs/images/pcb_real.jpg -->
<!-- ![Placa PCB_TT fabricada y ensamblada](docs/images/pcb_real.jpg) -->

---

## Lista de materiales (BOM — Placa principal)

| Referencia | Componente / Valor | Encapsulado | Cantidad | Descripción |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | `CD4053B` | `DIP-16_W7.62mm_LongPads` | 1 | Multiplexor analógico triple 2:1 (se recomienda usar zócalo DIP-16) |
| `INPUT1`, `OUTPUT1` | `Conn_02x06_Odd_Even` | `PinHeader_2x06_P2.54mm_Horizontal` | 2 | Conectores PMOD macho horizontales hacia Tiny Tapeout |
| `SPI_FLASH_CONNECTOR1`, `SPI_RAM_CONNECTOR1` | `Conn_01x06_Pin` | `PinSocket_1x06_P2.54mm_Vertical` | 2 | Zócalos hembra verticales 1×6 para los módulos SPI Flash y SPI RAM |
| `SPI_BRIDGE1` | `Conn_01x06_Pin` | `PinHeader_1x06_P2.54mm_Vertical` | 1 | Header macho vertical 1×6 para puente/programador SPI externo |
| `SPI_ANAL1` | `Conn_02x05_Odd_Even` | `IDC-Header_2x05_P2.54mm_Vertical` | 1 | Conector IDC vertical 2×5 para analizador lógico |

---

## Submódulo incluido: Módulo SPI RAM (`moduloRAM/`)

El repositorio incluye además el diseño en KiCad de un módulo breakout auxiliar en [`moduloRAM/`](moduloRAM/) basado en la memoria **SPI F-RAM `FM25V02`** (256 Kbit / 32 KB, encapsulado `SOIC-8`), con resistencias *pull-up* de `10 kΩ` (`R1`, `R2`) en `/WP` y `/HOLD`, capacitor de desacoplo (`C1`) y header vertical `J1` (`1×6`, orden `DI, CLK, GND, DO, CS, VCC`) compatible pin a pin con `SPI_RAM_CONNECTOR1`.

| Esquemático (`FM25V02`) | Diseño 2D de la PCB |
| :---: | :---: |
| ![Esquemático del módulo SPI RAM FM25V02](docs/images/modulo_ram_esquematico.png) | ![Layout 2D del módulo SPI RAM](docs/images/modulo_ram_layout_2d.png) |

| Vista 3D del diseño | Módulo fabricado y ensamblado |
| :---: | :---: |
| ![Vista 3D del módulo SPI RAM](docs/images/modulo_ram_3d_iso.png) | ![Módulo SPI RAM FM25V02 fabricado y ensamblado](docs/images/FOTO_MODULO_RAM.jpeg) |

---

## Estructura del repositorio

```text
PCB_TT/
├── PLAQUITA.kicad_pro          # Proyecto principal de KiCad
├── PLAQUITA.kicad_sch          # Esquemático principal
├── PLAQUITA.kicad_pcb          # Diseño PCB (2 capas, 80.6 x 41.0 mm)
├── moduloRAM/                  # Diseño KiCad del módulo SPI RAM (FM25V02)
├── vectores/                   # Capas exportadas en formato SVG listas para fabricación
├── docs/images/                # Capturas del esquemático, layout 2D, renders 3D y foto real
├── LICENSE                     # Licencia MIT
└── README.md                   # Esta documentación
```

---

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
