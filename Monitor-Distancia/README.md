# Monitor de distância com Arduino

Este projeto transforma leituras de um sensor ultrassônico em níveis de proximidade exibidos em um LCD 16x2 e em um display de 7 segmentos. Uma mensagem correspondente também pode ser acompanhada pela porta serial.

## Componentes

- Arduino Uno ou Mega
- Sensor ultrassônico HC-SR04
- Display LCD 16x2
- Display de 7 segmentos
- Protoboard, fios jumpers e resistores

## Circuito

Neste protótipo foi utilizado um Arduino Mega. O projeto original também foi montado em Arduino Uno com placa de expansão, mantendo as mesmas conexões principais.

<p align="center">
  <img src="./circuit.jpg" alt="Circuito do monitor de distância" width="520">
</p>

## Funcionamento

O Arduino calcula a distância em centímetros, converte o resultado em intervalos de 20 cm e atualiza os dois displays:

- `0` a `180 cm`: faixa monitorada com informações de segurança no LCD e número no display de 7 segmentos.
- Acima de `180 cm`: mensagem `Sem Alvo` no LCD e animação do ponto no display.
- A alteração de mensagem é enviada pela porta serial somente quando o texto muda.

As leituras são realizadas a cada 500 ms. A comunicação serial usa `9600 baud`.

## Executando

1. Instale no Arduino IDE as bibliotecas `LiquidCrystal` e `Ultrasonic`.
2. Abra [src/script.ino](./src/script.ino).
3. Selecione a placa e a porta serial utilizadas.
4. Compile e carregue o programa.
5. Mantenha o sensor voltado para a área que será monitorada.

## Imagens

<p align="center">
  <img src="./img_1.jpg" alt="Montagem do protótipo" width="420">
  <img src="./img_2.jpg" alt="Sistema em funcionamento" width="420">
</p>
