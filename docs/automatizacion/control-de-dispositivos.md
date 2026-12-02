---
title: "Control de dispositivos"
version: "v4.2.7"
last_updated: "2026-12-02"
owner: "Product"
status: "stable"
---

# Control de dispositivos

El disparador **Control de dispositivos** envía una orden a un equipo cuando un [monitoreo](./monitoreos.md) entra en el estado que elijas. Sirve para automatizar acciones simples, por ejemplo encender el aire acondicionado cuando la temperatura sube y apagarlo cuando vuelve a la normalidad.

Puede controlar dos tipos de equipo:

- **Aires acondicionados Sensibo**: eliges encendido, modo, temperatura y ventilador.
- **Gateways**: escribes el registro y el valor que el gateway debe enviar a uno de sus equipos.

:::info-yellow
La orden llega al equipo real sin pedir confirmación. Revisa las reglas del monitoreo antes de habilitar el disparador.
:::

## Antes de empezar

- Necesitas permiso para modificar monitoreos en la cuenta.
- El equipo debe estar registrado en la cuenta. Un Sensibo debe tener en Clickie el mismo identificador que tiene en Sensibo; si no coincide, la orden no lo encuentra.
- Para un gateway necesitas los datos exactos de su configuración: el nombre del equipo, el registro, el tipo de comunicación y el valor. Si no los tienes, pídelos al equipo de Clickie.

## Agregar el disparador

:::steps
1. **Monitoreo**: abre el monitoreo y entra en **Disparadores**.
2. **Tipo**: añade un disparador y elige **Control de dispositivos**.
3. **Estados**: marca el estado que debe enviar la orden, por ejemplo **ALARMA**.
4. **Dispositivo**: busca el equipo por su identificador o por su modelo. Si escribes “Sensibo”, aparecen todos los Sensibo de la cuenta.
5. **Ajustes**: completa los campos que aparecen para ese tipo de equipo.
6. **Reintentar durante**: elige cuánto tiempo seguir intentando si la orden no llega.
7. **Guardar**: deja el disparador habilitado para que actúe.
:::

La lista **Dispositivo** muestra los gateways y los Sensibo de la cuenta, con su identificador y su modelo. Al elegir uno, el formulario muestra sólo los campos de ese tipo de equipo. Si después eliges un equipo de otro tipo, los campos anteriores se vacían.

El patrón horario, la zona horaria, el aviso al comenzar el horario activo y la repetición funcionan igual que en los demás disparadores. Consulta **Configurar los avisos** en [Monitoreos](./monitoreos.md).

Los disparadores creados antes con el nombre **Control Gateway** siguen funcionando con sus datos.

## Opciones para un Sensibo

| Campo | Opciones | Qué hace |
| --- | --- | --- |
| Encendido | Sin cambios, Encender, Apagar | Enciende o apaga el aire. |
| Modo | Sin cambios, Frío, Calor, Solo ventilador, Deshumidificar, Automático | Cambia el modo de funcionamiento. |
| Temperatura (°C) | Un número, por ejemplo 23 o 22,5 | Fija la temperatura objetivo. Déjala vacía para no cambiarla. |
| Ventilador | Sin cambios, Automático, Silencioso, Bajo, Medio bajo, Medio, Medio alto, Alto, Máximo | Cambia la velocidad del ventilador. |

- Sólo se envían los ajustes que cambias. Los que dejas en **Sin cambios** quedan como estén en el equipo.
- Cambia al menos un ajuste. Si dejas todos en **Sin cambios**, la orden falla cada vez que el disparador actúa.
- Elige valores que el equipo admita. Si el aire no tiene ese modo, esa velocidad o esa temperatura, rechaza la orden.
- Si al cambiar de modo un ajuste que no tocaste deja de ser válido, por ejemplo la velocidad del ventilador, se ajusta a un valor que el nuevo modo admite.

## Opciones para un gateway

| Campo | Qué escribir |
| --- | --- |
| Nombre del dispositivo | El nombre del equipo dentro de la configuración del gateway. |
| Nombre del registro | El registro que se va a escribir, tal como aparece en esa configuración. |
| Tipo de comunicación | Cómo se comunica el gateway con el equipo, por ejemplo **rtu** o **tcp**. |
| Valor a enviar | El valor que se escribe en el registro, por ejemplo **1** para encender y **0** para apagar. |

Los cuatro datos se escriben a mano y deben coincidir exactamente con la configuración del gateway. Clickie no los valida al guardar: si alguno no coincide, el equipo no cambia.

## Cómo actúa

:::steps
1. **Se dispara**: cuando el monitoreo entra en uno de los **Estados** elegidos, Clickie envía la orden en ese momento. Fuera del patrón horario, el disparador no actúa.
2. **Se repite si lo configuraste**: con **Repetición**, la orden se vuelve a enviar mientras el estado continúa. Repetir la misma orden deja el equipo igual, así que sirve para reponer un ajuste que alguien cambió a mano.
3. **Reintenta si no llega**: si la orden falla, por ejemplo porque el aire está desconectado o el servicio del fabricante no responde, Clickie la reintenta cada minuto y medio, aproximadamente.
4. **Se detiene al vencer el plazo**: cuando termina el tiempo de **Reintentar durante**, Clickie deja de intentarlo y descarta la orden. Una orden vencida nunca se ejecuta tarde.
:::

**Reintentar durante** ofrece 15 minutos (valor por defecto), 30 minutos, 1 hora, 2 horas, 6 horas, 12 horas y 24 horas. El plazo se cuenta desde que el disparador actuó. Usa un plazo corto si la acción sólo sirve en el momento, y uno largo si debe cumplirse aunque el equipo se reconecte más tarde.

Lo que cuenta como orden cumplida depende del equipo:

| Equipo | Orden cumplida | Cuándo se reintenta |
| --- | --- | --- |
| Sensibo | Sensibo confirmó el cambio. | El aire está desconectado, Sensibo no responde o rechaza la orden. |
| Gateway | La orden llegó al gateway. Clickie no comprueba que el equipo haya cambiado. | Clickie no logró entregar la orden al gateway. |

## Ejemplo: climatizar la sala de equipos

La **Sala de equipos** tiene un aire Sensibo y un monitoreo **Temperatura alta** que pasa a **ALARMA** sobre 27 °C. Estos valores ilustran la configuración; usa los de tu instalación.

| Disparador | Estados | Ajustes del Sensibo | Reintentar durante |
| --- | --- | --- | --- |
| Encender el aire | ALARMA | Encendido: Encender · Modo: Frío · Temperatura: 22 | 1 hora |
| Apagar el aire | OK | Encendido: Apagar | 30 minutos |

Cuando la temperatura supera el límite, el primer disparador enciende el aire en frío a 22 °C. Si el aire está desconectado, Clickie lo intenta durante una hora. Cuando el monitoreo vuelve a **OK**, el segundo disparador lo apaga.

## Ejemplo: devolver el setpoint a su rango

En la **Sala de reuniones** el aire debe programarse entre 22 y 25 °C, pero a veces alguien lo deja en 18 °C. Este monitoreo detecta un setpoint fuera de ese rango y lo devuelve a 24 °C. Estos valores ilustran la configuración; usa los de tu instalación.

:::steps
1. **Monitoreo**: crea **Setpoint fuera de rango**, con ventana de **15 minutos** y frecuencia de **5 minutos**.
2. **Métrica**: en **Reglas**, elige el setpoint del Sensibo. Su nombre termina en **target_temperature**, por ejemplo **Sensibo Sala de reuniones target_temperature**.
3. **Condición**: elige **Fuera de rango**, límite inferior **22**, superior **25** y umbral **100 %**. Así, un cambio breve que alguien corrige por su cuenta no dispara la orden.
4. **Disparador**: añade **Control de dispositivos** para el estado **ALARMA**, elige el Sensibo y escribe **24** en **Temperatura (°C)**. Deja **Encendido**, **Modo** y **Ventilador** en **Sin cambios**.
5. **Reintentar durante**: elige **30 minutos**, por si el aire está desconectado.
:::

Cuando el setpoint pasa toda la ventana fuera del rango, el monitoreo cambia a **ALARMA** y el disparador lo devuelve a 24 °C. Como **Encendido** queda en **Sin cambios**, un aire apagado sigue apagado: sólo cambia su temperatura programada.

El monitoreo ve el nuevo setpoint cuando la integración de Sensibo vuelve a leer el equipo, según su intervalo de lectura, y pasa a **OK** en la evaluación siguiente. Si alguien vuelve a sacarlo del rango, el monitoreo regresa a **ALARMA** y el disparador lo corrige otra vez.

Con un termostato conectado a un gateway el ejemplo es el mismo, pero el disparador escribe el setpoint en su registro. El valor debe ir en el formato que espera ese registro; si no lo conoces, pídelo al equipo de Clickie.

## Si algo no funciona

| Situación | Qué revisar |
| --- | --- |
| El equipo no aparece en **Dispositivo**. | Sólo aparecen gateways y Sensibo de la cuenta. Búscalo por su identificador o escribe su modelo, por ejemplo “Sensibo”. |
| El Sensibo no cambió. | Comprueba que esté conectado, que hayas cambiado al menos un ajuste y que el equipo admita los valores elegidos. Si estuvo desconectado más tiempo que el plazo, la orden se descartó. |
| El equipo del gateway no cambió. | Revisa que los cuatro datos coincidan exactamente con la configuración del gateway. |
| La orden se envía varias veces. | Revisa la **Repetición** del disparador. |
| La orden no se envió en el horario esperado. | Revisa el patrón horario y su zona horaria. |
