# Projetos Arduino

Colecao de experimentos de prototipagem embarcada desenvolvidos com Arduino.

## Projetos

| Projeto | Aplicacao | Entradas | Saidas |
|---|---|---|---|
| [Monitor de distancia](#1-monitor-de-distancia) | Avaliacao visual da proximidade de um objeto | Sensor ultrassonico HC-SR04 | LCD 16x2, display de 7 segmentos e porta serial |
| [Display UEPB](#2-display-uepb) | Demonstracao de multiplexacao em display de 7 segmentos | Nenhuma | Letras `UEPB` em display de 4 digitos |
| [Display conectado ao servidor](#3-display-conectado-ao-servidor) | Apresentacao de conteudo armazenado em servidor | Banco de dados por HTTP | LCD 16x2 |
| [Carro autonomo](#4-carro-autonomo) | Movimentacao aleatoria com evitacao de colisao | Sensor ultrassonico, potenciometro e botao | Dois motores, LEDs frontais, de freio e de seta |

---

## 1. Monitor de distancia

Um sistema de monitoramento que usa um sensor ultrassonico para medir a distancia entre o Arduino e um objeto. O resultado e convertido em niveis de seguranca e apresentado no LCD e no display de 7 segmentos.

### Componentes

- Arduino Uno ou Mega
- Sensor ultrassonico HC-SR04
- Display LCD 16x2
- Display de 7 segmentos
- Resistores e fios jumpers
- Protoboard

### Funcionamento

O sensor mede a distancia em centimetros a cada 500 ms. As leituras sao divididas em intervalos de 20 cm:

- Distancias menores ou iguais a 180 cm sao exibidas no LCD e no display de 7 segmentos.
- Acima da faixa monitorada, o ponto pisca e a mensagem `Sem Alvo` e exibida.
- Alteracoes de mensagem sao enviadas pela porta serial.

> [Codigo-fonte Arduino](./Monitor-Distancia/src/script.ino)

---

## 2. Display UEPB

Projeto didatico que apresenta as letras `U`, `E`, `P` e `B` em um display de 7 segmentos com quatro digitos.

### Componentes

- Arduino
- Display de 7 segmentos
- Resistores limitadores de corrente
- Fios e protoboard

### Funcionamento

Cada letra e definida por uma combinacao de segmentos. O codigo contem o mapeamento dos pinos `a` a `g`, dos quatro digitos e da matriz que representa `UEPB`.

> [Codigo-fonte Arduino](./Display-UEPB/src/script.ino)

---

## 3. Display conectado ao servidor

Sistema que consulta uma mensagem em um banco de dados por meio de uma pagina PHP e envia o resultado para o Arduino. O microcontrolador exibe o texto em um LCD 16x2.

### Componentes

- Arduino
- Display LCD 16x2
- Servidor web com PHP
- Banco de dados
- Cabo USB
- Computador com Python

### Funcionamento

Um script PHP consulta o banco, um cliente Python recebe a resposta por HTTP e envia a mensagem pela porta serial para o Arduino.

> [Codigo-fonte Arduino](./LCD-Servidor-Banco-Dados/src/script.ino)

---

## 4. Carro autonomo

Chassis com movimentacao dinamica controlada pelo Arduino. O sistema altera aleatoriamente a direcao, ajusta a velocidade pelo potenciometro e usa um sensor ultrassonico para desviar de possiveis colisoes.

### Componentes

- Arduino
- Chassis Smart Car
- Dois motores
- Sensor ultrassonico
- Potenciometro
- Botao
- LEDs frontais, de freio e de seta

### Funcionamento

O carro se movimenta para frente, faz breques ou vira para os lados por intervalos aleatorios. Ao detectar um obstaculo a uma distancia inferior ao limite configurado, ele escolhe uma direcao lateral, desvia e continua o percurso.

> [Codigo-fonte Arduino](./Carro-Autonomo/src/script.ino)

---

## Organizacao do repositorio

```text
Projetos-Arduino/
├── Monitor-Distancia/
│   └── src/script.ino
├── Display-UEPB/
│   └── src/script.ino
├── LCD-Servidor-Banco-Dados/
│   └── src/script.ino
└── Carro-Autonomo/
    └── src/script.ino
```

## Requisitos comuns

- Arduino IDE
- Placa Arduino configurada corretamente
- Bibliotecas utilizadas por cada projeto
- Resistores adequados aos componentes
- Fonte ou alimentacao USB compativel

## Aviso de montagem

Confira tensao, polaridade e pinagem antes de energizar os circuitos. Desligue a alimentacao ao alterar conexoes e use resistores adequados em displays e LEDs.
