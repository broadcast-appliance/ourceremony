[English](README.md) · **Español**

<h1 align="center">OurCeremony</h1>

<p align="center">
  <strong>Cada nombre en pantalla y cada momento a tiempo.</strong><br>
  Llevá una colación o un acto escolar desde una sola ventana: el programa, la música, las cámaras y los nombres.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

En un acto, la misma persona suele poner el himno, buscar el nombre que sigue y filmar con el celular. OurCeremony
pone todo el programa en orden. Apretás «Siguiente» y el acto avanza.

## Qué podés hacer

- **Seguir el programa paso a paso.** Apertura, himno, discursos, entrega y cierre. Cada momento dice cuánto
  debería durar, y un solo botón lleva al que sigue.
- **Mostrar el nombre y la foto de cada egresado.** Los cargás como láminas y las vas pasando a medida que suben.
- **Tener listos el himno y la música.** Los ponés en orden antes de empezar, así nadie busca un archivo delante
  del público.
- **Elegir qué se ve en cada pantalla del salón.** El escenario, los nombres o el título del acto.
- **Compartirlo con las familias que no pudieron ir.** Grabás el acto, lo transmitís por YouTube y les pasás una
  página con el enlace.
- **Pedir lo que necesitás con tus palabras.** «Armá la colación con la lista de egresados», «Escribí las palabras
  de cierre». El asistente incluido lo arma.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

## Arrancá con un acto armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Acto patrio o aniversario** | Himno, bandera y discursos |
| **Colación de grado** | Cada egresado, con su nombre en pantalla |

Seis pasos te llevan desde la lista de nombres hasta la grabación: preparar, nombres, himno y música, pantallas,
el acto y terminar.

Cuatro temas cambian todo el aspecto con un clic: Patio, Otoño, Primavera y Gala.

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
git clone https://github.com/broadcast-appliance/ourceremony.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourceremony/BASE)"
make deps
make app VERSION_ARCHIVO=../ourceremony/version.json BUILD_DIR=build/ourceremony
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

OurCeremony es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
