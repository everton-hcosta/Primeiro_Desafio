# Projeto: Simulação de Ataques de Força Bruta (Kali + Medusa)

**Resumo:**
Este repositório documenta um laboratório prático de cibersegurança (ambiente controlado) onde utilizamos Kali Linux + Medusa contra VMs vulneráveis (Metasploitable 2, DVWA) para estudar ataques de força bruta, password spraying e enumeração SMB. Contém contexto, passo a passo, wordlists de exemplo, comandos usados, validação dos acessos e recomendações de mitigação.

> **Aviso legal e ético**
> Todas as atividades descritas aqui foram realizadas em um ambiente controlado e isolado (VMs pessoais). Não execute ataques contra sistemas que você não possui autorização explícita. Uso fora do ambiente de teste é ilegal e antiético.

---

## Índice

1. [Objetivo](#objetivo)
2. [Ambiente](#ambiente)
3. [Ferramentas principais](#ferramentas-principais)
4. [Wordlists usadas](#wordlists-usadas)
5. [Cenários e procedimentos](#cenários-e-procedimentos)
   * FTP (força bruta)
   * DVWA (form-based web login)
   * SMB (password spraying + enumeração)
6. [Boas práticas](#boas-práticas)

---

## Objetivo

Demonstrar, de forma prática, como ataques de força bruta e password spraying funcionam em serviços comuns (FTP, web form, SMB) e como detectar/mitigar essas técnicas em ambientes reais.

---

## Ambiente

* Host: máquina física com VirtualBox (rede *Host-only* / *internal network* para isolar).
* VM 1: **Kali Linux** (atacante).
* VM 2: **Metasploitable 2** (alvo vulnerável) — serviços: FTP, SMB, DVWA (em /var/www/html/dvwa quando instalado).
* Rede: 192.168.56.0/24 (exemplo). IP alvo no exemplo: `192.168.56.101`.
* Ferramentas: `medusa`, `nmap`, `hydra`, `john`, `wpscan`, `patator`, `smbclient`, `enum4linux`, `msfconsole` (se necessário).

---

## Ferramentas principais

* **Medusa** — ferramenta de força bruta paralela (server-side protocols + web-form via `-M web-form`).
* **nmap** — descoberta e fingerprinting de serviços.
* **Hydra** — alternativa a Medusa para força bruta.
* **Metasploitable** e **DVWA** — alvos intencionalmente vulneráveis.

---

## Wordlists usadas

Exemplos simples criadas no laboratório (substitua/expanda conforme necessário):

* `users.txt`

  ```
  user
  msfadmin
  admin
  root
  ```
* `pass.txt`

  ```
  123456
  password
  qwerty
  msfadmin
  ```

Dica: mantenha wordlists pequenas para testes iniciais; depois aumente com wordlists populares (rockyou.txt) para simulações mais realistas.

---

## Cenários e procedimentos

### 1) Descoberta inicial (nmap)

Mapear serviços do alvo, o comando a seguir realiza varredura completa de portas TCP, detecção de versão e sistema operacional, salvando a saída em `nmap_fullscan.txt`:

```bash
nmap -sS -sV -O -p- 192.168.56.101 -oN nmap_fullscan.txt
```

Exemplo de saída (trecho) em `nmap_fullscan.txt`:

```bash
# Nmap 7.95 scan initiated Tue Oct  7 19:02:29 2025 as: /usr/lib/nmap/nmap --privileged -sS -sV -O -p- -oN nmap_fullscan.txt 192.168.56.101
Nmap scan report for 192.168.56.101
Host is up (0.0057s latency).
Not shown: 65505 closed tcp ports (reset)
PORT      STATE SERVICE     VERSION
21/tcp    open  ftp         vsftpd 2.3.4
22/tcp    open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp    open  telnet      Linux telnetd
25/tcp    open  smtp        Postfix smtpd
53/tcp    open  domain      ISC BIND 9.4.2
80/tcp    open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)

```

Saída completa: [notes/nmap_fullscan.txt](./notes/nmap_fullscan.txt)

O comando abaixo faz varredura mais rápida em portas comuns (1-1024) e salva em `smallscan.txt`:

```bash
nmap -sS -sV -p 1-1024 192.168.56.101 -oN smallscan.txt
```

O que cada opção faz:

nmap — ferramenta de varredura de rede.

* `-sS` — SYN scan (também chamado "stealth scan"). Envia pacotes SYN e observa respostas para identificar portas abertas. Normalmente exige privilégios de root/administrador. É mais discreto que um "connect" completo, mas não invisível — IDS/IPS e logs de firewall ainda detectam.

* `-sV` — detecção de versão: tenta conectar/induzir respostas para identificar o serviço e a versão que está rodando em cada porta aberta (ex.: OpenSSH 7.9p1).

* `-O` — detecção do sistema operacional (OS fingerprinting): tenta adivinhar o SO remoto (Linux, Windows, versão aproximada) baseado em características das respostas do IP stack. Também geralmente requer privilégios elevados e pode enviar pacotes que são mais "ruidosos".

* `-p-` — varre todas as portas TCP de 1 a 65535 (port scan completo).

* `192.168.56.101` — alvo (IP da máquina que será escaneada).

* `-oN nmap_fullscan.txt` — salva a saída em formato "normal" para o ficheiro nmap_fullscan.txt (legível).

É necessário interpretar os resultados para identificar serviços expostos (FTP, HTTP, SMB, etc).

---

### 2) Força bruta em FTP (exemplo)

Com Medusa (modo FTP):

Criação de listas simples (exemplo):

```bash
"user\nmsfadmin\nadmin\nroot" > users.txt

"123456\npassword\nqwerty\nmsfadmin" > pass.txt
```
Comando Medusa:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```
Exemplo de saída com sucesso:

```bash
2025-10-07 19:24:50 ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

Explicação:

* `-h` host alvo
* `-U users.txt` lista de usuários
* `-P pass.txt` lista de senhas
* `-M ftp` módulo/protocolo
* `-t 6` threads, quantidade de tentativas paralelas

Atente-se aos resultados com os statuts ACCOUNT FOUND E SUCCESS, depois use as credenciais encontradas para validar o acesso com `ftp` ou conforme serviço.

---

### 3) Força bruta em web form (DVWA)

Na aula foi apresentado o Medusa, mas tive dificuldades na utilização, então usei o Hydra, que é similar.

Comando Hydra:

```bash
hydra -L users.txt -P pass.txt 192.168.56.101 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed" \
  -t 6 -vV
```

Exemplo de saída com sucesso:

```bash
[80][http-post-form] host: 192.168.56.101   login: admin   password: password
```

Atentar-se à linha com `login: admin   password: password`, que indica sucesso.

Explicação dos parâmetros:

* `-L`: Especifica arquivo com lista de USUÁRIOS
* `users.txt`: Arquivo contendo os nomes de usuário (um por linha)
* `-P`: Especifica arquivo com lista de SENHAS
* `pass.txt`: Arquivo contendo as senhas (uma por linha)
* `192.168.56.101`: IP ou hostname do servidor onde o DVWA está rodando
* `http-post-form`: Indica que o alvo é um formulário web que usa o método POST
* `"/dvwa/login.php`:username=^USER^&password=^PASS^&Login=Login:Login failed": Define o caminho do formulário e os parâmetros:
** `/dvwa/login.php`: URL do formulário de login
** `username=^USER^&password=^PASS^&Login=Login`: Parâmetros enviados no POST, onde ^USER^ e ^PASS^ são substituídos por cada combinação de usuário/senha testada
* `Login failed`: String que indica falha no login (a resposta do servidor contém essa string quando o login falha)
* `-t 6`: Número de threads paralelas (aumenta a velocidade do ataque)

---

## Comandos exemplares (Resumo)

* Gerar listas (exemplo):

```bash
printf "user\nmsfadmin\nadmin\nroot\n" > users.txt
printf "123456\npassword\nqwerty\nmsfadmin\n" > pass.txt
```

* Força bruta FTP (Hydra):


```bash
hydra -L users.txt -P pass.txt 192.168.56.101 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed" \
  -t 6 -vV
```

* Varredura Nmap:

```bash
nmap -sS -sV -O 192.168.56.101 -oN nmap_scan.txt
```

---

## Boas práticas

Para mitigar força bruta / password spraying e reduzir superfície de ataque:

1. **Política de senhas fortes:** exigir senhas complexas e troca periódica quando aplicável.
2. **MFA (Autenticação Multifactores):** bloquear logins apenas com senha.
3. **Rate-limiting / lockout:** limitar tentativas de login por IP/usuário e introduzir bloqueios progressivos.
4. **Monitoramento e alertas:** detectar spikes de tentativas de autenticação e bloquear IPs suspeitos.
5. **Logs centralizados:** manter logs de autenticação para auditoria.
6. **Hardening de serviços expostos:** desabilitar serviços não usados, restringir via firewall (access lists), aplicar patches.
7. **Proteção de web forms:** CSRF token, reCAPTCHA, verificação de origem e proteção contra automação.
8. **Treinamento de usuários:** conscientização para evitar senhas fracas e phishing.
9. **Auditorias regulares:** testes de penetração e revisões de segurança periódicas.
10. **Atualizações e patches:** manter sistemas e software atualizados para corrigir vulnerabilidades conhecidas.
11. **Segregação de rede:** isolar sistemas críticos e limitar acesso a serviços sensíveis.
