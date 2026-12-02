# Prática 02 — Hardening, Edição de Configurações e Mineração Forense de Logs

---

## Atividade 1: Hardening de Permissões e Análise Crítica (Requisito 04)

### Comandos Executados

```bash
cd ~/app-producao
chmod 755 config logs backend frontend
chmod 644 backend/api/server.js config/env.template
chmod 600 backend/.env
ls -ld backend
ls -l backend/.env
```

### Saída Validada

```text
drwxr-xr-x 3 user user 4096 Nov 26 22:50 backend
-rw------- 1 user user  165 Nov 26 22:50 backend/.env
```

---

### Análise Crítica

#### 1. O que significa a máscara octal `600` em termos de permissões de leitura, escrita e execução para o dono, grupo e outros?

Na notação octal do Linux, cada dígito representa um conjunto de permissões obtido pela soma de valores binários (`4` = leitura/`r`, `2` = escrita/`w`, `1` = execução/`x`, `0` = nenhuma permissão):

* **Primeiro dígito (`6` = `4 + 2` — Dono / *Owner*):** O proprietário do arquivo possui permissão de **leitura (`r`)** e **escrita (`w`)**, sem permissão de execução (`-`). Em notação simbólica: `rw-`.
* **Segundo dígito (`0` — Grupo / *Group*):** Os usuários pertencentes ao grupo associado ao arquivo não possuem **nenhuma permissão** (nem leitura, nem escrita, nem execução). Em notação simbólica: `---`.
* **Terceiro dígito (`0` — Outros / *Others*):** Todos os demais usuários do sistema não possuem **nenhuma permissão**. Em notação simbólica: `---`.

A representação simbólica completa resultante é `-rw-------`.

#### 2. Por que o arquivo `backend/.env` exige estritamente essa restrição (`600`) em um servidor real?

O arquivo `.env` armazena variáveis de ambiente sensíveis e confidenciais da aplicação, tais como:
* Credenciais de conexão com bancos de dados (usuários, senhas, hosts);
* Chaves privadas de assinatura de tokens (ex.: `JWT_SECRET`);
* Chaves de APIs externas e gateways de pagamento;
* Segredos de criptografia.

Em um servidor de produção compartilhado ou multiusuário (onde rodam outros serviços, agentes de monitoramento ou contas de terceiros), caso o arquivo `.env` possua permissão de leitura para o grupo ou para outros (como `644`), qualquer usuário local ou processo comprometido de baixo privilégio poderá ler essas credenciais, resultando no comprometimento imediato do banco de dados e da infraestrutura. Com `600`, apenas o usuário proprietário sob o qual a aplicação é executada consegue ler e modificar o arquivo.

#### 3. Por que conceder permissão `chmod 777` em diretórios de aplicação web é considerado uma falha crítica de segurança pela comunidade de infraestrutura?

A permissão `777` (`rwxrwxrwx`) concede acesso irrestrito de **leitura, escrita e execução** para **qualquer usuário ou processo** do sistema operacional. Em ambientes web, isso acarreta riscos severos:
* **Injeção e Alteração de Código (Defacement / Backdoors):** Qualquer conta comprometida ou serviço vulnerável no servidor pode modificar arquivos de código-fonte (`server.js`, scripts de manutenção, templates) ou substituir binários e bibliotecas.
* **Execução Remota de Código (RCE):** Se combinada a uma falha de *upload* de arquivos ou *path traversal*, um atacante pode gravar *web shells* ou scripts maliciosos no diretório e executá-los diretamente.
* **Exfiltração e Destruição de Dados:** Qualquer processo local pode ler arquivos internos, listar estruturas de diretórios e apagar logs ou dados essenciais da aplicação, violando os princípios de **Menor Privilégio** (*Least Privilege*) e **Defesa em Profundidade**.

---

## Atividade 2: Edição de Configurações no Terminal (Requisito 05)

### Procedimento Executado

1. Abertura do arquivo no editor `nano`:
   ```bash
   nano backend/.env
   ```
2. Edição do conteúdo:
   * Localização da diretiva `PORT` e alteração do valor para `PORT=8080`.
   * Navegação até o final do arquivo e inserção da nova diretiva `MAX_REQUEST_LIMIT=100`.
3. Salvamento e saída utilizando os atalhos de teclado do `nano`:
   * **`Ctrl + O`** (*Write Out*): Grava as alterações no disco.
   * **`Enter`**: Confirma o nome do arquivo (`backend/.env`) a ser sobrescrito.
   * **`Ctrl + X`** (*Exit*): Encerra o editor e retorna ao prompt do shell.
4. Validação do conteúdo final no terminal:
   ```bash
   cat backend/.env
   ```

### Conteúdo Validado de `backend/.env`

```env
NODE_ENV=production
PORT=8080
DB_HOST=127.0.0.1
DB_USER=prod_admin
DB_PASS=S3nh@Sup3rS3cr3t@2026!
JWT_SECRET=chave_mestra_jwt_nao_compartilhar
MAX_REQUEST_LIMIT=100
```

---

## Atividade 3: Desafio Prático — Mineração Forense de Logs (Requisito 06)

### 1. Identificação de Ataque de Força Bruta

**Comando completo:**
```bash
grep "POST /api/v1/login" logs/access.log | grep " 401 " | awk '{print $1}' | sort | uniq -c | sort -nr
```

**Resultado obtido:**
```text
     10 192.168.1.15
      3 10.0.0.99
```
* **Resposta:** O endereço IP **`192.168.1.15`** realizou o maior número de tentativas de login malsucedidas, totalizando **10 tentativas** com código HTTP `401` no endpoint `/api/v1/login`.

**Explicação detalhada do pipeline:**
* `grep "POST /api/v1/login" logs/access.log`: Filtra apenas as linhas do log referentes a requisições `POST` direcionadas ao endpoint de autenticação.
* `grep " 401 "`: Restringe o resultado anterior somente às respostas que retornaram o código de status HTTP `401` (*Unauthorized*).
* `awk '{print $1}'`: Extrai exclusivamente a primeira coluna de cada linha filtrada (que corresponde ao endereço IP de origem da requisição).
* `sort`: Ordena os endereços IP em ordem alfabética/numérica, agrupando ocorrências idênticas em linhas adjacentes (requisito obrigatório para o funcionamento correto do `uniq`).
* `uniq -c`: Elimina linhas duplicadas adjacentes e exibe na frente de cada IP a contagem (`-c`) de quantas vezes ele apareceu.
* `sort -nr`: Reordena o resultado de forma numérica (`-n`) e decrescente (`-r`), posicionando o IP com maior número de tentativas no topo da saída.

---

### 2. Identificação de Falhas Críticas (HTTP 500)

**Comando completo:**
```bash
awk '$9 == 500' logs/access.log | wc -l
```
*(Alternativa equivalente com `grep`: `grep -E '" 500 ' logs/access.log | wc -l`)*

**Resultado obtido:**
```text
4
```
* **Resposta:** Foram registradas **4 requisições** com código HTTP `500` (*Internal Server Error*) no arquivo `logs/access.log` (todas originadas do IP `172.16.0.8` no endpoint `/api/v1/checkout`).

**Explicação detalhada do pipeline:**
* `awk '$9 == 500' logs/access.log`: Analisa cada linha do arquivo de log dividido por espaços e filtra exatamente aquelas em que o nono campo (`$9`, correspondente ao código de status HTTP no formato *Combined Log Format*) é igual a `500`.
* `wc -l`: Conta o número total de linhas (`-l`) recebidas da saída do `awk`, fornecendo a quantidade exata de ocorrências de erro interno no servidor.

---

### 3. Geração de Relatório de IPs Suspeitos (Erros 4xx ou 5xx)

**Comando completo:**
```bash
awk '$9 ~ /^[45][0-9]{2}$/ {print $1}' logs/access.log | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt
```

**Conteúdo gerado em `logs/relatorio-incidentes.txt`:**
```text
     10 192.168.1.15
      4 172.16.0.8
      3 10.0.0.99
      2 192.168.1.50
```

**Explicação detalhada do pipeline:**
* `awk '$9 ~ /^[45][0-9]{2}$/ {print $1}' logs/access.log`: Verifica se o nono campo (`$9`, status HTTP) corresponde à expressão regular `^[45][0-9]{2}$` (qualquer código de 3 dígitos iniciado por `4` ou `5`, abrangendo toda a família de erros `4xx` e `5xx`). Quando há correspondência, imprime o primeiro campo (`$1`, o endereço IP).
* `sort`: Ordena os IPs extraídos para permitir o agrupamento consecutivo.
* `uniq -c`: Agrupa os IPs repetidos e contabiliza o total de requisições com erro geradas por cada um.
* `sort -nr`: Ordena a lista de forma numérica e reversa (do IP com maior volume de erros para o menor).
* `> logs/relatorio-incidentes.txt`: Redireciona a saída padrão do pipeline diretamente para o arquivo `logs/relatorio-incidentes.txt`, criando-o ou sobrescrevendo-o com o relatório consolidado.

---

## Atividade 4: [Pesquisa Autônoma] Edição em Lote com `sed` (Requisito 06)

### 1. Alteração direta com `sed -i`

Para substituir `PORT=8080` por `PORT=3000` diretamente no arquivo `backend/.env` sem abrir um editor interativo, utiliza-se:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

**Detalhamento da sintaxe:**
* `-i` (*in-place*): Edita o arquivo diretamente no disco em vez de apenas imprimir o resultado na saída padrão.
* `s/padrão/substituição/`: Comando de substituição do `sed`.
* `^PORT=8080$`: Expressão regular ancorada no início (`^`) e no fim (`$`) da linha, garantindo que apenas a linha exata `PORT=8080` seja alterada, sem afetar outras variáveis semelhantes (como `PROXY_PORT=8080`).

### 2. Por que o uso de `sed` em pipelines de automação (CI/CD) é preferível à edição manual?

* **Não-interatividade e Automação Total:** Pipelines de CI/CD (GitHub Actions, GitLab CI, Jenkins) executam em ambientes *headless* (sem interface gráfica ou terminal interativo). Editores como `nano` ou `vim` travariam a execução aguardando entrada humana, enquanto o `sed` processa fluxos de texto de forma autônoma.
* **Determinismo e Reprodutibilidade:** O comando `sed` aplica exatamente a mesma transformação todas as vezes que o pipeline é executado, eliminando erros humanos de digitação (*typos*) comuns em edições manuais.
* **Velocidade e Escalabilidade:** Permite modificar dezenas ou centenas de arquivos de configuração simultaneamente em milissegundos durante etapas de *build* ou *deploy*.
* **Rastreabilidade (Infraestrutura como Código):** Os comandos ficam versionados nos scripts de deploy/pipeline, permitindo auditar exatamente qual alteração foi aplicada em cada ambiente (homologação, produção, etc.).

---

## Atividade 5: Experimentação com Inteligência Artificial

### Prompt Enviado
> *"No Linux Ubuntu, por que a permissão chmod 777 em diretórios de upload de um servidor web representa uma vulnerabilidade crítica de execução remota de código? Qual é a configuração correta de usuário, grupo e permissões octais para mitigar esse risco em aplicações web?"*

### Resposta e Síntese Técnica

#### 1. Por que `chmod 777` em diretórios de upload gera risco crítico de Execução Remota de Código (RCE)?

Quando um diretório de *upload* (como `/var/www/app/uploads`) recebe permissão `777` (`rwxrwxrwx`), qualquer usuário ou daemon do sistema operacional passa a ter direito total de gravação, leitura e execução naquele caminho:

1. **Gravação Irrestrita (*Arbitrary File Upload*):** Se a aplicação possuir qualquer falha na validação de extensão ou tipo MIME, um atacante envia um arquivo malicioso (como um *web shell* em PHP, JSP ou script executável). Como o diretório permite escrita irrestrita, o servidor web salva o arquivo sem bloqueios.
2. **Escalonamento Lateral entre Serviços:** Mesmo que a aplicação principal seja segura, se outro serviço de baixo privilégio no mesmo servidor (ex.: um contêiner mal isolado, um daemon secundário ou conta comprometida) sofrer invasão, ele poderá gravar arquivos diretamente no diretório de upload da aplicação web graças ao bit de escrita para *Others* (`7`).
3. **Execução pelo Servidor Web:** Se o diretório de upload estiver dentro da raiz pública acessível via HTTP/HTTPS e o servidor web estiver configurado para interpretar scripts naquela pasta, basta o atacante requisitar a URL do arquivo enviado (ex.: `https://site.com/uploads/shell.php`) para executar comandos arbitrários no sistema operacional sob o usuário do servidor web (`www-data`).

#### 2. Configuração correta de usuário, grupo e permissões octais para mitigar o risco

Para aplicar o princípio do menor privilégio no Ubuntu (considerando o usuário padrão de servidores web como `www-data` e um usuário de deploy como `deploy`):

1. **Propriedade (`chown`):**
   * O código-fonte da aplicação pertence ao usuário de deploy (`deploy:www-data`), impedindo que o servidor web altere o próprio código.
   * Apenas o diretório específico de uploads pertence ao usuário do servidor web (`www-data:www-data`), pois ele precisa gravar os arquivos enviados pelos usuários.

   ```bash
   sudo chown -R deploy:www-data /var/www/app
   sudo chown -R www-data:www-data /var/www/app/uploads
   ```

2. **Permissões Octais (`chmod`):**
   * **Diretórios da aplicação (`755` ou `750`):** Dono lê, escreve e atravessa (`7`), grupo apenas lê e atravessa (`5`), outros sem acesso (`0` em `750`).
   * **Arquivos de código-fonte (`644` ou `640`):** Dono lê e escreve (`6`), grupo apenas lê (`4`), sem bit de execução.
   * **Arquivos sensíveis como `.env` (`600`):** Apenas o dono lê e escreve.
   * **Diretório de uploads (`750` ou `770`):** Apenas `www-data` pode gravar novos arquivos (`7`), bloqueando completamente *Others* (`0`).
   * **Arquivos dentro de uploads (`640`):** Apenas leitura e escrita para o dono (`6`), leitura para o grupo (`4`) e **nunca** permissão de execução.

   ```bash
   find /var/www/app -type d -exec chmod 750 {} \;
   find /var/www/app -type f -exec chmod 640 {} \;
   chmod 750 /var/www/app/uploads
   ```

3. **Camada Extra de Proteção (Desabilitar Execução no Servidor Web):**
   Além das permissões do sistema de arquivos, deve-se configurar o servidor web (Nginx/Apache) para **nunca executar scripts** dentro do diretório de uploads, servindo-os estritamente como arquivos estáticos (imagens, PDFs, etc.).