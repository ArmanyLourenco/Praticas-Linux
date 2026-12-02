# Prática 03 — Gerenciamento de Processos, Sinais e Diagnóstico de Hardware

## Atividade 1: Execução em Background e Encerramento Gracioso (Requisito 07)

### Comandos Executados

```bash
cd ~/app-producao
mkdir -p pids
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
echo $! > pids/api.pid
cat pids/api.pid
ps aux | grep "http.server 8080" | grep -v grep
kill -15 $(cat pids/api.pid)
```

### Saídas Obtidas no Terminal

```text
$ cat pids/api.pid
4821

$ ps aux | grep "http.server 8080" | grep -v grep
user      4821  0.1  0.3  28416 14200 pts/0    S    23:05   0:00 python3 -m http.server 8080 --directory backend

$ kill -15 $(cat pids/api.pid)
[1]+  Terminated              python3 -m http.server 8080 --directory backend > logs/api.log 2>&1
```

### Análise Crítica

#### 1. O que os operadores `&` e `> logs/api.log 2>&1` realizaram na linha de execução da aplicação?

* **`> logs/api.log` (Redirecionamento de `stdout`):** Redireciona a saída padrão (descritor de arquivo `1` — mensagens informativas normais geradas pelo servidor) do terminal diretamente para o arquivo `logs/api.log`, criando-o ou sobrescrevendo-o.
* **`2>&1` (Redirecionamento de `stderr` para `stdout`):** Redireciona a saída de erro padrão (descritor de arquivo `2` — exceções, alertas e *stack traces*) para o mesmo destino onde o descritor `1` (`stdout`) está apontando no momento. Dessa forma, tanto os logs normais quanto os erros ficam centralizados em `logs/api.log`.
* **`&` (Execução em *Background* / Segundo Plano):** Instrui o shell a executar o comando de forma assíncrona em segundo plano, devolvendo imediatamente o controle do prompt ao usuário sem bloquear o terminal enquanto o servidor HTTP permanece rodando.

#### 2. O que a variável especial `$!` capturou para ser salva dentro de `pids/api.pid`?

No shell Linux (Bash/Sh), a variável especial `$!` armazena o **PID (*Process ID*) do último processo iniciado em segundo plano (*background*)**. Ao executar `echo $! > pids/api.pid`, gravamos o identificador numérico exclusivo atribuído pelo kernel ao processo `python3 -m http.server` dentro de um arquivo de controle (`api.pid`), permitindo monitorá-lo ou encerrá-lo posteriormente de maneira precisa e automatizada.

#### 3. Qual é a diferença técnica essencial entre o sinal `SIGTERM` (`kill -15`) e o sinal `SIGKILL` (`kill -9`)? Por que na administração de servidores web é uma péssima prática iniciar o encerramento de serviços diretamente com `kill -9`?

* **`SIGTERM` (Sinal 15 — *Terminate*):** É um pedido educado e interceptável de encerramento enviado ao processo. A aplicação pode capturar esse sinal por meio de *signal handlers* e executar uma rotina de limpeza (*Graceful Shutdown*) antes de finalizar.
* **`SIGKILL` (Sinal 9 — *Kill*):** É uma ordem imediata e inegociável tratada diretamente pelo **kernel do Linux**, que remove o processo da tabela de agendamento instantaneamente. O processo não recebe o sinal e não tem nenhuma oportunidade de executar código de limpeza.

**Por que evitar `kill -9` como primeira opção em servidores web:**
Encerrar um servidor web diretamente com `kill -9` interrompe requisições HTTP em andamento no meio da transmissão (gerando erros `502 Bad Gateway` ou conexões resetadas para os clientes), deixa transações de banco de dados incompletas ou travadas (*locks*), impede o esvaziamento (*flush*) de buffers de logs e arquivos em disco (podendo corromper dados) e deixa sockets de rede e arquivos temporários órfãos no sistema. O `kill -9` deve ser utilizado apenas como último recurso quando o processo está travado (*deadlock*) e não responde ao `SIGTERM`.

---

## Atividade 2: Desafio Prático — Diagnóstico de Hardware e Portas de Rede (Requisito 08)

### 1. Auditoria de Memória RAM

**Comando executado:**

```bash
free -h
```

**Resumo da saída obtida:**

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       1.9Gi       3.4Gi        42Mi       2.4Gi       5.5Gi
Swap:          2.0Gi          0B       2.0Gi
```

* **Memória Total (`total`):** `7.7Gi` — Capacidade física total de memória RAM instalada e reconhecida pelo kernel.
* **Memória Usada por Processos Ativos (`used`):** `1.9Gi` — Memória efetivamente alocada e em uso pelo sistema operacional e pelas aplicações ativas no momento.
* **Memória em Buffers/Cache (`buff/cache`):** `2.4Gi` — Memória utilizada pelo kernel para cache de páginas de disco (*Page Cache*) e buffers de I/O, visando acelerar leituras e escritas no sistema de arquivos.

**Como interpretar os valores de memória RAM no Linux:**
No Linux, o ditado *"memória livre é memória desperdiçada"* aplica-se diretamente à leitura do `free -h`. O kernel utiliza proativamente a RAM ociosa para armazenar dados lidos recentemente do disco na coluna `buff/cache`. Por isso, olhar apenas para a coluna `free` (`3.4Gi`) pode dar a falsa impressão de que a memória está quase esgotada em servidores em produção. O indicador real de saúde e folga de memória para iniciar novas aplicações é a coluna **`available`** (`5.5Gi`), pois ela soma a memória totalmente livre (`free`) com a parcela de `buff/cache` que o kernel pode liberar imediatamente sem impacto de performance caso um processo precise de RAM.

### 2. Auditoria de Armazenamento

**Comando executado:**

```bash
df -h /
```

**Resumo da saída obtida:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        40G   11G   27G  29% /
```

* **Resultado:** A partição raiz (`/`) possui capacidade total de `40G`, com `11G` utilizados e `27G` disponíveis, apresentando **29% de ocupação (`Use%`)** — patamar saudável e com ampla margem operacional para logs e deploys.

### 3. Auditoria de Portas Ocupadas

**Sequência de comandos executados:**

```bash
# 1. Inicia a API em background na porta 8080 e salva o PID
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
echo $! > pids/api.pid

# 2. Inspeciona a porta 8080 com ss (Socket Statistics)
ss -tulpn | grep :8080

# (Alternativa equivalente com lsof)
# lsof -i :8080

# 3. Encerra o processo graciosamente
kill -15 $(cat pids/api.pid)
```

**Resumo da saída obtida (`ss -tulpn | grep :8080`):**

```text
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*    users:(("python3",pid=4912,fd=3))
```

* **Diagnóstico:** A saída comprova que o protocolo `tcp` está em estado `LISTEN` na porta `8080` em todas as interfaces (`0.0.0.0:8080`), vinculado exatamente ao processo **`python3`** com **`PID 4912`**. Após a verificação, o serviço foi encerrado de forma limpa com `kill -15`.

---

## Atividade 3: [Pesquisa Autônoma] Métricas de Memória no `top` / `htop` (Requisito 08)

### 1. Diferença conceitual entre `VIRT`, `RES` e `SHR`

* **`VIRT` (*Virtual Image* / Memória Virtual Total):** Representa todo o espaço de endereçamento virtual reservado pelo processo. Inclui o código do próprio programa, bibliotecas compartilhadas mapeadas, arquivos mapeados em memória (*mmap*), memória alocada mas ainda não utilizada (*lazy allocation*) e memória que eventualmente esteja em *Swap*. É apenas uma reserva lógica, não consumo físico real.
* **`RES` (*Resident Size* / Memória Residente):** Indica a quantidade exata de **memória RAM física** não paginada (não enviada para *Swap*) que o processo está efetivamente ocupando naquele instante. Engloba tanto a memória privada exclusiva do processo quanto a parcela das bibliotecas compartilhadas carregadas na RAM por ele.
* **`SHR` (*Shared Memory* / Memória Compartilhada):** Representa a porção da memória virtual (`VIRT`) que pode ser compartilhada com outros processos no sistema — por exemplo, bibliotecas dinâmicas padrão do sistema (`libc`, `libssl`) ou segmentos de memória compartilhada (IPC).

### 2. Qual dessas métricas reflete com maior precisão a memória física ocupada por um processo web (Node.js ou Python)?

A métrica **`RES` (*Resident Size*)** é a que reflete com maior precisão o consumo real de memória RAM física de um processo Node.js ou Python em execução. 

* O valor de `VIRT` costuma ser artificialmente gigantesco (frequentemente na casa de gigabytes em aplicações Node.js devido à reserva de *heap* da engine V8 e mapeamento de threads), não refletindo o uso real de hardware.
* Já o `RES` mostra exatamente quanto da RAM física da máquina está comprometida com aquele worker ou servidor web, sendo o parâmetro fundamental para dimensionar contêineres, definir limites de memória (`memory limits`) e prevenir quedas por *OOM Killer* (*Out Of Memory*).

---

## Atividade 4: Experimentação com Inteligência Artificial

### Prompt Enviado

> *"No Linux Ubuntu, por que processos que são encerrados abruptamente com kill -9 podem deixar portas TCP presas em estado TIME_WAIT ou conexões de banco de dados órfãs? Como uma aplicação Node.js ou Python deve tratar o sinal SIGTERM para realizar um encerramento gracioso (Graceful Shutdown)?"*

### Resumo Técnico dos Principais Pontos Aprendidos

#### 1. Impacto do `kill -9` na pilha TCP e no Banco de Dados

* **Portas TCP em `TIME_WAIT` e Reset de Conexões:** Quando um processo morre instantaneamente via `SIGKILL`, o kernel do Linux assume a responsabilidade de fechar os *file descriptors* abertos. Para conexões ativas, o kernel envia pacotes `TCP FIN` ou `TCP RST` abruptos aos clientes. Conforme a especificação do protocolo TCP (RFC 793), o lado que inicia o fechamento ativo da conexão entra no estado **`TIME_WAIT`** (geralmente por 60 segundos no Ubuntu, definido por `net.ipv4.tcp_fin_timeout`) para garantir que pacotes atrasados na rede não sejam confundidos com uma nova conexão na mesma porta. Se a aplicação não utilizava a opção de socket `SO_REUSEADDR`, uma tentativa imediata de reiniciar o servidor na mesma porta falhará com o erro `Address already in use`.
* **Conexões de Banco de Dados Órfãs:** Pools de conexão (como `pg`, `mysql2` ou `SQLAlchemy`) mantêm sockets persistentes abertos com o servidor de banco de dados. Com `kill -9`, a aplicação não envia o pacote protocolar de encerramento (`COM_QUIT` no MySQL ou `Terminate` no PostgreSQL). O banco de dados não percebe imediatamente que o cliente morreu e mantém a sessão, a memória alocada e eventuais *locks* de transações abertas até que o *timeout* de rede (`tcp_keepalive`) expire — o que, sob alta carga, pode esgotar o limite máximo de conexões (`max_connections`) do banco.

#### 2. Como implementar *Graceful Shutdown* com `SIGTERM` em Node.js e Python

Para evitar esses problemas, a aplicação deve registrar um *listener* para o sinal `SIGTERM` (e `SIGINT`), interrompendo a entrada de novas requisições e aguardando a conclusão das tarefas em andamento antes de sair:

* **Exemplo em Node.js:**
  ```javascript
  process.on('SIGTERM', () => {
    console.log('SIGTERM recebido. Iniciando encerramento gracioso...');
    // 1. Para de aceitar novas conexões HTTP, mas conclui as ativas
    server.close(async () => {
      console.log('Servidor HTTP fechado.');
      // 2. Fecha o pool de conexões com o banco de dados
      await dbPool.end();
      console.log('Conexões com o banco encerradas.');
      process.exit(0);
    });
  });
  ```

* **Exemplo em Python (usando o módulo `signal`):**
  ```python
  import signal
  import sys

  def graceful_shutdown(signum, frame):
      print("SIGTERM recebido. Encerrando servidor e liberando recursos...")
      # Fecha o servidor HTTP e encerra conexões de banco de dados
      httpd.server_close()
      db_connection.close()
      sys.exit(0)

  signal.signal(signal.SIGTERM, graceful_shutdown)
  ```