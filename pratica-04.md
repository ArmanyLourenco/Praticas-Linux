# Prática 04 — Diagnóstico HTTP, Shell Scripting e Governança Criptográfica SSH

## Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting (Requisito 09)

### Comandos Executados

```bash
cd ~/app-producao
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
ss -tuln | grep 8080
curl -I http://localhost:8080/api/server.js
echo 'export APP_API_URL="http://localhost:8080"' >> ~/.bashrc
echo "alias check-api='curl -s -I \$APP_API_URL | head -n 1'" >> ~/.bashrc
source ~/.bashrc
check-api
pkill -f "http.server 8080" 2>/dev/null || true
```

### Saídas Obtidas no Terminal

```text
$ ss -tuln | grep 8080
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*

$ curl -I http://localhost:8080/api/server.js
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Thu, 26 Nov 2026 23:10:00 GMT
Content-type: text/javascript
Content-Length: 989
Last-Modified: Thu, 26 Nov 2026 22:30:00 GMT

$ check-api
HTTP/1.0 200 OK
```

### Análise Crítica

#### 1. Significado das principais informações retornadas pelo cabeçalho HTTP (`curl -I`)

A flag `-I` (`--head`) instrui o `curl` a realizar uma requisição HTTP `HEAD`, solicitando ao servidor apenas os metadados de resposta (cabeçalhos) sem baixar o corpo do arquivo. Os campos principais retornados significam:

* **Código de Status HTTP (`HTTP/1.0 200 OK`):** Indica o protocolo utilizado (`HTTP/1.0`) seguido pelo código numérico de resultado da requisição (`200 OK`), confirmando que o recurso solicitado (`/api/server.js`) foi encontrado e entregue com sucesso pelo servidor.
* **Tipo de Conteúdo MIME (`Content-type: text/javascript`):** Informa ao cliente (navegador ou ferramenta de linha de comando) qual é a natureza e o formato dos dados enviados para que ele saiba como interpretá-los corretamente (neste caso, um arquivo de código-fonte JavaScript de `989` bytes).
* **Servidor (`Server: SimpleHTTP/0.6 Python/3.12.3`):** Identifica o software e a versão do servidor web responsável por processar e responder à requisição (no laboratório, o módulo nativo `http.server` do Python). *(Nota de segurança: em ambientes reais de produção, recomenda-se ocultar ou ofuscar a versão exata no cabeçalho `Server` para dificultar o reconhecimento por atacantes).*

#### 2. Para que serve o arquivo `~/.bashrc` e por que é necessário executar `source ~/.bashrc`?

* **Função do `~/.bashrc`:** É um script de inicialização armazenado no diretório pessoal (`~`) de cada usuário que é lido e executado automaticamente pelo interpretador **Bash** sempre que uma nova sessão interativa de terminal (não-login shell) é aberta. Ele serve para persistir personalizações do ambiente do usuário, como variáveis de ambiente (`export`), funções auxiliares, configurações de histórico e atalhos de comando (`alias`).
* **Necessidade do `source ~/.bashrc`:** Como o arquivo `~/.bashrc` só é carregado automaticamente no momento em que um novo terminal é iniciado, alterações gravadas nele com `echo ... >> ~/.bashrc` não afetam a sessão atual que já está aberta em memória. O comando `source` (ou seu equivalente `.`) força o shell atual a ler e executar imediatamente o conteúdo atualizado do arquivo no mesmo processo do terminal, tornando a variável `$APP_API_URL` e o comando `check-api` disponíveis na hora, sem precisar fechar e reabrir a janela do terminal.

---

## Atividade 2: Desafio Prático — Governança Criptográfica SSH (Requisito 10)

### Comandos Executados

```bash
# 1. Garantir a existência da pasta ~/.ssh e gerar o par de chaves Ed25519 sem passphrase
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""

# 2. Aplicar hardening de permissões na pasta ~/.ssh e na chave privada
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app

# 3. Cadastrar a chave pública em authorized_keys e restringir suas permissões
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/id_ed25519_app.pub

# 4. Auditoria final da estrutura
ls -la ~/.ssh
```

### Saída Validada (`ls -la ~/.ssh`)

```text
total 20
drwx------ 2 user user 4096 Nov 26 23:12 .
drwxr-x--- 5 user user 4096 Nov 26 23:12 ..
-rw------- 1 user user  105 Nov 26 23:12 authorized_keys
-rw------- 1 user user  419 Nov 26 23:12 id_ed25519_app
-rw-r--r-- 1 user user  105 Nov 26 23:12 id_ed25519_app.pub
```

### Fundamentação Teórica das Permissões Octais Aplicadas

* **`chmod 700 ~/.ssh` (`drwx------`):** Concede leitura (`r`), escrita (`w`) e travessia (`x`) **exclusivamente ao usuário proprietário**. Bloqueia completamente qualquer acesso de leitura ou listagem por outros usuários locais, impedindo que terceiros descubram quais chaves existem ou modifiquem arquivos de configuração SSH (`config`, `known_hosts`).
* **`chmod 600 ~/.ssh/id_ed25519_app` (`-rw-------`):** A chave privada é o equivalente criptográfico absoluto da identidade e senha do usuário. Com permissão `600`, apenas o dono pode lê-la e gerenciá-la (sem bit de execução, pois chaves são arquivos de dados, não programas). O cliente `ssh` verifica essa permissão antes de iniciar qualquer conexão e aborta a operação caso ela esteja mais aberta.
* **`chmod 600 ~/.ssh/authorized_keys` (`-rw-------`):** Este arquivo lista todas as chaves públicas autorizadas a efetuar login remoto naquela conta. Se um usuário mal-intencionado pudesse escrever neste arquivo (por exemplo, com `666` ou `777`), ele poderia injetar sua própria chave pública e assumir o controle total da conta via SSH. O daemon `sshd` exige que apenas o proprietário tenha permissão de escrita (`StrictModes yes`).
* **`chmod 644 ~/.ssh/id_ed25519_app.pub` (`-rw-r--r--`):** A chave pública destina-se a ser distribuída para servidores de destino. Ela pode ser lida por outros processos (`4`), mas a permissão de escrita permanece restrita ao proprietário (`6`) para evitar adulterações.

---

## Atividade 3: [Pesquisa Autônoma] Hardening do Daemon OpenSSH

### 1. As 3 diretivas fundamentais de segurança em `/etc/ssh/sshd_config`

1. **`PasswordAuthentication no`:** Desabilita completamente a autenticação interativa por senha no servidor SSH. Com essa diretiva ativa, o daemon aceita exclusivamente métodos criptográficos fortes (como chaves assimétricas Ed25519/RSA), tornando inútil qualquer tentativa de adivinhação de senhas.
2. **`PermitRootLogin no`:** Proíbe o login direto na conta de superusuário (`root`) via SSH, mesmo que o atacante possua a senha ou uma chave configurada para o `root`. Isso obriga administradores e pipelines a se autenticarem primeiro com uma conta nominal sem privilégios (ex.: `deploy`) e utilizarem `sudo` quando necessário, garantindo rastreabilidade e auditoria de quem executou cada ação administrativa.
3. **`PubkeyAuthentication yes`:** Habilita explicitamente a autenticação baseada em pares de chaves pública/privada (assimétricas), permitindo que clientes que detenham a chave privada correspondente à chave pública registrada em `~/.ssh/authorized_keys` estabeleçam sessões seguras e automatizadas sem transmissão de segredos pela rede.

*(Nota operacional: após alterar `/etc/ssh/sshd_config`, deve-se sempre validar a sintaxe com `sudo sshd -t` antes de recarregar o serviço com `sudo systemctl reload ssh` para evitar bloqueio de acesso remoto).*

### 2. Por que manter a autenticação tradicional por login e senha aberta na porta 22 torna o servidor vulnerável?

A porta `22/TCP` é constantemente varrida em escala global por *botnets* e scanners automatizados na internet:

* **Ataques de Força Bruta e Dicionário:** Ferramentas automatizadas (como Hydra e Medusa) testam milhares de combinações de usuários comuns (`admin`, `ubuntu`, `user`, `postgres`) e listas de senhas vazadas por minuto. Basta uma única conta com senha fraca ou reutilizada para comprometer todo o servidor.
* **Esgotamento de Recursos (DoS):** O processamento contínuo de milhares de tentativas de handshake e verificação de hash de senhas consome ciclos de CPU, memória e gera gigabytes de logs em `/var/log/auth.log`, degradando o desempenho da aplicação hospedada.
* **Risco de Interceptação/Phishing:** Senhas são segredos compartilhados transmitidos durante a autenticação; chaves criptográficas assimétricas, por outro lado, nunca trafegam pela rede (apenas uma assinatura matemática de desafio-resposta é enviada).

---

## Atividade 4: Experimentação com Inteligência Artificial

### Prompt Enviado

> *"No Linux, por que o cliente OpenSSH se recusa terminantemente a utilizar uma chave privada caso ela esteja com permissão 644 ou 777, exibindo o erro 'Permissions are too open'? Explique a fundamentação técnica de segurança defensiva por trás dessa decisão de projeto."*

### Análise Técnica e Relação com o Princípio do Menor Privilégio

#### 1. Fundamentação Técnica da Trava de Segurança (`Permissions are too open`)

Quando o cliente `ssh` é invocado, antes mesmo de iniciar o *handshake* criptográfico na rede, ele executa uma chamada de sistema (`stat()` / `fstat()`) sobre o arquivo de chave privada e seu diretório pai para inspecionar os bits de permissão (modo do arquivo) e o UID do proprietário.

Se o arquivo possuir qualquer bit de permissão ativo para **Grupo** ou **Outros** (como `644`, onde grupo e outros têm leitura `4`, ou `777`, onde todos têm acesso total), o OpenSSH interrompe imediatamente a execução com a mensagem:
`WARNING: UNPROTECTED PRIVATE KEY FILE! Permissions 0644 for '...' are too open.`

Essa decisão de projeto (*Fail-Safe Defaults*) baseia-se em dois pilares defensivos:

* **Prevenção de Comprometimento Silencioso:** Se uma chave privada estiver legível por outros usuários ou processos no sistema (`644`), qualquer conta de baixo privilégio comprometida no servidor pode copiar a chave silenciosamente e usá-la para movimentação lateral em toda a infraestrutura conectada, sem que o dono perceba que sua identidade foi roubada.
* **Garantia de Integridade contra Injeção/Adulteração:** Se a chave estiver gravável por terceiros (`666` ou `777`), um atacante poderia substituí-la ou corrompê-la. Ao recusar o uso da chave insegura, o OpenSSH força o administrador a corrigir a falha de configuração antes de confiar na credencial.

#### 2. Relação com o Princípio do Menor Privilégio (*Principle of Least Privilege*)

O **Princípio do Menor Privilégio** determina que todo usuário, programa ou processo deve ter acesso **apenas** aos recursos e informações estritamente necessários para cumprir sua função legítima — e nada além disso.

Na autenticação SSH:
* Nenhum outro usuário do sistema operacional, daemon de monitoramento ou serviço web precisa ler a sua chave privada pessoal ou de deploy.
* Portanto, conceder permissão de leitura para *Grupo* ou *Outros* (`644`) viola diretamente o menor privilégio, expondo um segredo crítico a sujeitos que não têm necessidade de conhecê-lo (*Need-to-Know*).
* A regra `600` (`-rw-------`) imposta pelo OpenSSH traduz esse princípio diretamente para o sistema de arquivos POSIX, garantindo isolamento criptográfico estrito no nível do kernel.