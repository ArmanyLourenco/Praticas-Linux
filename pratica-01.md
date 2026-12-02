# Prática 01 — Navegação, Inspeção, Limpeza e filtros com find

## Atividade 1 — Navegação, inspeção e deploy atômico

### Comandos executados e observações

Os comandos abaixo foram executados no diretório raiz `app-producao/`.

```bash
ls -la
ls -l backend/
ln -s backend/api current-api
ls -l current-api
```

Saídas observadas:

```text
$ ls -la
total 32
drwxr-sr-x 7 oai oai_shared 4096 Nov 27 00:33 .
drwxrwsr-x 1 oai oai_shared 4096 Nov 27 00:33 ..
-rw-r--r-- 1 oai oai_shared 1172 Nov 27 00:33 README.md
drwxr-sr-x 3 oai oai_shared 4096 Nov 27 00:33 backend
drwxr-sr-x 2 oai oai_shared 4096 Nov 27 00:33 config
drwxr-sr-x 4 oai oai_shared 4096 Nov 27 00:33 frontend
drwxr-sr-x 2 oai oai_shared 4096 Nov 27 00:33 logs
drwxr-sr-x 2 oai oai_shared 4096 Nov 27 00:33 scripts
-rw-r--r-- 1 oai oai_shared    0 Nov 27 00:33 temp_build.tmp
$ ls -l backend/
total 4
drwxr-sr-x 2 oai oai_shared 4096 Nov 27 00:33 api
-rw-r--r-- 1 oai oai_shared    0 Nov 27 00:33 temp_debug.tmp
$ ln -s backend/api current-api
(sem saída)
$ ls -l current-api
lrwxrwxrwx 1 oai oai_shared 11 Nov 27 00:33 current-api -> backend/api
```

### Análise crítica

1. **Diferença entre `ls` e `ls -la`:** o `ls` comum lista os itens visíveis do diretório, normalmente omitindo nomes que começam com ponto. Já `ls -la` combina `-l` (formato longo, com permissões, proprietário, grupo, tamanho, data e nome) e `-a` (all), que inclui também os arquivos e diretórios ocultos, como `.env` e `.gitignore`, além das entradas `.` e `..`. Arquivos ocultos no Linux não são necessariamente especiais: por convenção, são nomes iniciados por ponto.

2. **O que `ln -s` realizou e sua utilidade no deploy:** `ln -s backend/api current-api` criou um link simbólico chamado `current-api` que aponta para `backend/api`. O link funciona como um caminho indireto para a versão ativa. Em um fluxo de deploy, novas versões podem ser preparadas em diretórios separados e testadas antes da ativação; depois, o apontamento `current-api` pode ser trocado para a nova versão por uma operação rápida de renomeação/troca de link. Assim, os processos e configurações que usam `current-api` passam a acessar a versão nova sem precisar copiar arquivos por cima da versão em uso. Isso reduz a janela de indisponibilidade e facilita rollback, bastando apontar novamente para a versão anterior. O link simbólico, sozinho, não garante zero downtime: a aplicação, o servidor e a troca do link precisam ser organizados para que processos existentes e novas requisições sejam tratados corretamente.

## Atividade 2 — Limpeza de resíduos e governança

### 1. Localizar e remover arquivos `.tmp`

Primeiro listei os arquivos encontrados para conferir o escopo antes de apagar. Em seguida, removi somente arquivos regulares cujo nome termina em `.tmp`, recursivamente a partir da raiz do projeto.

```bash
find . -type f -name '*.tmp' -print
find . -type f -name '*.tmp' -delete
```

Arquivos encontrados antes da remoção:

```text
./logs/cache_antigo.tmp
./backend/temp_debug.tmp
./temp_build.tmp
```

Verificação depois da remoção:

```bash
find . -type f -name '*.tmp' -print
```

```text
(nenhuma saída: não restaram arquivos .tmp)
```

**Raciocínio:** usei `-type f` para limitar a operação a arquivos regulares, `-name '*.tmp'` para selecionar a extensão solicitada e `-print` antes da exclusão para revisar a lista. Só depois executei `-delete`. Isso evita remover diretórios ou itens que não correspondam ao padrão.

### 2. Inicializar o arquivo de ambiente ativo

Comando executado:

```bash
cp config/env.template backend/.env
```

Verificação executada:

```bash
cmp -s config/env.template backend/.env && echo 'OK: backend/.env é idêntico a config/env.template'
```

Resultado: `OK: backend/.env é idêntico a config/env.template`

**Raciocínio:** copiei o modelo oficial para o caminho esperado pela aplicação. O comando substitui o conteúdo anterior de `backend/.env`, deixando o arquivo ativo alinhado ao modelo fornecido. Como `.env` pode conter credenciais e configurações locais, ele não deve ser versionado.

### 3. Criar/ajustar o `.gitignore`

Conteúdo gravado na raiz do projeto:

```gitignore
*.tmp
logs/*.log
backend/.env
```

Comando utilizado para criar o arquivo com essas regras:

```bash
printf '%s\n' '*.tmp' 'logs/*.log' 'backend/.env' > .gitignore
```

Conferência:

```bash
cat .gitignore
```

```text
*.tmp
logs/*.log
backend/.env
```

**Raciocínio:** `*.tmp` ignora arquivos temporários com essa extensão; `logs/*.log` ignora arquivos `.log` diretamente dentro de `logs/`; `backend/.env` impede que o arquivo local de ambiente e possíveis credenciais sejam adicionados ao Git. O `.gitignore` evita que arquivos ainda não rastreados sejam incluídos; se algum deles já estiver rastreado pelo Git, é necessário removê-lo do índice com `git rm --cached` para que a regra passe a surtir efeito.

## Atividade 3 — Pesquisa autônoma: filtros de tempo e tamanho no `find`

### 1. Arquivos modificados nos últimos 7 dias em `logs/`

```bash
find logs/ -type f -mtime -7 -print
```

**Explicação:** `logs/` define o diretório inicial da busca; `-type f` seleciona arquivos regulares; `-mtime -7` seleciona arquivos cuja última modificação ocorreu há menos de sete períodos de 24 horas, conforme a contagem em dias do `find`; `-print` exibe os caminhos encontrados.

Se a intenção for uma janela exata de 7 × 24 horas, com precisão maior que a contagem em dias de `-mtime`, pode-se usar:

```bash
find logs/ -type f -mmin -10080 -print
```

### 2. Diferença entre `-mtime -7` e `-mtime +7`

- `-mtime -7`: corresponde a arquivos modificados há menos de 7 períodos de 24 horas (o sinal de menos significa “menor que”).
- `-mtime +7`: corresponde a arquivos modificados há mais de 7 períodos de 24 horas completos, considerando que o `find` descarta a parte fracionária da contagem de períodos de 24 horas. Na prática, por esse arredondamento, `+7` seleciona arquivos com pelo menos 8 períodos completos de 24 horas.

Portanto, `-7` procura arquivos recentes, enquanto `+7` procura arquivos mais antigos que esse limite. O valor sem sinal (`-mtime 7`) seleciona a faixa cujo número inteiro de períodos de 24 horas é exatamente 7.

### 3. Filtrar arquivos com mais de 10 megabytes

```bash
find logs/ -type f -size +10M -print
```

**Explicação:** `-size` testa o tamanho do arquivo; `+` significa maior que o valor indicado; `10M` usa unidades de mebibytes (1 MiB = 1.048.576 bytes) no GNU `find`. Assim, o comando lista arquivos maiores que 10 MiB. Para combinar os dois critérios — modificados nos últimos 7 dias e maiores que 10 MiB — basta usar:

```bash
find logs/ -type f -mtime -7 -size +10M -print
```

## Referências

- GNU Findutils Manual, seção _Age Ranges_ e _Size_: https://www.gnu.org/software/findutils/manual/html_node/find_html/Age-Ranges.html
- Debian Manpages, `find(1)`: https://manpages.debian.org/trixie/findutils/find.1.en.html

## Atividade 4 — Experimentação com Inteligência Artificial

O comando file identifica o tipo de conteúdo de um arquivo, como texto, script ou imagem JPEG, analisando seus bytes internos e assinaturas, mesmo sem extensão.

Já o comando stat exibe informações sobre o arquivo, como tamanho, permissões, proprietário, datas de acesso e modificação.

Resumindo: file identifica o tipo do arquivo, enquanto stat apresenta suas propriedades e metadados.
