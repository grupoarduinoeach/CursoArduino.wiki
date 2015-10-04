### Disclaimer: Deve haver "infinitos" jeitos de queimar um Arduíno, não vamos cobrir todos.

### Usar uma fonte de alimentação de má qualidade ou inverter a polaridade.

    Há várias formas de fornecer energia ao Arduíno:
* Pela USB - é quase impossível inverter a polaridade da USB por acidente - é um jeito seguro de fornecer energia ao Arduíno;
* Pelo Vin - a tensão que esse pino aceita é de 7V a 12V - se inverter a polaridade algo vai queimar. Com sorte será o regulador de tensão e se alimentar pela USB vai funcionar normalmente;
* Pelo 5V - o mais perigoso. Este pino tanto fornece quanto recebe 5V. Pela minha medição, é conectada diretamente do VCC da USB do seu computador, ou seja, ligar uma fonte com regulação ruim (fornece algo fora da faixa 4,5-5,5V), pilhas fracas, seja na polaridade certa, seja invertida pode queimar o arduíno e a USB do computador.

### Tentar alimentar o arduíno pelo pino 3V3
* Este pino FORNECE 3V3 x 150mA, não é feito para receber;
* Se exigir mais que 150mA é mais provável que o pino seja inutilizado, mas com azar mais coisas podem queimar.

### Ligar um pino (seja de entrada ou de saída) a uma fonte/pilha/bateria que fornece mais de 5V

### Exigir mais de 20mA de um pino de saída.
Isto acontece se 
* ligar uma resistência de menos de 25ohm do pino de saída para VCC ou para GND (um curto é uma resistência de 0 ohm);
* ligar fonte/pilhas/bateria num pino de saída.

### Dependendo do hardware, é possível queimar um arduino por software
    Tome o exemplo do botão. No circuito mais comum, ele liga o pino de entrada diretemente ao GND. Não há problema se o pino for uma entrada mas...
    No meio do desenvolvimento do software às vezes mudamos coisas por acidente. Se o modo do pino for posto como saída e seu nível for HIGH (digitalWrite (pin, HIGH)), quando apertarmos o botão com alta probabilidade queimaremos o pino do arduíno.
