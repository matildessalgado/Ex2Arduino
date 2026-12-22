# LED RHYTHM

**Computação Física | Turma J**
Matilde Salgado e Adriana Graveiro
![Canvas](canvas.jpg)

## 1. Conceito e motivação

O projeto consiste no desenvolvimento de um objeto luminoso interativo, capaz de reagir ao ritmo e às batidas da música através de luzes LED que alteram a sua cor e intensidade. Foi pensado para ser utilizado em concertos, especialmente durante DJ sets.

Pretendemos criar uma correspondência entre o ritmo e a intensidade musical e o comportamento da luz, transformando estímulos sonoros numa experiência visual.

A motivação parte do nosso interesse comum por concertos e pela sua componente visual. Procuramos explorar a forma como a música pode ser traduzida através da luz, criando uma experiência audiovisual dinâmica e uma interação entre pessoa, objeto e ambiente.

## 2. Referências artísticas e visuais

As referências selecionadas exploram diferentes relações entre luz, espaço, música, movimento e experiência sensorial.

- **Moullinex — MXGPU:** exploração da relação entre música eletrónica, ritmo, luz e experiência audiovisual.
- **Cerith Wyn Evans — Forms in Space… by Light (in Time):** utilização da luz para desenhar formas no espaço, explorando o movimento e a perceção temporal.
- **S=U=T=R=A (2017):** referência para a exploração da luz enquanto elemento artístico e espacial.
- **Anthony McCall — Solid Light:** exploração da luz como matéria escultórica e tridimensional.
- **Anyma:** integração de música eletrónica, projeções digitais e ambientes visuais imersivos.
- **Coldplay:** utilização de pulseiras luminosas sincronizadas com a música, envolvendo o público na experiência visual dos concertos.

Estas referências contribuem para a identidade visual e conceptual do projeto, sobretudo na exploração da luz como elemento expressivo e na sua relação com o som.

## 3. Inputs / Outputs

### Inputs

- **Sensor de som (Grove Sound Sensor, Seeed Studio):** capta as ondas sonoras da música e converte-as num sinal elétrico analógico.
- **Som ambiente:** funciona como estímulo que desencadeia a interação com o objeto.

### Microcontrolador

- **Arduino Uno com Grove Base Shield:** recebe os valores do sensor, processa a informação e envia instruções para controlar os LEDs.

### Outputs

- **Fita LED (Grove WS2813 RGB LED Strip Waterproof, 30 LEDs/m, 1 m):** reage à música através da alteração das cores, da intensidade luminosa e dos padrões de iluminação.

## 4. Esquema do circuito

| Componente | Ligação no shield | Função |
| Grove Sound Sensor | Ficha A0 | Envia o sinal sonoro (entrada analógica) |
| Fita Grove WS2813 | Ficha D6 | Recebe os dados das cores (pino digital 6) |
| Alimentação | USB do computador, 5 V | Alimenta o Arduino, o sensor e a fita |

![Esquema](circuito.jpg)

## 5. MCU + Algoritmo

O Arduino funciona como o cérebro do projeto, recebendo e processando os dados captados pelo sensor de som. Através de um algoritmo programado, interpreta os valores recebidos e determina o comportamento dos LEDs, estabelecendo uma relação entre os estímulos sonoros e a resposta luminosa.

### Funcionamento

1. O sensor capta o som da música e envia o sinal ao Arduino (pino A0).
2. O Arduino lê o sinal cerca de 200 vezes em 24 milissegundos e mede a variação do som nesse intervalo.
3. Um filtro separa o sinal em duas partes: os **graves** (bombo, baixos) e os **agudos** (caixa, pratos, palmas).
4. Cada parte é comparada com a sua média recente. Quando o som sobe de repente acima da média, o algoritmo deteta uma batida (graves) ou um acento (agudos).
5. Condições `if / else` decidem a resposta luminosa e os LEDs alteram a iluminação em tempo real.

### Resposta da luz

| Som | Resposta da fita |

| Batida forte nos graves | A fita toda acende em rosa |
| Batida fraca nos graves | Acendem os LEDs alternados (um sim, um não), em rosa |
| Acento nos agudos | Um trecho de 6 LEDs acende em amarelo, numa posição diferente de cada vez |
| Entre batidas | A luz desce depressa até uma luz de fundo suave, para a fita nunca apagar por completo |

### Calibração

O sensor devolve valores analógicos de 0 a 1023. O código não usa o valor direto: mede a variação do sinal e compara-a com uma média móvel, o que permite funcionar com músicas mais baixas ou mais altas.

Os limiares foram ajustados por tentativa e erro ao longo de várias versões do código, observando como a fita reagia à música. Não foi possível registar os valores lidos no Serial Monitor antes da entrega, por isso os limiares abaixo são os usados no código e devem ser recalibrados com o sensor no local de utilização. Os valores finais usados no código são:

| Parâmetro | Valor | Significado |

| Margem dos graves | 3,0 | Ruído mínimo para contar como batida |
| Limite da batida | 1,5 × a média | Os graves têm de passar 1,5 vezes a média recente |
| Limite da batida forte | 2 × a média | A fita toda acende em vez dos LEDs alternados |
| Pausa entre batidas | 150 ms | Evita contar a mesma batida duas vezes |
| Margem dos agudos | 10,0 | Força mínima dos agudos |
| Limite dos agudos | 1,8 × a média | Os agudos têm de passar 1,8 vezes a média recente |
| Pausa entre acentos | 80 ms | Tempo mínimo entre dois acentos |
| Luz de fundo | 15 % | Brilho mínimo entre batidas |

## 6. Referências técnicas

- **Seeed Studio Wiki, Grove – Sound Sensor** (https://wiki.seeedstudio.com/Grove-Sound_Sensor/): ligação à porta A0 e exemplo de leitura analógica, usado para testar o sensor.
- **Seeed Studio, Grove – WS2813 RGB LED Strip Waterproof, 30 LED/m, 1 m:** especificações da fita (5 V, cada LED endereçável individualmente, controlada por um só pino).
- **Tutorial da Squids e vídeo do YouTube sobre LEDs rítmicos com sensor de som e Arduino:** referência inicial para a ideia de reagir ao som com LEDs.
- **Documentação do PlatformIO** (https://docs.platformio.org/): ambiente de programação usado no VS Code.

## 7. Registo do protótipo
![Esboço 1](Esboço1.jpeg)
![Esboço 2](Esboço2.jpeg)

videos https://drive.google.com/drive/folders/1aNo-3C8Yd-k2Jw561uYsYZpt8mwq7ZAX?usp=sharing

## 8. Processo

Começámos por definir o conceito (luzes que reagem à música) e as referências. Escolhemos o Grove Sound Sensor e a fita WS2813 da Seeed Studio, ligados a um Arduino Uno com Base Shield. Decidimos programar a comunicação com a fita sem bibliotecas externas, o que exigiu escrever o envio dos dados à fita em baixo nível.

Tivemos várias dificuldades: o PlatformIO dava erro por haver dois ficheiros com `setup()` e `loop()`; a porta USB mudou de nome e o envio do código falhava; e o código colado chegava incompleto ao ficheiro.

A programação evoluiu por etapas. A primeira versão reagia ao volume geral, mas com músicas com voz a fita reagia à letra e não à batida, por isso acrescentámos um filtro de graves. Depois a fita parecia atrasada e piscava sem relação com a música, o que levou a ler o som em blocos mais curtos e a ajustar os limiares. Na versão final, os baixos e os altos têm cada um a sua cor: rosa para os graves e amarelo para os agudos.

O projeto foi desenvolvido de forma independente, sem articulação com o (com)FORMA.

## 9. Uso de Inteligência Artificial

Usámos o Claude (Anthropic) para organizar as ideias do projeto, escolher os componentes e consultar a documentação da Seeed Studio, para escrever o código Arduino e para nos ajudar a resolver erros de compilação e de envio. 
As decisões sobre o conceito, as cores e o comportamento da luz foram nossas, e o código foi totalmente testado e ajustado por nós.