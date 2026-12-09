# 🎵 Jukebox Minecraft — Arduino & Sistemas Digitais

Uma jukebox física inspirada no icônico bloco do Minecraft, desenvolvida para a disciplina de **Sistemas Digitais** do curso de **Análise e Desenvolvimento de Sistemas (ADS)** da **CESAR School**. 

O projeto combina modelagem paramétrica para corte a laser com eletrônica embarcada em Arduino Uno para reproduzir melodias em estilo 8-bits, exibir informações em tempo real em um display LCD e oferecer controles físicos de reprodução e volume.

---

## 📋 Sobre o Projeto

A estrutura consiste em uma caixa de MDF cortada a laser com gravação em padrão xadrez (16×16 pixels) nas paredes, projetada com encaixes precisos para montagem sem o uso de cola. Internamente, o circuito controla a reprodução nota por nota através de um buzzer passivo, permitindo navegar entre faixas, pausar/retomar a execução e ajustar o volume analogicamente.

### ✨ Funcionalidades e Objetivos
* **Reprodução 8-bits:** Execução de 4 melodias programadas nota por nota utilizando um buzzer passivo.
* **Controles Físicos:** 3 botões táteis dedicados para *Faixa Anterior*, *Tocar/Pausar* e *Próxima Faixa*.
* **Feedback Visual:** Display LCD 16×2 (I2C) exibindo o nome da música atual, o estado (*Tocando* / *Pausado*) e o índice da faixa (ex: `1/4`).
* **Controle de Volume:** Ajuste analógico contínuo via potenciômetro de 10 kΩ.
* **Design Modular:** Caixa de 7 peças em MDF 2,3 mm montada exclusivamente por encaixes mecânicos.

---

## 🛠️ Componentes Utilizados

| Quantidade | Componente | Especificação / Observação |
| :---: | :--- | :--- |
| **1** | Arduino Uno | Microcontrolador principal |
| **1** | Protoboard | 830 pontos |
| **1** | Display LCD 16×2 | Com módulo de comunicação I2C |
| **3** | Botões Tácteis | 12 × 12 mm |
| **1** | Potenciômetro | 10 kΩ (controle de volume) |
| **1** | Buzzer Passivo | 12 mm |
| **1** | Resistor | 100 Ω |
| **16** | Jumpers | Macho-macho |
| **7** | Peças de MDF | Espessura de 2,3 mm (corte a laser) |

---

## 🔌 Mapa de Pinos (Pinout)

| Pino Arduino | Componente | Função |
| :---: | :--- | :--- |
| **D2** | Botão 1 | Faixa Anterior (`INPUT_PULLUP`) |
| **D3** | Botão 2 | Tocar / Pausar (`INPUT_PULLUP`) |
| **D4** | Botão 3 | Próxima Faixa (`INPUT_PULLUP`) |
| **D8** | Buzzer Passivo | Saída de áudio PWM (`tone()`) em série com resistor de 100 Ω e potenciômetro |
| **A4** | Display LCD (SDA) | Comunicação I2C (Dados) |
| **A5** | Display LCD (SCL) | Comunicação I2C (Clock) |

---

## ⚙️ Lógica de Funcionamento

1. **Leitura de Entradas:** Os botões conectados aos pinos `D2`, `D3` e `D4` operam configurados como `INPUT_PULLUP` (nível lógico `LOW` quando pressionados) e contam com tratamento de *debounce* via software de **30 ms**.
2. **Execução Não-Bloqueante:** O código em Arduino C++ utiliza temporização baseada em `millis()` em vez de `delay()`, garantindo que os botões respondam instantaneamente mesmo enquanto uma nota está sendo tocada.
3. **Otimização de Memória:** As partituras (frequências e durações das notas) são armazenadas na memória flash utilizando `PROGMEM` para economizar SRAM.
4. **Saída de Áudio e Vídeo:** O pino `D8` gera as frequências sonoras com a função `tone()`, passando pelo resistor de 100 Ω e pelo potenciômetro até o buzzer, enquanto a tela I2C atualiza o status da reprodução.

---

## 📐 Especificações Técnicas (Hardware & Case)

* **Dimensões Totais:** 170 × 149,6 × 144,6 mm *(Tampa: 164,8 × 149,6 mm)*
* **Material:** MDF cru de 2,3 mm
* **Fabricação:** Corte e gravação a laser (arquivos em formato `.DXF`)
* **Acabamento:** Gravação rasterizada em padrão xadrez (16 × 16 pixels) e furações superiores para saída acústica do buzzer
* **Repertório:** 4 melodias pré-carregadas (incluindo *Ode à Alegria*)

---

## 🚀 Como Executar o Projeto

1. **Montagem do Circuito:** Conecte os componentes na protoboard e no Arduino Uno seguindo a tabela de **Mapa de Pinos** acima.
2. **Bibliotecas Necessárias:** Certifique-se de ter a biblioteca `LiquidCrystal_I2C` instalada na sua Arduino IDE.
3. **Upload do Código:**
   * Clone este repositório:
     ```bash
     git clone [https://github.com/seu-usuario/jukebox-minecraft.git](https://github.com/seu-usuario/jukebox-minecraft.git)
     ```
   * Abra o arquivo `.ino` na Arduino IDE.
   * Selecione a placa **Arduino Uno** e a porta COM correspondente.
   * Clique em **Carregar (Upload)**.
4. **Montagem Física:** Encaixe as 7 peças de MDF cortadas a laser acomodando o circuito interno e posicionando o buzzer abaixo dos furos de som da tampa.

---

## 📌 Status do Projeto

- [x] Modelagem 3D da caixa e verificação de encaixes
- [x] Esquema elétrico e código com 4 melodias implementado
- [x] Medição do MDF (2,3 mm) e ajuste dos arquivos DXF
- [x] Adição de furos de saída de som sobre o buzzer
- [x] Corte a laser, montagem final e testes de hardware/software

---

## 👥 Equipe

* **Ana Clara Alves da Costa**
* **Fagner José Silva de Melo**
* **Fernando Ryan Francisco Pessoa**
* **Isabelly Carneiro Sales Damazio**
* **João Guilherme Viana Ribeiro**
* **Maria Laura Betina Souza Da Silva**
* **Nayara Costa do Nascimento**
* **Paulo Henrique Ribeiro de Melo Pontes**

---
*Projeto acadêmico desenvolvido na CESAR School — Sistemas Digitais (ADS).*[span_0](start_span)[span_0](end_span)
