<div align="center">

<img src="docs/logo.png" width="96" alt="Cinema Reservas">

# Cinema Reservas

**Gestor de reservas de eventos para fotógrafos, videógrafos y productoras.**
Reservas, calendario, pagos del equipo y metas de ventas en un solo lugar,
100 % en tu computadora.

[![Última versión](https://img.shields.io/github/v/release/alejandropiedrasanta1-ui/cinema-reservas?label=versi%C3%B3n&color=7c3aed)](https://github.com/alejandropiedrasanta1-ui/cinema-reservas/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%7C%20Intel-111?logo=apple&logoColor=white)
![Licencia perpetua](https://img.shields.io/badge/licencia-perpetua-ec4899)

[**⬇️ Descargar**](https://github.com/alejandropiedrasanta1-ui/cinema-reservas/releases/latest) · [**🛒 Comprar licencia**](https://cinemaproductions.gumroad.com/l/Cinemaflow) · [Cómo funciona](#cómo-funciona) · [Preguntas frecuentes](#preguntas-frecuentes)

<br>

<img src="docs/capturas/01-panel.jpg" alt="Panel principal de Cinema Reservas" width="900">

</div>

---

## ¿Qué hace?

| | |
|---|---|
| 📅 **Reservas y calendario** | Cada evento con cliente, fecha, hora, lugar, invitados, paquete y ubicaciones. Vista de mes o de lista, y aviso del próximo evento con la cuenta regresiva. |
| 💰 **Cobros claros** | Total, anticipo y saldo de cada reserva, con el porcentaje pagado y la ganancia real después de pagar al equipo. |
| 🧾 **Comprobantes** | Fotos de los comprobantes de pago dentro de cada reserva. Se sincroniza con el programa *Comprobantes Cinema Productions*. |
| 👥 **Socios / equipo** | Fotógrafos, videógrafos y asistentes con su tarifa. La app te dice a quién le toca cobrar y cuánto se le debe. |
| 🎯 **Metas** | Ventas del año, mes por mes, contra la meta que tú pongas. |
| 🎨 **Apariencia** | Colores, estilo de la app y tu propio logo. |
| 🛟 **Respaldos** | Copia automática cada día y copia completa descargable (reservas, comprobantes, historial y clave de licencia) para restaurar todo tras formatear o cambiar de computadora. |
| 🔄 **Actualizaciones** | La app avisa cuando hay versión nueva y se actualiza sola, sin perder datos. |
| 🖧 **Varias computadoras** | Opcional: comparte los datos con un NAS UGREEN o una base MongoDB ([guía](https://github.com/AlejandroPiedrasanta/cinema-reservas-releases/blob/main/GUIA_NAS_UGREEN.md)). |

## Capturas

<table>
<tr>
<td width="50%"><img src="docs/capturas/02-calendario.jpg" alt="Calendario"><br><sub><b>Calendario:</b> eventos del mes y cuenta regresiva al próximo.</sub></td>
<td width="50%"><img src="docs/capturas/03-reserva.jpg" alt="Detalle de una reserva"><br><sub><b>Reserva:</b> datos del evento, cobro, comprobantes y equipo.</sub></td>
</tr>
<tr>
<td><img src="docs/capturas/04-socios.jpg" alt="Socios"><br><sub><b>Socios:</b> a quién le toca cobrar y cuánto se debe.</sub></td>
<td><img src="docs/capturas/05-metas.jpg" alt="Metas"><br><sub><b>Metas:</b> ventas del año y de cada mes.</sub></td>
</tr>
<tr>
<td><img src="docs/capturas/06-apariencia.jpg" alt="Apariencia"><br><sub><b>Apariencia:</b> colores, estilo y logo.</sub></td>
<td><img src="docs/capturas/07-instalador.jpg" alt="Instalador"><br><sub><b>Instalador:</b> sin permisos de administrador y sin internet.</sub></td>
</tr>
</table>

<sub>Las capturas usan datos de ejemplo.</sub>

## Cómo funciona

1. **Compra la licencia** en [Gumroad](https://cinemaproductions.gumroad.com/l/Cinemaflow). La clave te llega por correo.
2. **Descarga el instalador** de tu sistema desde [Releases](https://github.com/alejandropiedrasanta1-ui/cinema-reservas/releases/latest):

   | Sistema | Archivo |
   |---|---|
   | Windows 10 / 11 | `CinemaReservas-<versión>-Setup.exe` |
   | Mac con chip Apple (M1, M2, M3, M4) | `CinemaReservas-<versión>-arm64.dmg` |
   | Mac con Intel | `CinemaReservas-<versión>-x86_64.dmg` |

3. **Instala.**
   - **Windows:** abre el `.exe` y pulsa *Instalar*. No pide permisos de administrador; trae todo incluido y crea el acceso directo en el escritorio.
   - **Mac:** abre el `.dmg` y arrastra *Cinema Reservas* a *Aplicaciones*.
4. **Activa la licencia** la primera vez que abras la app: pega la clave del correo.

   <img src="docs/capturas/08-licencia.jpg" alt="Activar licencia" width="640">

5. **Listo.** Crea tu primera reserva con **+ Nueva reserva**.

> [!NOTE]
> **Mac: «no se puede abrir porque no se puede verificar al desarrollador».**
> La app no está firmada por Apple. En macOS 15 o más nuevo: *Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente*.
> En macOS 14 o anterior: clic derecho sobre la app → *Abrir* → *Abrir*. El `.dmg` trae estas instrucciones en «Si no abre - LEEME.txt».

## Preguntas frecuentes

<details>
<summary><b>¿Necesito internet?</b></summary>

Solo para activar la licencia. Después funciona sin internet: la licencia se revisa cada 7 días cuando hay conexión y sigue funcionando hasta 30 días sin ella.
</details>

<details>
<summary><b>¿En cuántas computadoras puedo usarla?</b></summary>

Cada licencia sirve para 2 computadoras. Es un pago único, sin mensualidades.
</details>

<details>
<summary><b>¿Dónde se guardan mis datos?</b></summary>

En tu computadora, no en la nube:

- Windows: `%LOCALAPPDATA%\CinemaProductions\app\`
- Mac: `~/Library/Application Support/CinemaProductions/app/`

Desde *Base de Datos* puedes elegir otra carpeta (por ejemplo, una sincronizada con tu nube o tu NAS).
</details>

<details>
<summary><b>Voy a formatear o cambiar de computadora, ¿cómo no pierdo nada?</b></summary>

1. En la app: *Base de Datos → Descargar a mi PC*. Guarda ese archivo en un USB o en tu nube: lleva reservas, socios, metas, ajustes, imágenes de comprobantes, el historial de *Comprobantes* y tu clave de licencia.
2. En la computadora nueva instala la app y activa la licencia. La clave también está dentro del archivo de copia (ábrelo con el Bloc de notas).
3. *Base de Datos → Restaurar desde archivo* y elige la copia.
</details>

<details>
<summary><b>¿Cómo actualizo?</b></summary>

La app revisa el [repositorio de descargas](https://github.com/AlejandroPiedrasanta/cinema-reservas-releases). Cuando hay versión nueva, en *Actualizaciones* la descarga e instala; las reservas y los respaldos se conservan.
</details>

---

<details>
<summary><b>Código fuente: estructura y cómo compilar</b></summary>

### Estructura

| Carpeta | Contenido |
|---|---|
| `app_servidor/` | Servidor (FastAPI) + pantallas compiladas (`build/`), licencia (`license_core.py`) y sincronización con Comprobantes |
| `frontend/` | Código de las pantallas (React + Vite) |
| `constructor_instalador/` | Instalador y lanzador de Windows. Interfaz web en `ui_web/` (HTML + Tailwind) |
| `constructor_instalador_mac/` | App y `.dmg` de macOS (`build_mac.sh`) |
| `modo_desarrollo/` | Servidor y pantallas con recarga en vivo, sin licencia |
| `.github/workflows/` | Fabrica y prueba los `.dmg` de Mac en GitHub Actions |
| `docs/capturas/` | Capturas de esta portada |

### Compilar

- **Windows:** `constructor_instalador/build.ps1` genera `CinemaReservas-<versión>-Setup.exe`.
  Requiere `pip install PySide6 pyinstaller pywebview` y el Python embebido
  `python-3.12.10-embed-amd64.zip` (de python.org) en `constructor_instalador/python-embed/`.
- **Mac:** en un Mac, `constructor_instalador_mac/build_mac.sh` (ver [LEEME_MAC.md](constructor_instalador_mac/LEEME_MAC.md)),
  o en GitHub: *Actions → Instalador macOS → Run workflow*.
- **Pantallas:** `modo_desarrollo/compilar_pantallas.ps1` compila `frontend/` a `app_servidor/build/`.

La app necesita una licencia válida para abrirse; el modo desarrollo la omite (`CP_DEV_NO_LICENSE=1`).

</details>

<div align="center"><sub>Hecho por <b>Cinema Productions</b> · Guatemala</sub></div>
