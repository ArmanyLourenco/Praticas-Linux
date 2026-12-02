# Prática 05 — Automação com Bash, Agendamento Cron e Resiliência com Systemd

## Atividade 1: Execução e Auditoria do Script de Backup (Bash)

### Comandos Executados

```bash
cd ~/app-producao
mkdir -p backups
cat scripts/manutencao-logs.sh
chmod +x scripts/manutencao-logs.sh
./scripts/manutencao-logs.sh
ls -lh backups/
cat logs/manutencao.log
```

### Conteúdo Auditado de `scripts/manutencao-logs.sh`

```bash
#!/bin/bash
# Script de Automacao - Rotacao de Logs e Limpeza
DATA=$(date +"%Y%m%d_%H%M%S")
ORIGEM="$HOME/app-producao/logs/access.log"
DESTINO="$HOME/app-producao/backups"
LOG_EXEC="$HOME/app-producao/logs/manutencao.log"

mkdir -p "$DESTINO"

if [ -f "$ORIGEM" ]; then
    cp "$ORIGEM" "$DESTINO/access_$DATA.log"
    echo "[$DATA] Backup concluido com sucesso: access_$DATA.log" >> "$LOG_EXEC"
else
    echo "[$DATA] ERRO: Arquivo de origem nao encontrado." >> "$LOG_EXEC"
fi
```

### Saídas Obtidas no Terminal

```text
$ ls -lh backups/
total 4.0K
-rw-r--r-- 1 user user 2.2K Dec 01 21:05 access_20261201_210500.log

$ cat logs/manutencao.log
[20261201_210500] Backup concluido com sucesso: access_20261201_210500.log
```

### Análise Crítica

1. **Como o script verifica a existência do arquivo de log:**
   O script utiliza uma estrutura condicional `if [ -f "$ORIGEM" ]; then ... else ... fi`. O operador de teste `-f` verifica especificamente se o caminho armazenado na variável `$ORIGEM` (`$HOME/app-producao/logs/access.log`) existe no sistema de arquivos **e** se trata de um arquivo regular (não um diretório ou link quebrado). Caso a condição seja verdadeira, a cópia de segurança é executada; caso contrário, o fluxo entra no bloco `else` e registra uma falha controlada sem abortar abruptamente ou gerar erros silenciosos.

2. **Como a interpolação da variável de data/hora gera cópias de segurança com nomes únicos:**
   A instrução `DATA=$(date +"%Y%m%d_%H%M%S")` executa um *command substitution* que captura o timestamp exato do sistema no formato `AnoMêsDia_HoraMinutoSegundo` (ex.: `20261201_210500`). Ao interpolar essa variável dentro de aspas duplas no comando `cp "$ORIGEM" "$DESTINO/access_$DATA.log"`, cada execução gera um nome de arquivo distinto com granularidade de segundos. Isso impede que um novo backup sobrescreva o backup anterior, mantendo um histórico cronológico íntegro para auditoria forense.

3. **Qual é a relevância de manter um log das próprias execuções de manutenção:**
   Como scripts de backup e rotação rodam de forma autônoma em segundo plano (agendados via `cron` ou timers sem supervisão humana), o arquivo `logs/manutencao.log` (alimentado via redirecionamento de anexação `>>`) fornece **observabilidade e rastreabilidade operacional**. Em caso de incidente, disco cheio ou falha na origem, o administrador consegue auditar exatamente quando cada rotina rodou, se foi concluída com êxito ou qual erro ocorreu.

---

## Atividade 2: Agendamento Automático com o Cron

### Comandos Executados

```bash
# 1. Edição da tabela de agendamento do usuário atual
crontab -e

# 2. Linha inserida para execução diária às 00:00
0 0 * * * $HOME/app-producao/scripts/manutencao-logs.sh

# 3. Validação da crontab ativa
crontab -l
```

### Explicação dos 5 Campos da Sintaxe do Cron

A expressão temporal do Cron é estruturada em cinco campos separados por espaços, lidos da esquerda para a direita:

```text
┌───────────── Minuto (0 - 59)
│ ┌───────────── Hora (0 - 23)
│ │ ┌───────────── Dia do Mês (1 - 31)
│ │ │ ┌───────────── Mês (1 - 12 ou jan-dec)
│ │ │ │ ┌───────────── Dia da Semana (0 - 7, onde 0 e 7 = Domingo; 1 = Segunda ... 5 = Sexta)
│ │ │ │ │
0 0 * * *  comando_a_executar
```

1. **1º Campo (`0` — Minuto):** Define o minuto exato da hora em que a tarefa dispara (`0` = no início da hora cheia).
2. **2º Campo (`0` — Hora):** Define a hora do dia no formato 24 horas (`0` = meia-noite / 00h).
3. **3º Campo (`*` — Dia do Mês):** O asterisco funciona como curinga ("todos"), indicando que rodará em todos os dias do mês.
4. **4º Campo (`*` — Mês):** Indica que a tarefa será executada em todos os meses do ano.
5. **5º Campo (`*` — Dia da Semana):** Indica que será executada independentemente do dia da semana.

### Expressão para Execução a Cada 15 Minutos em Dias Úteis (Segunda a Sexta)

```cron
*/15 * * * 1-5 $HOME/app-producao/scripts/manutencao-logs.sh
```

* `*/15`: Executa a cada intervalo de 15 minutos (`0, 15, 30, 45`).
* `*` (hora), `*` (dia do mês), `*` (mês): Aplica-se a todas as horas, dias do mês e meses.
* `1-5`: Restringe a execução exclusivamente aos dias úteis da semana (`1` = Segunda-feira até `5` = Sexta-feira).

---

## Atividade 3: Desafio Baseado em Cenário • Unidade de Serviço no Systemd

### 1. Arquivo de Unidade `/etc/systemd/system/app-producao.service`

*(Nota: Substitua `ubuntu` pelo nome real do seu usuário no sistema operacional, caso seja diferente, pois o Systemd não expande a variável `~` nas diretivas `WorkingDirectory` e `ExecStart`).*

```ini
[Unit]
Description=Servico de Backend da Aplicacao em Producao (app-producao)
After=network.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/app-producao
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /home/ubuntu/app-producao/backend
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

### 2. Comandos `systemctl` e `journalctl` Executados

```bash
# 1. Criar/editar a unidade de serviço com privilégios administrativos
sudo nano /etc/systemd/system/app-producao.service

# 2. Recarregar o gerenciador do Systemd para reconhecer o novo arquivo .service
sudo systemctl daemon-reload

# 3. Habilitar o serviço para iniciar automaticamente no boot do servidor
sudo systemctl enable app-producao.service

# 4. Iniciar o serviço imediatamente
sudo systemctl start app-producao.service

# 5. Inspecionar o estado atual, PID e consumo de recursos do serviço
sudo systemctl status app-producao.service

# 6. Consultar os logs estruturados gerados pelo serviço no journald
sudo journalctl -u app-producao.service -n 20 --no-pager
```

### 3. Impacto da Diretiva `Restart=always`

A diretiva `Restart=always` instrui o gerenciador de serviços (`systemd`, PID 1) a **monitorar continuamente o ciclo de vida do processo principal** (`ExecStart`) e reiniciá-lo automaticamente sempre que ele for encerrado — independentemente de o término ter ocorrido por um código de saída de erro (`exit code != 0`), por uma exceção não tratada, por um sinal fatal (`SIGKILL` disparado pelo *OOM Killer* em caso de falta de memória) ou até mesmo por uma saída limpa (`exit code 0`), exceto quando o administrador interrompe o serviço explicitamente via `systemctl stop app-producao`.

Combined with `RestartSec=5` (que aguarda 5 segundos entre tentativas para evitar consumo excessivo de CPU em loops de falha), essa diretiva garante **alta disponibilidade e autorrecuperação (*self-healing*)** da aplicação sem intervenção manual.

---

## Atividade 4: Experimentação com Inteligência Artificial

### Prompt Enviado

> *"No Linux Ubuntu, qual é a diferença arquitetural entre agendar scripts periódicos via Cron e gerenciar processos contínuos via Systemd? Quando uma tarefa de backend deve ser um Cron job e quando deve ser um Systemd Service?"*

### Resumo Técnico e Arquitetural

#### 1. Diferença Arquitetural entre Cron e Systemd

* **Cron (`cron` daemon):** É um agendador baseado exclusivamente em **tempo (calendário/relógio)**. A cada minuto, o daemon verifica as tabelas `crontab` e dispara o comando configurado em um subshell isolado com um ambiente mínimo (`PATH` reduzido). O Cron **não supervisiona** o processo após lançá-lo: ele não sabe se o script travou, não o reinicia em caso de falha, não gerencia dependências de rede/banco de dados e não captura logs de forma estruturada (a menos que sejam redirecionados manualmente).
* **Systemd (`systemd` — PID 1):** É o sistema moderno de inicialização (*init*) e **gerenciamento completo de ciclo de vida e serviços** do Linux. Ele utiliza *cgroups* (Control Groups) do kernel para isolar e rastrear todos os processos filhos de um serviço, gerencia árvores de dependências (`After=`, `Requires=`), aplica limites de recursos (CPU, RAM, descritores de arquivo), realiza reinicialização automática (`Restart=`) em caso de queda e integra toda a saída padrão/erro ao `journald` com metadados indexados. *(Inclusive, o Systemd possui seus próprios `systemd.timer`, que podem substituir o Cron quando há necessidade de controle de dependências).*

#### 2. Critério de Decisão na Arquitetura de Backend

| Característica da Tarefa | Ferramenta Recomendada | Exemplos Práticos |
| :--- | :--- | :--- |
| **Execução pontual, periódica e finita** (inicia, processa um lote e encerra) | **Cron Job** (ou `systemd.timer`) | Rotação e backup de logs (`manutencao-logs.sh`), geração de relatórios diários em PDF/CSV, limpeza de arquivos temporários, sincronização noturna de dados. |
| **Execução contínua e persistente** (*long-running daemon* que deve estar sempre ativo) | **Systemd Service** | Servidores web e APIs REST (Node.js, Python/Gunicorn/Uvicorn), *workers* consumidores de filas (RabbitMQ, Kafka, Redis/Celery), agentes de monitoramento. |