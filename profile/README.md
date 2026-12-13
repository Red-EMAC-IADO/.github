<p align="center">
  <img src="avatar-emac-iado.png" alt="Red EMAC-IADO" width="140">
</p>

<h1 align="center">Red EMAC-IADO</h1>

<p align="center">
  <b>Estaciones de Monitoreo Ambiental Costero</b><br>
  Instituto Argentino de Oceanografía (IADO, CONICET-UNS) · Bahía Blanca, Argentina<br>
  <a href="https://emac.iado-conicet.gob.ar/">emac.iado-conicet.gob.ar</a>
</p>

---

La **Red EMAC** es un sistema de estaciones y boyas para medir variables del
aire, del agua y del suelo en la costa: oleaje, viento, presión, humedad,
conductividad, salinidad, sedimentos en suspensión y más. Las estaciones son
modulares, de bajo costo y compatibles con sensores comerciales; registran
datos cada pocos minutos y los transmiten por 3G/4G a un servidor central en
el IADO. Hoy la red tiene unas 40 estaciones y boyas.

En esta organización publicamos el **hardware y el software abiertos** de la
red: cada sensor o desarrollo tiene su repositorio con el firmware, la placa
(KiCad), los modelos 3D (STEP), las pruebas y los manuales.

## Repositorios

| Repositorio | Qué es | Estado |
|---|---|---|
| **datalogger-emac** | Datalogger EMAC: el centro de todas las estaciones y boyas | Próximamente |
| [**sensor-olas-imu**](https://github.com/Red-EMAC-IADO/sensor-olas-imu) | IMU-3070-DA, sensor inercial de oleaje y compás (Raspberry Pi Pico, MicroPython) | Firmware 1.7 |
| **microboya** | Microboya EMAC | Próximamente |
| **lancha-dron** | Lancha dron para relevamientos | Próximamente |
| **estacion-costera** | Estación meteorológica y oceanográfica costera | Próximamente |
| **modelos-3d** | Piezas y diseños 3D (STEP) de la red | Próximamente |

Las versiones se marcan con etiquetas (`v1.7`, `v1.8`, …) y cada una tiene su
lista de cambios. Los cambios se proponen con *pull requests*, que corren
pruebas automáticas antes de cargar algo en un equipo.

## Responsable

**Dr. Ing. Alejandro J. Vitale**
Doctor en Ingeniería Electrónica. Investigador Asistente del CONICET,
vicedirector del Instituto Argentino de Oceanografía (IADO, CONICET-UNS) y
profesor de la Universidad Nacional del Sur. Integra el equipo del IADO desde
2005, donde desarrolla instrumental oceanográfico y ambiental de bajo costo,
y es titular de la Red EMAC.

ORCID: [0000-0002-8654-2075](https://orcid.org/0000-0002-8654-2075)

## Publicaciones

- Nogueira, Vitale et al. (2025). *HardwareX* 22, e00657: boya EMAC V3.0 y
  validación de la altura de olas del sensor IMU en el Golfo San Matías.

## Licencia

Salvo que un repositorio diga otra cosa, el código y el hardware se publican
bajo **GNU GPL v3**.

<p align="center">
  <img src="emac-logo.png" alt="EMAC · IADO · CONICET · UNS" height="56">
</p>
