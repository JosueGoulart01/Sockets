<div align="center">
  
### UDP · TCP Sequencial · TCP Concorrente (Multithread)
 
*Implementação prática e didática de programação em sockets para a disciplina de Redes de Computadores*
 
---
 
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Sockets](https://img.shields.io/badge/Sockets-TCP%20%7C%20UDP-00BFFF?style=for-the-badge)
![Threads](https://img.shields.io/badge/Concorrência-Multithread-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/Licença-Acadêmico-orange?style=for-the-badge)
 
</div>
---
 
### 📝 Informações do Projeto

| 👤 Aluno | 🎓 Curso | 📚 Disciplina | 👨‍🏫 Professor |
| :--- | :--- | :--- | :--- |
| **Josué Carlos G. dos Reis** | Engenharia de Software | Redes de Computadores | Marco Aurelio S. Birchal |
---
 
## 📑 Índice
 
- [🌐 Visão Geral](#-visão-geral)
- [🏗 Arquitetura e Fluxos](#-arquitetura-e-fluxos)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [⚙️ Pré-requisitos](#️-pré-requisitos)
- [🚀 Como Executar](#-como-executar)
  - [UDP](#-udp)
  - [TCP Sequencial](#-tcp-sequencial)
  - [TCP Concorrente](#-tcp-concorrente-multithread)
- [🎬 Demonstração](#-demonstração)
- [📊 Comparativo dos Protocolos](#-comparativo-dos-protocolos)
- [🔬 Detalhes de Implementação](#-detalhes-de-implementação)
- [📚 Conceitos Teóricos Aprofundados](#-conceitos-teóricos-aprofundados)
- [⚠️ Limitações e Melhorias Possíveis](#️-limitações-e-melhorias-possíveis)
- [📖 Referências](#-referências)
---
 
## 🌐 Visão Geral
 
Este repositório implementa comunicação cliente-servidor usando **sockets de rede** em Python puro, sem dependências externas. São explorados três paradigmas complementares, cada um evidenciando características distintas dos protocolos de transporte:
 
```
┌───────────────────────────────────────────────────────────────────────┐
│                         CAMADA DE TRANSPORTE                          │
│                                                                       │
│   ┌──────────────────────┐          ┌──────────────────────────────┐  │
│   │         UDP           │          │             TCP              │  │
│   │   SOCK_DGRAM          │          │        SOCK_STREAM           │  │
│   │   Sem conexão         │          │    Orientado a conexão       │  │
│   │   Sem garantias       │          │   Entrega garantida e        │  │
│   │   Baixa latência      │          │       ordenada               │  │
│   └──────────┬───────────┘          └──────────────┬───────────────┘  │
│              │                                     │                  │
│      UDPServer.py                    ┌─────────────┴─────────────┐   │
│      UDPClient.py                    │                           │   │
│                               TCPServer.py          TCPConcurrentServer.py  │
│                               TCPClient.py          TCPConcurrentClient.py  │
│                               (sequencial)            (multithread)          │
└───────────────────────────────────────────────────────────────────────┘
```
 
### Resumo rápido
 
| Implementação | Protocolo | Porta | Comportamento principal |
|---------------|-----------|:-----:|------------------------|
| `UDPServer` + `UDPClient` | UDP | **12000** | Envia frase → devolve em `MAIÚSCULAS`. Sem conexão. |
| `TCPServer` + `TCPClient` | TCP | **12000** | Envia frase → devolve em `MAIÚSCULAS`. Um cliente por vez. |
| `TCPConcurrentServer` + `TCPConcurrentClient` | TCP | **50000** | Chat livre. Múltiplos clientes simultâneos via threads. |
 
---
 
## 🏗 Arquitetura e Fluxos
 
### 1. UDP — *Connectionless*
 
Não há estabelecimento de conexão. Cada datagrama é independente e pode ser perdido, duplicado ou chegar fora de ordem. Ideal para cenários onde a latência baixa é mais importante que a confiabilidade.
 
```
  CLIENTE UDP                               SERVIDOR UDP
  ─────────────────────────────             ──────────────────────────────
  socket(AF_INET, SOCK_DGRAM)               socket(AF_INET, SOCK_DGRAM)
                                            bind(('', 12000))
                                            ┌──────────────────────────┐
  sentence = input(...)                     │  while True:             │
  clientSocket.sendto(                      │    msg, addr =           │
    sentence.encode(),               ─────► │      recvfrom(2048)      │
    (serverName, 12000)                     │    modified = msg.upper()│
  )                                  ◄───── │    sendto(modified, addr)│
  modifiedMessage, _ =                      └──────────────────────────┘
    clientSocket.recvfrom(2048)
  print(modifiedMessage.decode())
  clientSocket.close()
```
 
> **Nota:** O servidor UDP **não mantém estado** entre requisições. Cada `recvfrom()` pode atender um cliente diferente.
 
---
 
### 2. TCP Sequencial — *Connection-oriented, blocking*
 
Exige estabelecimento de conexão (three-way handshake). O servidor trata um cliente de cada vez; enquanto atende um, os demais ficam na fila do `listen()`.
 
```
  CLIENTE TCP                               SERVIDOR TCP
  ──────────────────────────────            ──────────────────────────────
  socket(AF_INET, SOCK_STREAM)              socket(AF_INET, SOCK_STREAM)
                                            bind(('', 12000))
                                            listen(1)
                                            ┌──────────────────────────┐
                                            │  while True:             │
  ── SYN ─────────────────────────────►    │    connSock, addr =      │
  ◄── SYN-ACK ──────────────────────────  │      accept()  ← bloqueia│
  ── ACK ─────────────────────────────►    │                          │
  [CONEXÃO ESTABELECIDA]                   │    sentence =            │
                                           │      connSock.recv(1024) │
  clientSocket.send(sentence.encode()) ──► │    connSock.send(        │
                                           │      sentence.upper())   │
  modifiedSentence =               ◄────  │    connSock.close()      │
    clientSocket.recv(1024)                └──────────────────────────┘
  print(modifiedSentence.decode())
  clientSocket.close()
  [FIN / FIN-ACK — encerramento TCP]
```
 
> **Gargalo:** O `accept()` só é chamado novamente **após** fechar `connSock`. Um segundo cliente fica bloqueado esperando na fila.
 
---
 
### 3. TCP Concorrente — *Multithreaded server*
 
Resolve o gargalo do modelo sequencial: para cada `accept()` bem-sucedido, o servidor delega o tratamento a uma **nova thread**, liberando a thread principal para aceitar a próxima conexão imediatamente.
 
```
  THREAD PRINCIPAL (servidor)
  ─────────────────────────────────────────────────────────────────
  socket / bind / listen(5)
 
  loop infinito:
    connSock, addr = serverSocket.accept()   ← bloqueia aqui
    _thread.start_new_thread(conectado, (connSock, addr))
                │
                ├──► THREAD A  (cliente porta 62050)
                │       while True:
                │         msg = con.recv(1024)
                │         if not msg: break
                │         print(msg.decode())
                │       con.close()
                │
                ├──► THREAD B  (cliente porta 60115)   ← simultânea!
                │       while True:
                │         msg = con.recv(1024)
                │         ...
                │
                └──► THREAD C  (cliente porta 61200)   ← simultânea!
                        ...
 
  CLIENTES (TCPConcurrentClient.py)
  ─────────────────────────────────
  connect(HOST, 50000)
  loop:
    msg = input()
    if CTRL+X: break
    clientSocket.send(msg.encode())
  clientSocket.close()
```
 
> **Importante:** `_thread` (low-level) cria threads reais do SO. Cada thread compartilha o espaço de memória do processo, mas possui seu próprio socket de conexão (`con`).
 
---
 
## 📁 Estrutura do Projeto
 
```
Sockets/
├── README.md
└── codigo/
    ├── UDPServer.py              # Servidor UDP — loop recvfrom / sendto
    ├── UDPClient.py              # Cliente UDP — sendto / recvfrom
    ├── TCPServer.py              # Servidor TCP sequencial — accept bloqueante
    ├── TCPClient.py              # Cliente TCP — connect / send / recv
    ├── TCPConcurrentServer.py    # Servidor TCP multithread — _thread por conexão
    └── TCPConcurrentClient.py    # Cliente TCP — sessão contínua de chat
```
 
---
 
## ⚙️ Pré-requisitos
 
| Requisito | Versão | Observação |
|-----------|--------|------------|
| Python | ≥ 3.6 | Testado com Python 3.14.3 |
| `socket` | built-in | Módulo padrão da stdlib |
| `_thread` | built-in | Módulo padrão de baixo nível |
 
**Nenhuma dependência externa.** Nada para instalar via pip.
 
```bash
# Verifique sua versão
python --version   # Linux / macOS
py --version       # Windows
```
 
> Compatível com **Windows**, **Linux** e **macOS**. Os exemplos usam `py` (Windows); substitua por `python3` no Linux/macOS.
 
---
 
## 🚀 Como Executar
 
> 💡 **Regra de ouro:** sempre suba o **servidor** antes do cliente. Use terminais separados para cada processo.
 
---
 
### 📡 UDP
 
<table>
<tr>
<th>Terminal 1 — Servidor</th>
<th>Terminal 2 — Cliente</th>
</tr>
<tr>
<td>
```bash
py UDPServer.py
```
 
```
The server is ready to receive
```
 
</td>
<td>
```bash
py UDPClient.py
```
 
```
Input lowercase sentence: testando up
TESTANDO UP
```
 
</td>
</tr>
</table>
**O que acontece internamente:**
1. Cliente empacota a string em um datagrama UDP e o envia para `127.0.0.1:12000`
2. Servidor recebe via `recvfrom()`, aplica `.upper()` e devolve ao remetente
3. Conexão? Nenhuma. O servidor nem sabe quem chamará em seguida
---
 
### 🔗 TCP Sequencial
 
<table>
<tr>
<th>Terminal 1 — Servidor</th>
<th>Terminal 2 — Cliente</th>
</tr>
<tr>
<td>
```bash
py TCPServer.py
```
 
```
The server is ready to receive
```
 
</td>
<td>
```bash
py TCPClient.py
```
 
```
Input lowercase sentence: TCP
From Server: TCP
```
 
</td>
</tr>
</table>
**O que acontece internamente:**
1. Three-way handshake TCP estabelece a conexão
2. Cliente envia string; servidor aplica transformação e responde
3. Ambos fecham o socket (`FIN` / `FIN-ACK`)
4. Servidor volta ao `accept()` — pronto para o próximo cliente
---
 
### 🔀 TCP Concorrente (Multithread)
 
**Terminal 1 — Servidor:**
```bash
py TCPConcurrentServer.py
```
 
**Terminal 2 — Cliente 1** (abra e envie mensagens):
```bash
py TCPConcurrentClient.py
```
```
Digite suas mensagens
Para sair use CTRL+X
 
Boa noite, testando o funcionamento.
Hoje tem jogo do maior clube de Minas Gerais, Clube Atletico Mineiro ás 21:30!!!
```
 
**Terminal 3 — Cliente 2** (abra *enquanto o cliente 1 ainda está conectado*):
```bash
py TCPConcurrentClient.py
```
```
Digite suas mensagens
Para sair use CTRL+X
 
Placar do jogo 3x1 para o Galo
```
 
**Saída do servidor (Terminal 1):**
```
Nova thread iniciada para essa conexao
 
Cliente conectado: ('127.0.0.1', 62050)
 
Cliente..: ('127.0.0.1', 62050)
Mensagem.: Boa noite, testando o funcionamento.
 
Cliente..: ('127.0.0.1', 62050)
Mensagem.: Hoje tem jogo do maior clube de Minas Gerais, Clube Atletico Mineiro ás 21:30!!!
 
Nova thread iniciada para essa conexao     ← segundo cliente conectou SIMULTANEAMENTE
 
Cliente conectado: ('127.0.0.1', 60115)
 
Cliente..: ('127.0.0.1', 60115)
Mensagem.: Placar do jogo 3x1 para o Galo
```
 
> ✅ Os dois clientes foram atendidos **ao mesmo tempo** — sem nenhum bloqueio entre eles.
 
---
 
## 🎬 Demonstração
 
### TCP Sequencial em execução
 <img width="1359" height="767" alt="tcp" src="https://github.com/user-attachments/assets/da05d5e5-438e-4b9e-8609-168a2a762189" />

> **Esquerda:** cliente enviou `"TCP"` e recebeu resposta do servidor. **Direita:** servidor exibiu `"The server is ready to receive"` e aguardou a conexão.
 
---
 
### TCP Concorrente — Conexão do primeiro cliente (porta 62050)
 
<img width="1348" height="767" alt="TcpConcurrentServer1" src="https://github.com/user-attachments/assets/139aa9d9-5c18-443a-afe3-afbc4e8a963e" />

 
> Servidor iniciou uma thread para o cliente `('127.0.0.1', 62050)` e está recebendo suas mensagens continuamente.
 
---
 
### TCP Concorrente — Segundo cliente simultâneo (porta 60115)
 
<img width="1359" height="767" alt="TcpConcurrentServer2" src="https://github.com/user-attachments/assets/cf182d2d-f1c2-4195-a9df-f9039c49534f" />

 
> Com o primeiro cliente ainda ativo na Thread A, um segundo cliente conectou e recebeu sua própria Thread B — ambos rodando em paralelo no mesmo servidor.
 
---
 
### UDP em execução
 
<img width="1359" height="767" alt="UP" src="https://github.com/user-attachments/assets/23777985-33d0-46bb-88f6-8b2b0a665b5d" />

 
> Cliente enviou `"Testando UP"`, servidor devolveu `"TESTANDO UP"` — sem handshake, sem estado, sem conexão.
 
---
 
## 📊 Comparativo dos Protocolos
 
| Característica | UDP | TCP Sequencial | TCP Concorrente |
|---|:---:|:---:|:---:|
| **Tipo de socket** | `SOCK_DGRAM` | `SOCK_STREAM` | `SOCK_STREAM` |
| **Estabelece conexão** | ❌ | ✅ Three-way handshake | ✅ Three-way handshake |
| **Entrega garantida** | ❌ | ✅ | ✅ |
| **Ordem dos pacotes** | ❌ | ✅ | ✅ |
| **Controle de fluxo** | ❌ | ✅ (janela TCP) | ✅ (janela TCP) |
| **Controle de congestionamento** | ❌ | ✅ | ✅ |
| **Clientes simultâneos** | ✅ Stateless | ❌ Um por vez | ✅ Uma thread por cliente |
| **Chamada de aceitação** | `recvfrom()` | `accept()` bloqueante | `accept()` + `_thread` |
| **Overhead** | 🟢 Baixo (8 B header) | 🟡 Médio (≥ 20 B header) | 🟡 Médio + custo de thread |
| **Latência** | 🟢 Muito baixa | 🟡 Baixa (+ handshake) | 🟡 Baixa (+ handshake) |
| **Escalabilidade** | 🟢 Alta | 🔴 Baixa | 🟡 Média (1 thread/cliente) |
| **Porta neste projeto** | 12000 | 12000 | 50000 |
| **Módulos Python** | `socket` | `socket` | `socket`, `_thread` |
| **Casos de uso reais** | DNS, VoIP, games, DHCP | HTTP/1.0, FTP, SMTP | HTTP/1.1, SSH, servidores web |
 
---
 
## 🔬 Detalhes de Implementação
 
### `UDPServer.py` / `UDPClient.py`
 
```python
# Servidor
serverSocket = socket(AF_INET, SOCK_DGRAM)
serverSocket.bind(('', 12000))
while True:
    message, clientAddress = serverSocket.recvfrom(2048)
    modifiedMessage = message.decode().upper()
    serverSocket.sendto(modifiedMessage.encode(), clientAddress)
 
# Cliente
clientSocket = socket(AF_INET, SOCK_DGRAM)
sentence = input('Input lowercase sentence: ')
clientSocket.sendto(sentence.encode(), (serverName, 12000))
modifiedMessage, _ = clientSocket.recvfrom(2048)
print(modifiedMessage.decode())
clientSocket.close()
```
 
**Pontos-chave:**
- `recvfrom()` retorna o dado **e** o endereço do remetente — necessário para enviar a resposta
- O servidor **não tem estado** — cada datagrama pode vir de qualquer IP/porta
- `SOCK_DGRAM` → UDP. `AF_INET` → IPv4
---
 
### `TCPServer.py` / `TCPClient.py`
 
```python
# Servidor
serverSocket = socket(AF_INET, SOCK_STREAM)
serverSocket.bind(('', 12000))
serverSocket.listen(1)           # fila de até 1 conexão pendente
while True:
    connectionSocket, addr = serverSocket.accept()   # bloqueia aqui
    sentence = connectionSocket.recv(1024).decode()
    connectionSocket.send(sentence.upper().encode())
    connectionSocket.close()
 
# Cliente
clientSocket = socket(AF_INET, SOCK_STREAM)
clientSocket.connect((serverName, serverPort))
sentence = input('Input lowercase sentence: ')
clientSocket.send(sentence.encode())
modifiedSentence = clientSocket.recv(1024)
print('From Server:', modifiedSentence.decode())
clientSocket.close()
```
 
**Pontos-chave:**
- `listen(1)` define o backlog (fila de conexões pendentes); valor conservador para fins didáticos
- `accept()` é **bloqueante**: a execução para até um cliente conectar
- Após fechar `connectionSocket`, o loop retorna ao `accept()` → modelo estritamente sequencial
---
 
### `TCPConcurrentServer.py` / `TCPConcurrentClient.py`
 
```python
# Servidor
import socket, _thread
 
HOST, PORT = '127.0.0.1', 50000
 
def conectado(con, cliente):
    print('\nCliente conectado:', cliente)
    while True:
        msg = con.recv(1024)
        if not msg:
            break
        print('\nCliente..:', cliente)
        print('Mensagem.:', msg.decode())
    con.close()
 
serverSocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
serverSocket.bind((HOST, PORT))
serverSocket.listen(5)
 
while True:
    con, cliente = serverSocket.accept()
    print('\nNova thread iniciada para essa conexao')
    _thread.start_new_thread(conectado, (con, cliente))
 
# Cliente
clientSocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
clientSocket.connect((HOST, PORT))
print('Digite suas mensagens\nPara sair use CTRL+X\n')
while True:
    msg = input()
    clientSocket.send(msg.encode())
clientSocket.close()
```
 
**Pontos-chave:**
- `_thread.start_new_thread(f, args)` — API de baixo nível; **não retorna** objeto de thread e não permite `join()`
- A thread principal nunca bloqueia tratando mensagens — só executa `accept()`
- `listen(5)` → fila de até 5 conexões pendentes (mais realista para múltiplos clientes)
- Quando o cliente desconecta, `recv()` retorna `b''` → o `if not msg: break` encerra a thread gracefully
---
 
## 📚 Conceitos Teóricos Aprofundados
 
### O que é um Socket?
 
Um **socket** é o ponto de extremidade de uma comunicação bidirecional entre dois processos na rede. É identificado pela tupla de 5 elementos:
 
```
(Protocolo, IP origem, Porta origem, IP destino, Porta destino)
```
 
Na API BSD (usada pelo Python), é tratado como um **file descriptor** — você lê e escreve nele como se fosse um arquivo.
 
---
 
### Modelo OSI — onde os sockets atuam
 
```
┌──────────────────────────────────────────────────────────────────┐
│  7 - Aplicação    (HTTP, FTP, DNS, SMTP...)                      │  ← seu código Python
│  6 - Apresentação (codificação, compressão, criptografia)        │
│  5 - Sessão       (controle de diálogo, sincronização)           │
├──────────────────────────────────────────────────────────────────┤
│  4 - Transporte   (TCP / UDP) ← socket() + AF_INET + SOCK_*     │  ← API de sockets
├──────────────────────────────────────────────────────────────────┤
│  3 - Rede         (IP, ICMP, roteamento)                         │
│  2 - Enlace       (Ethernet, Wi-Fi, ARP)                         │
│  1 - Física       (cabos, ondas de rádio, sinais)                │
└──────────────────────────────────────────────────────────────────┘
```
 
---
 
### Three-way Handshake TCP (abertura de conexão)
 
```
Cliente                              Servidor
   │                                    │
   │ ──── SYN (seq=x) ───────────────► │   "Quero conectar, meu seq inicial é x"
   │                                    │
   │ ◄─── SYN-ACK (seq=y, ack=x+1) ── │   "Aceito. Meu seq é y, esperando x+1"
   │                                    │
   │ ──── ACK (ack=y+1) ─────────────► │   "Entendido. Esperando y+1"
   │                                    │
   │           [DADOS]                  │
   │ ◄─────────────────────────────── ►│
```
 
---
 
### Encerramento TCP (four-way handshake)
 
```
Cliente                              Servidor
   │ ──── FIN ─────────────────────► │   "Terminei de enviar"
   │ ◄─── ACK ───────────────────── │   "Recebi"
   │ ◄─── FIN ───────────────────── │   "Eu também terminei"
   │ ──── ACK ─────────────────────► │   "Recebi"
   │         [CONEXÃO ENCERRADA]      │
```
 
---
 
### UDP vs TCP — quando usar cada um?
 
```
          PRIORIDADE
          ─────────────────────────────────────────────────────
          Latência baixa                         Confiabilidade
               │                                      │
          DNS, VoIP,                          HTTP, FTP,
          jogos FPS,                          e-mail, SSH,
          streaming live,                     transferência
          telemetria IoT                      de arquivos
               │                                      │
          ◄──── UDP ───────────────────────── TCP ────►
```
 
---
 
### Por que `_thread` e não `threading`?
 
O módulo `_thread` é a interface de **baixo nível** direta com as primitivas de thread do SO. O módulo `threading` é uma abstração de alto nível construída sobre ele.
 
| | `_thread` | `threading.Thread` |
|--|-----------|-------------------|
| **Nível** | Baixo (C extension) | Alto (Python puro) |
| **`join()`** | ❌ | ✅ |
| **Objeto de thread** | ❌ | ✅ |
| **Tratamento de exceção** | ❌ | ✅ |
| **Daemon threads** | Manual | Via atributo `.daemon` |
| **Simplicidade didática** | ✅ | — |
| **Uso em produção** | ❌ | ✅ |
 
> Em produção, o padrão é usar `threading.Thread` ou, para alta carga, um **thread pool** (`concurrent.futures.ThreadPoolExecutor`) ou um modelo assíncrono com `asyncio`.
 
---
 
### Diagrama de estados do socket TCP (servidor)
 
```
                    socket()
                       │
                       ▼
                   CLOSED
                       │
                    bind()
                       │
                       ▼
                   BOUND
                       │
                   listen()
                       │
                       ▼
                   LISTEN  ◄──────────────────────────────┐
                       │                                   │
                   accept()  ← bloqueia                    │
                       │                                   │
                       ▼                                   │
                SYN_RECEIVED                               │
                       │                                   │
                   [handshake]                             │
                       │                                   │
                       ▼                                   │
                 ESTABLISHED                               │
                       │                                   │
               recv() / send()                             │
                       │                                   │
                   close()                                 │
                       │                                   │
                  TIME_WAIT ──── espera 2×MSL ────────────┘
```
 
---
 
## ⚠️ Limitações e Melhorias Possíveis
 
### Limitações atuais
 
| # | Limitação | Arquivo afetado |
|---|-----------|----------------|
| 1 | TCP Sequencial atende um cliente por vez | `TCPServer.py` — intencional para fins didáticos |
| 2 | `_thread` não permite `join()` nem captura de exceções da thread | `TCPConcurrentServer.py` |
| 3 | Sem tratamento de `ConnectionResetError` — exceção não tratada se cliente fechar abruptamente | Todos os servidores |
| 4 | Buffer fixo de 1024 bytes no `recv()` — mensagens maiores são truncadas | Todos |
| 5 | Sem autenticação ou criptografia — texto puro na rede | Todos |
| 6 | UDP sem confirmação: se o datagrama se perder, o cliente bloqueia em `recvfrom()` indefinidamente | `UDPClient.py` |
| 7 | Endereço hardcoded `127.0.0.1` — não funciona em redes distintas sem alteração | `TCPConcurrentServer.py` |
 
---
 
### Evoluções possíveis (fora do escopo da disciplina)
 
```python
# 1. threading.Thread — controle mais robusto
from threading import Thread
t = Thread(target=conectado, args=(con, cliente), daemon=True)
t.start()
 
# 2. Thread pool — limitar número de threads simultâneas
from concurrent.futures import ThreadPoolExecutor
executor = ThreadPoolExecutor(max_workers=10)
executor.submit(conectado, con, cliente)
 
# 3. asyncio — modelo assíncrono sem threads (máxima performance)
import asyncio
async def handle(reader, writer):
    data = await reader.read(1024)
    writer.write(data.upper())
    await writer.drain()
    writer.close()
 
asyncio.run(asyncio.start_server(handle, '127.0.0.1', 50000))
 
# 4. TLS/SSL — criptografia na camada de transporte
import ssl
context = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
context.load_cert_chain('cert.pem', 'key.pem')
secureSocket = context.wrap_socket(serverSocket, server_side=True)
 
# 5. Timeout no UDP — evitar bloqueio infinito
clientSocket.settimeout(5.0)   # lança socket.timeout após 5 segundos
 
# 6. SO_REUSEADDR — evitar "Address already in use" ao reiniciar
serverSocket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
```
 
---
 
## 📖 Referências
 
| Tipo | Recurso |
|------|---------|
| 📘 Livro principal | **Kurose, J. F.; Ross, K. W.** — *Computer Networking: A Top-Down Approach*, 8ª ed. — Cap. 2 (Application Layer) e Cap. 3 (Transport Layer) |
| 📄 Slide da disciplina | `REDES3_ES_TCP_Sockets_Parte2.pdf` — Redes de Computadores 3 |
| 📝 Artigo de referência | [Python Sockets — Criando um Servidor TCP Concorrente](https://www.linkedin.com/pulse/python-sockets-criando-um-servidor-tcp-concorrente-diego/) — Diego Mendes Rodrigues |
| 🐍 Documentação oficial | [Python `socket` — Low-level networking interface](https://docs.python.org/3/library/socket.html) |
| 🐍 Documentação oficial | [Python `_thread` — Low-level threading API](https://docs.python.org/3/library/_thread.html) |
| 🐍 Documentação oficial | [Python `threading` — Higher-level threading](https://docs.python.org/3/library/threading.html) |
| 🐍 Documentação oficial | [Python `asyncio` — Asynchronous I/O](https://docs.python.org/3/library/asyncio.html) |
| 📡 RFC | [RFC 793 — Transmission Control Protocol](https://tools.ietf.org/html/rfc793) |
| 📡 RFC | [RFC 768 — User Datagram Protocol](https://tools.ietf.org/html/rfc768) |
 
---
 
<div align="center">
---
 
Desenvolvido para a disciplina de **Redes de Computadores** · Engenharia de Software
 
*"A internet é apenas um monte de sockets abertos com muito cuidado."*
 
</div>
