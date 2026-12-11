# D&D5e Death Token Effects

**Español** | [English](README.en.md)

<p align="center">
  <img src="docs/foundry/assets/banner-death-token-effects-es.webp" alt="D&amp;D5e Death Token Effects">
</p>

[![Última versión](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/dnd5e-death-token-effects?label=versi%C3%B3n)](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest)
[![Descargas totales](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/dnd5e-death-token-effects/total?label=descargas%20totales)](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases)

Módulo de Foundry VTT para dnd5e. Muestra un icono y un borde en el token según los fallos de salvación de muerte. Puede aplicar **Muerto** y retirar **Ensangrentado** automáticamente.

## Compatibilidad

Versiones mínimas y verificadas declaradas para el módulo **1.14.8**.

| Componente | Versión mínima | Versión verificada |
| --- | --- | --- |
| Foundry VTT | 14.367 | 14.371 |
| dnd5e | 6.0.3 | 6.1.2 |

La prueba con Foundry VTT **14.371** y dnd5e **6.1.2** utilizó el ZIP **1.14.7**. Comprobó que el indicador aparece y se retira al curar tokens vinculados y no vinculados. [Informe de QA](https://github.com/foundryvtt-sinregistrar/dnd5e-compatibility-checker/blob/main/reports/qa-foundry-14.371-dnd5e-6.1.2-2026-12-09.md#ciclo-con-los-siete-zip-publicados)

## Instalación

1. En el navegador de complementos de Foundry, selecciona **Instalar módulo**.
2. Pega esta URL en el campo del manifiesto e instala el módulo.

   ```text
   https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest/download/module.json
   ```

Para instalarlo manualmente, descarga el ZIP de la [última versión](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest) y extráelo en `Data/modules/dnd5e-death-token-effects/` dentro del directorio de datos de Foundry. Comprueba que `module.json` esté directamente en esa carpeta y reinicia Foundry.

## Activación y uso

1. Abre un mundo de dnd5e y activa **D&D5e Death Token Effects** en el gestor de módulos.
2. Usa un token en la escena. El módulo actualiza el indicador cuando cambian los puntos de golpe (PG) o el número de fallos de salvación de muerte.

| PG y fallos de salvación de muerte | Indicador del módulo | Estados del actor |
| --- | --- | --- |
| Más de 0 PG | Oculto | Retira **Muerto** si se habilita ese ajuste |
| 0 PG o menos, 0 fallos | Icono al 12 % y borde (oculto por defecto) | Sin cambios de estado |
| 0 PG o menos, 1 fallo | Icono al 25 % y borde | Sin cambios de estado |
| 0 PG o menos, 2 fallos | Icono al 50 % y borde | Sin cambios de estado |
| 0 PG o menos, 3 o más fallos | Icono al 80 % y borde | Aplica **Muerto** y retira **Ensangrentado**, según sus ajustes respectivos |

La tabla muestra las opacidades predeterminadas del icono. Al recuperar PG se retiran el icono y el borde. La retirada automática de **Muerto** está desactivada por defecto. Los cambios automáticos de estado se ejecutan desde el cliente del DJ.

El icono se dibuja en la esquina inferior derecha, con un margen de 3 px y una orientación que compensa el giro del token. El icono y el borde se superponen a la imagen original y permiten seguir usando el doble clic sobre el token.

## Configuración

Como DJ, abre **Configurar ajustes → Ajustes de módulos → D&D5e Death Token Effects**.

| Ajuste | Valor predeterminado |
| --- | --- |
| **Imagen superpuesta** | `systems/dnd5e/icons/svg/statuses/dead.svg` |
| **Color de la imagen superpuesta** | `#8B0000` |
| **Transparencia con 1 fallo de muerte** | `0.25` |
| **Transparencia con 2 fallos de muerte** | `0.50` |
| **Transparencia con 3+ fallos de muerte** | `0.80` |
| **Mostrar icono con 0 fallos** | Desactivado |
| **Transparencia con 0 fallos** | `0.12` |
| **Ajustar imagen superpuesta a la cuadrícula del token** | Activado |
| **Tamaño del icono respecto al token** | `0.50` |
| **Aplicar estado Muerto con 3+ fallos** | Activado |
| **Quitar estado Ensangrentado al morir** | Activado |
| **Aplicar Muerto como overlay de estado** | Desactivado |
| **Quitar Muerto al recuperar HP** | Desactivado |

El color de la imagen superpuesta se aplica al icono y al borde. La opacidad con cero fallos se usa al habilitar **Mostrar icono con 0 fallos**. El ajuste **Aplicar Muerto como overlay de estado** añade la superposición de estado de Foundry al aplicar **Muerto**. El indicador propio del módulo sigue la tabla de PG y fallos.

## Capturas de pantalla

Secuencia desde los PG completos hasta el tercer fallo de salvación de muerte.

| Estado | Captura |
| --- | --- |
| PG completos | ![Token sin heridas](docs/images/status-demo/01-full-hp.png) |
| Mitad de PG | ![Token malherido](docs/images/status-demo/02-half-hp.png) |
| 1 PG | ![Token con 1 HP](docs/images/status-demo/03-one-hp.png) |
| 0 PG y ningún fallo | ![Token moribundo a 0 HP](docs/images/status-demo/04-zero-hp-dying.png) |
| 1 fallo de salvación de muerte | ![Token con 1 fallo de muerte](docs/images/status-demo/05-death-save-failure-1.png) |
| 2 fallos de salvación de muerte | ![Token con 2 fallos de muerte](docs/images/status-demo/06-death-save-failure-2.png) |
| 3 fallos con el estado Muerto | ![Token muerto con 3 fallos](docs/images/status-demo/07-death-save-failure-3-dead.png) |

## Actualización

Actualiza el módulo desde el navegador de complementos de Foundry. Consulta el [historial de cambios](CHANGELOG.md) para ver las correcciones y las versiones verificadas.

## Limitaciones

El indicador depende de los PG y de los fallos registrados por dnd5e. El sistema se encarga de las tiradas de salvación de muerte y de su resolución.

## Soporte

Comunica problemas en las [incidencias del módulo](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/issues). Incluye las versiones de Foundry VTT, dnd5e y el módulo, y especifica si el token está vinculado.

## Desarrollo

- [Documentación técnica y flujo de publicación](DEVELOPER.md).
- [Criterio de versionado](CHANGELOG.md).
- [Generación del banner de Foundry](docs/foundry/README.md).

## Licencia y créditos

Módulo mantenido por `foundryvtt-sinregistrar`. [Licencia MIT](LICENSE)
