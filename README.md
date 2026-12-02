# Configuração e Execução

Guia rápido para configurar o ambiente e executar o projeto localmente com **Arduino Uno (RoboCore)**, **MediaPipe**, **OpenCV** e **pyserial**.

## Pré-requisitos

* **Python 3.10 a 3.12** instalado *(projeto testado e validado em **Python 3.11**; versões muito recentes como 3.13+ podem não ser compatíveis com `mediapipe==0.10.14`)*.

* **Webcam** conectada e livre (não utilizada por outros programas).

* **Microcontrolador** conectado via USB com o sketch carregado e o **Serial Monitor** fechado (para não bloquear a porta COM), além de **4 servos** com **anelar** e **mindinho** compartilhando o mesmo servo e alimentação externa de **5V** com **GND comum** ao Arduino.

* **Caminho sem acentos** no diretório do projeto (ex.: `MaoRobotica`), evitando falhas do MediaPipe no Windows em caminhos com caracteres não-ASCII.

## Passo a Passo

### 1. Criar e ativar o ambiente virtual (`.venv`)

O ambiente virtual (`venv`) usa o interpretador Python já instalado na sua máquina e inicia vazio — por isso é obrigatório criar o ambiente e instalar as bibliotecas antes de executar o código.

* **Windows (PowerShell):**

  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  ```

  *(Para usar explicitamente o **Python 3.11** no Windows, utilize: `py -3.11 -m venv .venv`)*

* **Windows (Git Bash):**

  ```bash
  python -m venv .venv
  source .venv/Scripts/activate
  ```

  *(Para usar explicitamente o **Python 3.11** no Git Bash, utilize: `py -3.11 -m venv .venv`)*

* **Linux / macOS:**

  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

  *(Para especificar uma versão instalada, como Python 3.11, utilize: `python3.11 -m venv .venv`)*

### 2. Instalar as bibliotecas necessárias

Com o ambiente virtual ativado (`(.venv)` visível no terminal), instale as dependências (incluindo o `pyserial` para comunicação com o Arduino):

```bash
python -m pip install --upgrade pip
pip install "mediapipe==0.10.14" opencv-python pyserial
```

### 3. Comunicação Serial (`pyserial`) e Lógica dos Servos

O `pyserial` faz a ponte entre o script Python e o **Arduino Uno** via porta USB/serial:

* **Configuração da porta COM:** identifique a porta atribuída ao Arduino Uno no Gerenciador de Dispositivos ou na Arduino IDE (ex.: `COM3`, `COM5` ou `COM6`) e defina esse mesmo valor em `PORTA_ESP32` no arquivo `main.py`.
* **Velocidade de transmissão (`baud rate`):** confirme que o `baud` configurado no `ComunicacaoESP.py` (`115200`) é exatamente o mesmo definido em `Serial.begin(115200)` no sketch do Arduino Uno.
* **Formato e envio dos dados:** o `pyserial` envia linhas CSV terminadas com `\n` na ordem `[dedão, indicador, médio, anelar, mindinho]` (ex.: `1,0,1,1,0\n`, onde `1` = estendido e `0` = dobrado). O envio ocorre apenas quando há alteração no estado dos dedos, enviando `0,0,0,0,0\n` ao finalizar.
* **Mapeamento no Arduino Uno (`<Servo.h>`):** os três primeiros dedos controlam servos individuais, enquanto **anelar** e **mindinho** acionam o mesmo servo compartilhado.
* **Atenção à porta ocupada:** feche o **Serial Monitor** da Arduino IDE antes de iniciar o Python para não bloquear a porta COM.

### 4. Executar o código

Com o ambiente ativado e o interpretador configurado no seu editor para o `.venv`, entre na pasta `MaoRobotica` (se ainda não estiver nela) e execute:

```bash
python main.py
```

* Pressione a tecla **`q`** na janela do vídeo para encerrar o programa e fechar a comunicação serial com segurança.

## Modelo 3D Utilizado:

[CyberHand](https://makerworld.com/pt/models/3112320-cyberhand-robotic-hand-for-cyberbrick#profileId-3509623)

---

## Declaração de Uso de IA

Este projeto contou com o auxílio de inteligência artificial (**Gemini**) na organização da documentação (`README.md`) e na realização de ajustes simples no código e na estrutura do repositório. Toda a validação técnica, configuração de ambiente e testes em hardware foram conduzidos pelo autor.