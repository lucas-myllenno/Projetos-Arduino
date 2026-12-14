# Display de 7 segmentos com Arduino

Projeto didático que usa um display de quatro dígitos para mostrar a abreviação `UEPB`, da Universidade Estadual da Paraíba.

## Componentes

- Arduino
- Display de 7 segmentos com 4 dígitos
- Resistores limitadores de corrente
- Protoboard e fios jumpers

## Circuito

<p align="center">
  <img src="./circuit.jpg" alt="Circuito do display UEPB" width="520">
</p>

## Funcionamento

O sketch define separadamente os pinos dos segmentos `a` a `g`, dos quatro dígitos e do ponto decimal. A matriz `bitsNumeros` associa cada caractere à combinação de segmentos necessária:

- `U`
- `E`
- `P`
- `B`

O código original mantém o acionamento de cada segmento no loop principal. Dependendo do display utilizado, será necessário ajustar resistores e a lógica dos níveis alto/baixo.

## Executando

1. Abra [src/script.ino](./src/script.ino) no Arduino IDE.
2. Confirme a polaridade e a pinagem do display.
3. Selecione a placa e a porta serial.
4. Compile e carregue o programa.

## Imagem

<p align="center">
  <img src="./img.jpg" alt="Display UEPB em funcionamento" width="420">
</p>
