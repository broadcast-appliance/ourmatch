[English](README.md) · **Español**

<h1 align="center">OurMatch</h1>

<p align="center">
  <strong>Transmití el partido con marcador, relato y repeticiones.</strong><br>
  Hecho para el club del barrio: una sola persona lleva el marcador, el tiempo y las cámaras.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

El que no pudo ir a la cancha quiere saber tres cosas: quién juega, cómo van y cómo fue ese gol. OurMatch pone las
tres en pantalla, con una sola persona a cargo.

## Qué podés hacer

- **Cambiar el marcador con un clic.** Apretás «Gol» en el equipo que lo hizo y el marcador que ve el público
  cambia. También están el primer tiempo, el entretiempo, el segundo y el final.
- **Mostrar de nuevo la jugada.** El botón de repetición está siempre a mano.
- **Cambiar de cámara tocando lo que ves.** Cada escena es una miniatura.
- **Sumar relatores que no están en la cancha.** Entran desde el navegador con un enlace, y nivelás sus voces con
  el ambiente.
- **Llenar el entretiempo.** Música, videos y los carteles de los patrocinadores, listos para salir.
- **Transmitirlo y guardarlo.** Salís por YouTube o Facebook, y la grabación queda en tu computadora.
- **Pedir lo que necesitás con tus palabras.** «Cargá los equipos y los números de las camisetas», «Armá la
  tabla». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

## Arrancá con un partido armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Partido** | Marcador, tiempo, relato y repeticiones |
| **Torneo** | Varios partidos y tabla de posiciones |

Seis pasos te llevan desde las cámaras hasta la grabación: preparar, relato, partido, marcador, entretiempo y
terminar.

Cuatro temas cambian todo el aspecto con un clic: Cancha, Polvo de ladrillo, Cancha azul y Estadio de noche.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourmatch.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourmatch/BASE)"
make deps
make app VERSION_ARCHIVO=../ourmatch/version.json BUILD_DIR=build/ourmatch
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurMatch es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
