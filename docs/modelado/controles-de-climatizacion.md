---
title: "Controles de climatización"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Controles de climatización

Un [gemelo digital](./gemelos-digitales.md) puede consultar y operar termostatos compatibles. Hay dos superposiciones:

- **Control de Termostato**: un termostato.
- **Control de Grupo de Termostatos**: varios termostatos del gemelo a la vez, incluido el control automático ClickieSmart.

:::info-yellow
Los cambios llegan al equipo real. Usa estos controles sólo para operar los equipos que tengas asignados.
:::

## Añadir un termostato

:::steps
1. **Nueva superposición**: en el editor del gemelo, elige el tipo **Control de Termostato**.
2. **Equipo de clima**: elige el termostato. La lista muestra los equipos con lectura y control configurados en su gateway.
3. **Título**: opcional. Si lo dejas vacío, se usa el nombre del equipo.
4. **Guardar**: coloca el control sobre el equipo en el plano.
:::

Si un termostato no aparece en la lista, su gateway todavía no tiene la lectura y el control configurados. Pide ayuda al equipo de Clickie.

## Consultar y cambiar un termostato

Al consultar el gemelo, pasa el cursor por el control para ver la temperatura y la humedad actuales. Púlsalo para abrir sus ajustes:

1. **Encendido**: enciende o apaga el equipo.
2. **Temperatura programada**: admite de 0 a 50 °C con un decimal. Un valor fuera de ese rango se ajusta al límite.
3. **Modo**: **Frío**, **Calor** o **Ventilación**. En equipos que eligen frío o calor por sí mismos, sólo puedes cambiar la ventilación.
4. **Ventilador**: **Auto**, **Bajo**, **Medio** o **Alto**.
5. **Bloqueo de teclas**: bloquea o libera el teclado del equipo.

Sólo aparecen los ajustes que el equipo admite. Cada cambio queda pendiente hasta que pulsas **Enviar** y lo apruebas en **Confirmar envío**. Sólo se envían los ajustes que cambiaste.

Si un dato no se pudo leer, un aviso lo indica una sola vez, por ejemplo “No se pudo leer: Ventilador.”, y el control correspondiente queda sin valor. Puedes cambiarlo igualmente.

### Entender el resultado

| Estado | Significado |
| --- | --- |
| Aplicado | El gateway confirmó el cambio. |
| Sin confirmar | El gateway no confirmó el cambio a tiempo. Puede haberse aplicado o no: revisa el estado del termostato antes de repetirlo. |
| Error | El gateway rechazó la orden o no respondió. Comprueba su conexión e inténtalo de nuevo. |

Cuando un cambio se confirma, todos los controles de ese termostato en el gemelo muestran el nuevo valor al instante.

## Operar varios termostatos

El **Control de Grupo de Termostatos** sólo pide un título. Lista los **Controles de Termostato** visibles del mismo gemelo, con su nombre. Un termostato oculto por defecto no aparece en el grupo.

:::steps
1. **Seleccionar**: busca termostatos por nombre, márcalos o usa **Seleccionar todos**.
2. **Configurar seleccionados**: cada ajuste empieza en **Sin cambio**. Elige sólo lo que quieres cambiar; pulsa de nuevo una opción elegida para descartarla.
3. **Enviar**: el progreso muestra cuántos termostatos se enviaron.
4. **Revisar**: el resultado muestra el estado de cada termostato o gateway.
:::

Además de los estados anteriores, el grupo puede mostrar **Con aviso**, cuando sólo una parte del cambio se confirmó, y **Omitido**, cuando el termostato está bajo ClickieSmart.

## ClickieSmart

ClickieSmart ajusta automáticamente la climatización de los termostatos de un gateway. Se activa o desactiva desde el **Control de Grupo de Termostatos**, para todos los gateways de los termostatos del grupo. El indicador muestra cuántos gateways lo tienen activado, por ejemplo **2/3 activados**. Si no todos están igual, elige una acción para aplicarla a todos.

Mientras ClickieSmart está activado en un gateway:

- Sus termostatos no pueden cambiarse a mano. El control lo indica y bloquea sus ajustes.
- El grupo no les envía cambios: aparecen como **Omitido** y **Enviar** se desactiva si todos los seleccionados están bajo ClickieSmart.

Al desactivarlo, el gateway deja de ajustar los termostatos y descarta las tareas automáticas pendientes. El estado de ClickieSmart se actualiza cada minuto y al abrir un control. Si no se pudo confirmar, un aviso indica que un cambio manual podría ser sobrescrito.

## Si algo no funciona

| Situación | Qué revisar |
| --- | --- |
| El termostato no aparece en **Equipo de clima**. | Su gateway debe tener la lectura y el control configurados. Pide ayuda al equipo de Clickie. |
| Falta un ajuste, por ejemplo el ventilador. | El equipo no lo admite o su gateway no lo tiene configurado. |
| Los ajustes están bloqueados. | ClickieSmart controla ese termostato. Desactívalo desde el grupo si necesitas operarlo a mano. |
| Un termostato no aparece en el grupo. | Su control debe estar en el mismo gemelo y visible por defecto. |
| El resultado dice **Sin confirmar**. | Espera un momento, revisa el estado del termostato y repite el cambio sólo si no se aplicó. |
