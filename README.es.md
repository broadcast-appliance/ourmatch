[English](README.md) · **Español**

<h1 align="center">OurMatch</h1>

<p align="center">
  <strong>Transmití el partido con marcador, relato y repeticiones.</strong><br>
  Hecho para el club del barrio: una sola persona lleva el partido, los resultados y la llave de todo el torneo.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

El que no pudo ir a la cancha quiere saber quién juega, cómo van, cómo fue ese gol y con quién sigue en la llave.
OurMatch pone todo eso en pantalla y en la página del torneo, con una sola persona a cargo.

## Qué podés hacer

- **Pegar los equipos y tener el torneo armado.** Eliminación, todos contra todos o grupos y después llave: salen los
  cruces, las horas y las canchas. Si se juega todos los sábados, una fecha por semana.
- **Llevar el partido con un toque.** «Gol», y cambian el marcador que ve el público, la tabla y la página. Quién lo hizo
  y las tarjetas, tocando el número.
- **Pasarle el marcador a otro.** Lee un código con su celular y carga los goles al lado de la cancha. No puede tocar
  nada más.
- **Ver el árbol del torneo.** El ganador pasa solo a la ronda siguiente, hasta el campeón. Un clic lo muestra al público.
- **Cargar o corregir cualquier resultado.** La tabla y la llave se rehacen solas.
- **Seguir aunque el sábado se complique.** Atrasos, penales, un partido suspendido por lluvia que sigue otro día.
- **Cuidar a los chicos.** De fábrica el público ve «Nº 9», no el nombre.
- **Terminar en dos minutos.** Copiás la planilla para la liga, los resultados para el grupo y en qué minuto del video
  empieza cada partido.
- **Mostrar de nuevo la jugada.** El botón de repetición está siempre a mano.
- **Cambiar de cámara tocando lo que ves.** Cada escena es una miniatura.
- **Sumar relatores que no están en la cancha.** Entran desde el navegador con un enlace, y nivelás sus voces con
  el ambiente.
- **Llenar el entretiempo.** Los carteles de los patrocinadores se turnan solos con el resultado. La música y los videos,
  listos para salir.
- **Transmitirlo y guardarlo.** Salís por YouTube o Facebook, y la grabación queda en tu computadora.
- **Pedir lo que necesitás con tus palabras.** «Cargá los equipos y los números de las camisetas», «Vamos veinte
  minutos atrasados». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con un partido armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Partido** | Marcador, tiempo, relato y repeticiones |
| **Torneo** | Varios partidos, resultados, tabla y llave |

Siete pasos dejan todo listo: equipos, cámaras, si juegan menores, relato, entretiempo, página y terminar.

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
