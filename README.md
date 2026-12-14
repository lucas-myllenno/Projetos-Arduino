# Projetos Arduino

Coleção de experimentos de prototipagem embarcada desenvolvidos com Arduino. Os projetos exploram leitura de sensores, controle de displays, comunicação serial e integração com aplicações externas.

## Projetos

| Projeto | Aplicação | Entradas | Saídas |
|---|---|---|---|
| [Monitor de distância](#1-monitor-de-distancia) | Avaliação visual da proximidade de um objeto | Sensor ultrassônico HC-SR04 | LCD 16x2, display de 7 segmentos e porta serial |
| [Display UEPB](#2-display-uepb) | Demonstração de multiplexação em display de 7 segmentos | Nenhuma | Exibição de `UEPB` em display de 4 dígitos |
| [Display conectado ao servidor](#3-display-conectado-ao-servidor) | Apresentação de conteúdo armazenado em servidor | Banco de dados por HTTP | LCD 16x2 |

---

## 1. Monitor de distancia

Um sistema de monitoramento que usa um sensor ultrassônico para medir a distância entre o Arduino e um objeto. A informação é convertida em faixas de segurança e apresentada simultaneamente no LCD e no display de 7 segmentos.

### Imagens

<p align="center">
  <img src="./Monitor-Distancia/circuit.jpg" alt="Circuito do monitor de distancia" width="520">
</p>

<p align="center">
  <img src="./Monitor-Distancia/img_1.jpg" alt="Montagem do monitor de distancia" width="420">
  <img src="./Monitor-Distancia/img_2.jpg" alt="Sistema em funcionamento" width="420">
</p>

### Componentes

- Arduino Uno ou Mega
- Sensor ultrassônico HC-SR04
- Display LCD 16x2
- Display de 7 segmentos
- Resistores e fios jumpers
- Protoboard

### Funcionamento

O sensor mede a distância em centímetros a cada 500 ms. O resultado é dividido em intervalos de 20 cm:

- Distâncias menores ou iguais a 180 cm são exibidas como níveis de segurança no LCD.
- O display de 7 segmentos mostra o nível correspondente ao intervalo.
- Acima da faixa monitorada, o ponto pisca e a mensagem `Sem Alvo` é exibida.
- Alterações de mensagem são enviadas pela porta serial, evitando repetições desnecessárias.

> [Código-fonte](./Monitor-Distancia/src/script.ino) · [Documentação do projeto](./Monitor-Distancia/README.md)

### Comunicação serial

O sketch usa uma taxa de `9600 baud`. As mensagens podem ser consumidas por um script Python, um aplicativo ou outro dispositivo conectado à porta USB.

---

## 2. Display UEPB

Projeto didático que apresenta as letras `U`, `E`, `P` e `B` em um display de 7 segmentos com quatro dígitos. O exemplo demonstra o mapeamento de segmentos e o acionamento individual dos dígitos.

### Imagens

<p align="center">
  <img src="./Display-UEPB/circuit.jpg" alt="Circuito do display UEPB" width="520">
</p>

<p align="center">
  <img src="./Display-UEPB/img.jpg" alt="Display UEPB em funcionamento" width="420">
</p>

### Componentes

- Arduino
- Display de 7 segmentos, catodo comum ou configuração compatível
- Resistores limitadores de corrente
- Fios e protoboard

### Funcionamento

Cada letra é definida por uma combinação de segmentos. O código contém o mapeamento dos pinos `a` a `g` e dos quatro dígitos, além da matriz que representa `UEPB`.

> [Código-fonte](./Display-UEPB/src/script.ino) · [Documentação do projeto](./Display-UEPB/README.md)

### Observação

A versão original mantém o último caractere ativo no loop principal. Dependendo da polaridade e do tipo do display usado, pode ser necessário ajustar resistores e a lógica de nível alto/baixo dos pinos.

---

## 3. Display conectado ao servidor

Sistema que consulta uma mensagem em um banco de dados por meio de uma página PHP e envia o resultado para o Arduino. O microcontrolador exibe o texto em um LCD 16x2.

### Imagens

<p align="center">
  <img src="./LCD-Servidor-Banco-Dados/circuit.jpg" alt="Circuito do display conectado ao servidor" width="520">
</p>

<p align="center">
  <img src="./LCD-Servidor-Banco-Dados/img_1.jpg" alt="String carregada pelo banco de dados" width="420">
  <img src="./LCD-Servidor-Banco-Dados/img_2.jpg" alt="Sistema em funcionamento" width="420">
</p>

### Arquitetura

```text
Banco de dados
      ↓
script.php consulta uma tabela e devolve o texto
      ↓
script.py lê a resposta via HTTP
      ↓
Python envia a mensagem pela porta serial
      ↓
Arduino imprime o texto no LCD
```

### Componentes

- Arduino
- Display LCD 16x2
- Servidor web com PHP
- Banco de dados
- Cabo USB
- Computador com Python

### Como executar

1. Configure o acesso ao banco em `script.php`.
2. Hospede `script.php` em um servidor PHP acessível pela rede.
3. Ajuste a URL, a tabela, o identificador e a porta COM em `script.py`.
4. Instale o suporte serial do Python:

   ```bash
   pip install pyserial
   ```

5. Carregue `script.ino` no Arduino e abra a porta em `9600 baud`.
6. Execute o script de integração:

   ```bash
   python src/script.py
   ```

> [Código Arduino](./LCD-Servidor-Banco-Dados/src/script.ino) · [Cliente Python](./LCD-Servidor-Banco-Dados/src/script.py) · [Endpoint PHP](./LCD-Servidor-Banco-Dados/src/script.php) · [Documentação do projeto](./LCD-Servidor-Banco-Dados/README.md)

### Segurança

Os arquivos PHP e Python incluídos são exemplos históricos. Antes de publicar em produção:

- Valide os parâmetros de entrada do PHP e use consultas preparadas.
- Não exponha credenciais ou URLs administrativas.
- Use HTTPS para a comunicação com o servidor.
- Configure tratamento de erros, limite de tamanho da resposta e reconexão serial.

---

## Organização do repositório

```text
Projetos-Arduino/
├── Monitor-Distancia/
│   ├── src/script.ino
│   ├── circuit.jpg
│   └── img_1.jpg / img_2.jpg
├── Display-UEPB/
│   ├── src/script.ino
│   ├── circuit.jpg
│   └── img.jpg
└── LCD-Servidor-Banco-Dados/
    ├── src/
    │   ├── script.ino
    │   ├── script.py
    │   └── script.php
    ├── circuit.jpg
    └── img_1.jpg / img_2.jpg
```

## Requisitos comuns

- Arduino IDE
- Placa Arduino configurada corretamente
- Biblioteca `LiquidCrystal`
- Biblioteca `Ultrasonic` no projeto de monitoramento
- Resistores adequados aos componentes
- Fonte ou alimentação USB compatível

## Aviso de montagem

Confira tensão, polaridade e pinagem antes de energizar os circuitos. Desligue a alimentação ao alterar conexões e use resistores adequados em displays e LEDs. Os projetos usam tamanhos e polaridades de display que podem variar conforme o fabricante.

