# Pisca-pisca

## Intuito e Objetivo

Este projeto tem como objetivo demonstrar o funcionamento básico de um microcontrolador Arduino através do controle de LEDs. O projeto apresenta duas implementações:

1. **LED Integrado**: Utiliza o LED interno do Arduino Uno (conectado ao pino 13) para demonstrar o conceito básico de saída digital
2. **LED Externo**: Implementa um circuito com LED externo conectado via protoboard, mostrando como controlar componentes externos

O projeto ilustra conceitos fundamentais de eletrônica e programação embarcada, incluindo:
- Configuração de pinos digitais como saída
- Controle temporal através de delays
- Montagem de circuitos básicos com componentes externos
- Uso de resistores para proteção de componentes

## Demonstração do Projeto

### LED Integrado

**Simulação no Tinkercad:**
![Simulação LED Integrado](parte1.png)

**Demonstração Real:**
<video width="320" height="240" controls>
  <source src="IntegradedLedIRL.mp4" type="video/mp4">
  Seu navegador não suporta o elemento de vídeo.
</video>

### LED Externo

**Circuito no Tinkercad:**
![Circuito LED Externo](parte2Circuito.png)

**Código do LED Externo:**
![Código LED Externo](parte2Codigo.png)

**Demonstração Real:**
<video width="320" height="240" controls>
  <source src="externalLedIRL.mp4" type="video/mp4">
  Seu navegador não suporta o elemento de vídeo.
</video>

## Componentes Utilizados

### LED Externo
- Arduino Uno (microcontrolador)
- Protoboard (plataforma de conexão)
- LED externo
- Resistor (220Ω-1kΩ para proteção)
- Cabos de conexão

### LED Integrado
- Arduino Uno (utilizando LED interno no pino 13)
- Apenas cabo USB para alimentação e programação

## Comportamento Esperado

Em ambos os casos, o LED deve piscar em intervalos regulares, alternando entre os estados ligado e desligado. O projeto demonstra o controle básico de saídas digitais e serve como base para projetos mais complexos de eletrônica e programação embarcada.