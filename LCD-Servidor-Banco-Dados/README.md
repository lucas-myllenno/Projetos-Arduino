# Display LCD conectado a um servidor

Este projeto consulta uma string em um banco de dados por meio de PHP e envia o resultado para o Arduino por uma porta serial. A mensagem recebida é exibida em um LCD 16x2.

## Componentes

- Arduino
- Display LCD 16x2
- Servidor PHP
- Banco de dados
- Cabo USB
- Computador com Python

## Arquitetura

```text
Banco de dados -> script.php -> HTTP -> script.py -> porta serial -> Arduino -> LCD
```

## Circuito

<p align="center">
  <img src="./circuit.jpg" alt="Circuito do display conectado ao servidor" width="520">
</p>

## Executando

### Arduino

1. Abra [src/script.ino](./src/script.ino) no Arduino IDE.
2. Confirme os pinos utilizados pelo LCD.
3. Selecione a placa e a porta serial.
4. Carregue o programa.
5. Mantenha a comunicação configurada em `9600 baud`.

### PHP

1. Hospede [src/script.php](./src/script.php) em um servidor PHP.
2. Informe o servidor, o banco, o usuário e a senha.
3. Ajuste `tabela` e `id` conforme os dados desejados.

### Python

1. Ajuste `porta` e `velocidade` em [src/script.py](./src/script.py).
2. Atualize a URL do endpoint PHP.
3. Instale a biblioteca de comunicação serial:

   ```bash
   pip install pyserial
   ```

4. Execute:

   ```bash
   python src/script.py
   ```

## Observações de segurança

Este projeto é um exemplo histórico. Antes de publicar em produção:

- Use consultas preparadas e valide os parâmetros recebidos pelo PHP.
- Não mantenha credenciais diretamente expostas em arquivos públicos.
- Proteja a comunicação com HTTPS.
- Limite o tamanho da string enviada ao LCD.
- Trate falhas de rede, banco de dados e porta serial.

## Imagens

<p align="center">
  <img src="./img_1.jpg" alt="String exibida a partir do banco de dados" width="420">
  <img src="./img_2.jpg" alt="Sistema em funcionamento" width="420">
</p>
