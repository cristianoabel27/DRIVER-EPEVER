# dbus-epever-xtra3210

Driver D-Bus para integração do controlador solar EPEver XTRA3210N com o Victron Cerbo GX (Venus OS).

## Objetivo

Permitir que um controlador EPEver XTRA3210N apareça no Cerbo GX como um carregador solar, exibindo:

- Tensão dos painéis (PV)
- Corrente dos painéis
- Potência dos painéis
- Tensão da bateria
- Corrente de carga
- Potência de carga
- Estado do carregador

## Hardware validado

- Cerbo GX
- Venus OS 3.75
- EPEver XTRA3210N
- USB Serial /dev/ttyACM0
- Modbus RTU 115200 baud
- Slave ID 1

## Status

🚧 Projeto em desenvolvimento.

A comunicação Modbus entre o Cerbo GX e o EPEver já foi validada com sucesso. O desenvolvimento do driver D-Bus está em andamento.
