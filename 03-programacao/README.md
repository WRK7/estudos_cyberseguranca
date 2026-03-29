# Módulo 03 — Programação para Hacking

> Hackers escrevem código. Python é a linguagem do hacker moderno — simples, poderosa e com bibliotecas para tudo.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Programar em Python do zero com foco em segurança
- Escrever scripts para automação de tarefas de pentest
- Criar ferramentas simples: port scanners, brute forcers, sniffers
- Usar bibliotecas Python essenciais para hacking
- Escrever scripts Bash para automação no terminal

---

## Por que Python para Hacking?

- Sintaxe simples — ideal para quem está aprendendo
- Biblioteca padrão rica (sockets, http, subprocess, os)
- Bibliotecas de segurança maduras (Scapy, Requests, Paramiko)
- Metasploit, Volatility, Impacket — escritos em Python
- 90% dos scripts de exploit e PoC na internet são em Python

---

## Conteúdos

### 1. Python — Fundamentos

#### Instalação
```bash
# Kali já vem com Python 3
python3 --version
pip3 --version

# Criar ambiente virtual (boa prática)
python3 -m venv venv
source venv/bin/activate
```

#### Variáveis e Tipos
```python
# Tipos básicos
nome = "Kali"           # str
porta = 80              # int
versao = 3.11           # float
ativo = True            # bool
nada = None             # NoneType

# Coleções
portas = [80, 443, 8080]        # list — ordenada, mutável
servicos = (21, "FTP")          # tuple — imutável
dados = {"ip": "10.0.0.1"}      # dict — chave:valor
ips_unicos = {1, 2, 3}          # set — sem duplicatas

# F-strings (formatação moderna)
ip = "192.168.1.1"
print(f"Varrendo {ip}...")
```

#### Condicionais
```python
porta = 22

if porta == 22:
    print("SSH encontrado!")
elif porta == 80:
    print("HTTP encontrado!")
else:
    print(f"Serviço desconhecido na porta {porta}")
```

#### Loops
```python
# For — iterar sobre sequências
portas = [21, 22, 80, 443, 8080]
for porta in portas:
    print(f"Verificando porta {porta}...")

# Range — gerar sequências numéricas
for porta in range(1, 1025):    # Portas 1 a 1024
    print(porta)

# While
tentativas = 0
while tentativas < 5:
    print(f"Tentativa {tentativas}")
    tentativas += 1
```

#### Funções
```python
def varrer_porta(ip, porta, timeout=1):
    """Verifica se uma porta está aberta."""
    import socket
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        resultado = sock.connect_ex((ip, porta))
        sock.close()
        return resultado == 0
    except Exception:
        return False

# Usando a função
if varrer_porta("192.168.1.1", 22):
    print("[+] Porta 22 aberta!")
```

#### Tratamento de Erros
```python
try:
    import socket
    s = socket.create_connection(("alvo.com", 80), timeout=3)
    print("[+] Conectado!")
    s.close()
except socket.timeout:
    print("[-] Timeout — porta fechada ou filtrada")
except ConnectionRefusedError:
    print("[-] Conexão recusada — porta fechada")
except Exception as e:
    print(f"[-] Erro: {e}")
```

---

### 2. Sockets — A Base da Comunicação de Rede

Tudo que trafega em rede usa sockets. Entender isso é fundamental.

#### Socket TCP Básico
```python
import socket

# Criar socket TCP
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Conectar
sock.connect(("192.168.1.10", 80))

# Enviar dados
sock.send(b"GET / HTTP/1.1\r\nHost: 192.168.1.10\r\n\r\n")

# Receber resposta
resposta = sock.recv(4096)
print(resposta.decode("utf-8", errors="ignore"))

sock.close()
```

#### Port Scanner Simples
```python
#!/usr/bin/env python3
"""
Port Scanner simples
Uso: python3 scanner.py 192.168.1.1 1 1024
"""
import socket
import sys
from concurrent.futures import ThreadPoolExecutor

def verificar_porta(ip, porta):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(0.5)
        resultado = sock.connect_ex((ip, porta))
        sock.close()
        if resultado == 0:
            try:
                servico = socket.getservbyport(porta)
            except Exception:
                servico = "desconhecido"
            print(f"[+] Porta {porta:5d}/tcp  ABERTA  ({servico})")
    except Exception:
        pass

def main():
    if len(sys.argv) < 4:
        print(f"Uso: {sys.argv[0]} <ip> <porta_inicio> <porta_fim>")
        sys.exit(1)

    ip = sys.argv[1]
    inicio = int(sys.argv[2])
    fim = int(sys.argv[3])

    print(f"\n[*] Varrendo {ip} — portas {inicio} a {fim}\n")

    with ThreadPoolExecutor(max_workers=100) as executor:
        for porta in range(inicio, fim + 1):
            executor.submit(verificar_porta, ip, porta)

    print("\n[*] Varredura concluída.")

if __name__ == "__main__":
    main()
```

#### Servidor TCP (Netcat em Python)
```python
import socket

servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
servidor.bind(("0.0.0.0", 9999))
servidor.listen(1)
print("[*] Aguardando conexão na porta 9999...")

conn, addr = servidor.accept()
print(f"[+] Conexão de {addr}")

while True:
    dados = conn.recv(1024)
    if not dados:
        break
    print(f"[>] Recebido: {dados.decode()}")
    conn.send(b"[ACK]\n")

conn.close()
```

---

### 3. Biblioteca Requests — HTTP

`requests` é a biblioteca mais usada para interagir com aplicações web.

```bash
pip3 install requests
```

#### Requisições Básicas
```python
import requests

# GET — buscar dados
r = requests.get("https://httpbin.org/get")
print(r.status_code)    # 200
print(r.json())         # Resposta JSON
print(r.headers)        # Cabeçalhos

# POST — enviar dados (ex: formulário de login)
dados = {"username": "admin", "password": "123456"}
r = requests.post("https://httpbin.org/post", data=dados)

# Com headers customizados
headers = {
    "User-Agent": "Mozilla/5.0",
    "Cookie": "sessao=abc123"
}
r = requests.get("https://alvo.com/admin", headers=headers)

# Desabilitar verificação SSL (útil em labs)
r = requests.get("https://alvo.local", verify=False)
```

#### Web Scraper de Diretórios (Gobuster em Python)
```python
#!/usr/bin/env python3
"""
Directory Brute Forcer simples
"""
import requests
import sys

def bruteforce_diretorios(url, wordlist_path):
    try:
        with open(wordlist_path, "r") as f:
            palavras = f.read().splitlines()
    except FileNotFoundError:
        print(f"[-] Wordlist não encontrada: {wordlist_path}")
        sys.exit(1)

    print(f"[*] Varrendo {url} com {len(palavras)} palavras...\n")

    for palavra in palavras:
        alvo = f"{url.rstrip('/')}/{palavra}"
        try:
            r = requests.get(alvo, timeout=3, allow_redirects=False)
            if r.status_code not in [404, 400]:
                print(f"[{r.status_code}] {alvo}")
        except requests.exceptions.RequestException:
            pass

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(f"Uso: {sys.argv[0]} <url> <wordlist>")
        sys.exit(1)
    bruteforce_diretorios(sys.argv[1], sys.argv[2])
```

---

### 4. Paramiko — SSH em Python

```bash
pip3 install paramiko
```

```python
import paramiko

def ssh_brute(ip, usuario, senhas):
    """Força bruta SSH."""
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    for senha in senhas:
        try:
            ssh.connect(ip, username=usuario, password=senha, timeout=3)
            print(f"[+] SENHA ENCONTRADA: {senha}")
            ssh.close()
            return senha
        except paramiko.AuthenticationException:
            print(f"[-] Falhou: {senha}")
        except Exception as e:
            print(f"[!] Erro: {e}")
            break

    return None

# Exemplo de uso (só em labs!)
senhas = ["123456", "admin", "password", "toor", "kali"]
ssh_brute("192.168.1.10", "root", senhas)
```

---

### 5. Scapy — Manipulação de Pacotes

Scapy permite criar, enviar e capturar pacotes de rede do zero.

```bash
pip3 install scapy
```

```python
from scapy.all import *

# Criar e enviar pacote ICMP (ping)
pkt = IP(dst="8.8.8.8") / ICMP()
resp = sr1(pkt, timeout=2, verbose=0)
if resp:
    print(f"[+] {resp[IP].src} está ativo!")

# ARP para descobrir hosts na rede local
def arp_scan(rede):
    """Descobre hosts ativos via ARP."""
    pacotes = ARP(pdst=rede)
    broadcast = Ether(dst="ff:ff:ff:ff:ff:ff")
    pkt = broadcast / pacotes
    resultados = srp(pkt, timeout=2, verbose=0)[0]

    hosts = []
    for _, recv in resultados:
        hosts.append({"ip": recv.psrc, "mac": recv.hwsrc})
        print(f"[+] {recv.psrc:15s} → {recv.hwsrc}")
    return hosts

# arp_scan("192.168.1.0/24")

# SYN Scan manual
def syn_scan(ip, porta):
    pkt = IP(dst=ip) / TCP(dport=porta, flags="S")
    resp = sr1(pkt, timeout=1, verbose=0)
    if resp and resp[TCP].flags == "SA":
        return True  # Porta aberta
    return False
```

---

### 6. Manipulação de Arquivos e Sistema

```python
import os
import subprocess

# Informações do sistema
print(os.getcwd())              # Diretório atual
print(os.getenv("PATH"))        # Variável de ambiente
os.listdir("/etc")              # Lista arquivos

# Executar comandos do sistema
resultado = subprocess.run(
    ["nmap", "-sV", "192.168.1.1"],
    capture_output=True,
    text=True
)
print(resultado.stdout)

# Ler arquivos com tratamento de erros
def ler_arquivo(caminho):
    try:
        with open(caminho, "r") as f:
            return f.read()
    except PermissionError:
        return "[-] Sem permissão"
    except FileNotFoundError:
        return "[-] Arquivo não encontrado"

# Escrever resultados em arquivo
with open("resultados.txt", "w") as f:
    f.write("Resultado do scan:\n")
    f.write(f"IP: 192.168.1.1 — Porta 80: Aberta\n")
```

---

### 7. Hashing e Codificação em Python

```python
import hashlib
import base64

# Hashing
texto = "senha123"
md5 = hashlib.md5(texto.encode()).hexdigest()
sha1 = hashlib.sha1(texto.encode()).hexdigest()
sha256 = hashlib.sha256(texto.encode()).hexdigest()

print(f"MD5:    {md5}")
print(f"SHA1:   {sha1}")
print(f"SHA256: {sha256}")

# Base64
encoded = base64.b64encode(b"usuario:senha").decode()
print(f"Base64: {encoded}")

decoded = base64.b64decode(encoded).decode()
print(f"Decodificado: {decoded}")

# Identificar hash (pelo tamanho)
hashes = {32: "MD5", 40: "SHA1", 64: "SHA256", 128: "SHA512"}
hash_exemplo = "5f4dcc3b5aa765d61d8327deb882cf99"
tamanho = len(hash_exemplo)
print(f"Provável tipo: {hashes.get(tamanho, 'Desconhecido')}")
```

---

### 8. Script Completo: Reconhecimento Automatizado

```python
#!/usr/bin/env python3
"""
Reconhecimento básico de alvo
Uso: python3 recon.py <ip_ou_dominio>
"""
import sys
import socket
import subprocess
import requests
from datetime import datetime

def banner():
    print("""
╔══════════════════════════════╗
║     Recon Tool  v1.0         ║
║   Apenas para uso em labs!   ║
╚══════════════════════════════╝
""")

def resolver_dns(alvo):
    try:
        ip = socket.gethostbyname(alvo)
        print(f"[DNS] {alvo} → {ip}")
        return ip
    except socket.gaierror:
        print(f"[DNS] Não resolvido: {alvo}")
        return alvo

def scan_portas(ip, portas_comuns):
    print(f"\n[SCAN] Verificando {len(portas_comuns)} portas em {ip}...")
    abertas = []
    for porta in portas_comuns:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(0.5)
        if sock.connect_ex((ip, porta)) == 0:
            abertas.append(porta)
            print(f"  [+] Porta {porta} — ABERTA")
        sock.close()
    return abertas

def checar_http(ip):
    for protocolo in ["http", "https"]:
        try:
            url = f"{protocolo}://{ip}"
            r = requests.get(url, timeout=3, verify=False)
            print(f"\n[HTTP] {url} → {r.status_code}")
            if "Server" in r.headers:
                print(f"  [Server] {r.headers['Server']}")
            if "X-Powered-By" in r.headers:
                print(f"  [X-Powered-By] {r.headers['X-Powered-By']}")
        except Exception:
            pass

def main():
    if len(sys.argv) != 2:
        print(f"Uso: {sys.argv[0]} <alvo>")
        sys.exit(1)

    banner()
    alvo = sys.argv[1]
    inicio = datetime.now()

    print(f"[*] Alvo: {alvo}")
    print(f"[*] Iniciado em: {inicio.strftime('%H:%M:%S')}\n")

    ip = resolver_dns(alvo)

    portas_comuns = [21, 22, 23, 25, 53, 80, 110, 135, 139,
                     143, 443, 445, 3306, 3389, 5432, 8080, 8443]
    abertas = scan_portas(ip, portas_comuns)

    if 80 in abertas or 443 in abertas or 8080 in abertas:
        checar_http(ip)

    fim = datetime.now()
    print(f"\n[*] Concluído em {(fim - inicio).seconds}s")
    print(f"[*] {len(abertas)} porta(s) abertas encontradas")

if __name__ == "__main__":
    main()
```

---

## Exercícios Práticos

- [ ] **Exercício 1:** Escreva um script Python que leia `/etc/passwd` e imprima apenas os nomes de usuário que têm shell `/bin/bash`
- [ ] **Exercício 2:** Crie um port scanner com threads que varre as primeiras 1024 portas e salva o resultado em arquivo
- [ ] **Exercício 3:** Escreva um script que recebe uma URL e tenta fazer login com combinações de usuário/senha de um arquivo
- [ ] **Exercício 4:** Use Scapy para fazer um ARP Scan na sua rede local (192.168.X.0/24) e listar todos os hosts ativos
- [ ] **Exercício 5:** Complete o módulo [**Python for Pentesters** no TryHackMe](https://tryhackme.com/room/pythonforcybersecurity)
- [ ] **Exercício 6:** Resolva 5 desafios de programação no [HackerRank Python Track](https://www.hackerrank.com/domains/python)

---

## Checklist de Progresso

- [ ] Escrevo scripts Python com funções, loops e tratamento de erros
- [ ] Crio port scanners usando sockets
- [ ] Faço requisições HTTP com a biblioteca `requests` e analiso as respostas
- [ ] Entendo como usar threads para paralelizar tarefas
- [ ] Sei criar e identificar hashes em Python
- [ ] Usei Scapy para enviar pacotes customizados
- [ ] Tenho um script de reconhecimento funcional

---

## Recursos

| Recurso | Tipo | Link |
|--------|------|------|
| Automate the Boring Stuff with Python | Livro gratuito | [automatetheboringstuff.com](https://automatetheboringstuff.com) |
| Black Hat Python (livro) | Livro pago | No Starch Press |
| Violent Python (livro) | Livro pago | Syngress |
| TryHackMe: Python Basics | Curso gratuito | [tryhackme.com](https://tryhackme.com/room/pythonbasics) |
| Scapy Documentation | Documentação | [scapy.readthedocs.io](https://scapy.readthedocs.io) |
| Python Docs pt-BR | Documentação oficial | [docs.python.org/pt-br](https://docs.python.org/pt-br/3/) |

---

**Módulo anterior:** [02 - Redes](../02-redes/README.md) | **Próximo módulo:** [04 - Web Hacking](../04-web-hacking/README.md)
