# Módulo 02 — Redes

> Redes são o campo de batalha do hacker. Entender como os dados trafegam é a base do hacking de rede, web e até escalação de privilégios.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Explicar o Modelo OSI e TCP/IP camada por camada
- Entender como IP, TCP, UDP, DNS e HTTP funcionam
- Analisar tráfego de rede com o Wireshark
- Calcular sub-redes e entender endereçamento IP
- Identificar portas e serviços comuns em uma varredura

---

## Conteúdos

### 1. Modelo OSI — As 7 Camadas

O modelo OSI é o mapa conceitual das redes. Cada camada tem responsabilidades específicas e vulnerabilidades específicas.

```
┌─────────────────────────────────────────────────────────┐
│  7 - Aplicação    HTTP, FTP, SSH, DNS, SMTP             │ ← Web hacking, phishing
│  6 - Apresentação SSL/TLS, compressão, cifras           │ ← Ataques a criptografia
│  5 - Sessão       Cookies, autenticação de sessão       │ ← Session hijacking
│  4 - Transporte   TCP, UDP — portas e confiabilidade    │ ← Port scanning, DoS
│  3 - Rede         IP, ICMP, roteamento                  │ ← IP spoofing, MITM
│  2 - Enlace       MAC, ARP, switches                    │ ← ARP Spoofing, MAC flood
│  1 - Física       Cabos, fibra, Wi-Fi (ondas)           │ ← Interceptação física
└─────────────────────────────────────────────────────────┘
```

> **Dica de memorização:** "Aprendiz Pode Sempre Tentar Redes Existentes Fáceis" (7 a 1 invertido)

---

### 2. Modelo TCP/IP (Prático)

Na prática, usa-se o modelo TCP/IP com 4 camadas:

| Camada TCP/IP | Equivale a OSI | Protocolos |
|--------------|----------------|-----------|
| Aplicação | 5, 6, 7 | HTTP, HTTPS, SSH, FTP, DNS, SMTP |
| Transporte | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP, ARP |
| Enlace/Acesso | 1, 2 | Ethernet, Wi-Fi |

---

### 3. Protocolo IP

#### IPv4
- Endereço de 32 bits, escrito em 4 octetos: `192.168.1.10`
- Faixa total: `0.0.0.0` a `255.255.255.255`
- Cerca de 4,3 bilhões de endereços (já esgotados)

#### Endereços Privados (RFC 1918)
| Faixa | Uso comum |
|-------|-----------|
| `10.0.0.0/8` | Redes corporativas grandes |
| `172.16.0.0/12` | Redes médias |
| `192.168.0.0/16` | Redes domésticas e pequenas empresas |

> **Pentest:** Ao entrar em uma rede interna, você está dentro de uma dessas faixas.

#### IPv6
- Endereço de 128 bits: `2001:0db8:85a3::8a2e:0370:7334`
- Veio para resolver o esgotamento do IPv4
- Ainda pouco explorado em pentests, mas crescendo

---

### 4. Sub-redes (Subnetting)

Sub-redes dividem uma rede maior em partes menores. Fundamental para entender o escopo de uma rede-alvo.

#### CIDR Notation
```
192.168.1.0/24
             └── 24 bits são a "máscara de rede"
                 Isso significa 256 endereços (0-255), com 254 usáveis
```

#### Tabela de Sub-redes Comuns
| CIDR | Máscara | Hosts Usáveis | Uso Típico |
|------|---------|---------------|-----------|
| /8 | 255.0.0.0 | ~16 milhões | ISPs, redes grandes |
| /16 | 255.255.0.0 | ~65 mil | Empresas grandes |
| /24 | 255.255.255.0 | 254 | Redes domésticas e pequenas |
| /25 | 255.255.255.128 | 126 | Sub-divisão de /24 |
| /30 | 255.255.255.252 | 2 | Links ponto a ponto |
| /32 | 255.255.255.255 | 1 | Host único (rotas específicas) |

#### Como Calcular Manualmente
```
Rede: 192.168.1.0/24

Endereço de rede:    192.168.1.0   (não usável)
Primeiro host:       192.168.1.1
Último host:         192.168.1.254
Broadcast:           192.168.1.255 (não usável)
Total de hosts: 2^(32-24) - 2 = 254
```

#### Ferramenta: ipcalc
```bash
ipcalc 192.168.1.0/24
```

---

### 5. TCP — Protocolo de Transporte Confiável

#### Three-Way Handshake
```
Cliente                    Servidor
   │                           │
   │──── SYN ─────────────────>│   "Quero me conectar"
   │<─── SYN-ACK ──────────────│   "Ok, pode vir"
   │──── ACK ─────────────────>│   "Confirmado, vamos!"
   │                           │
   │ [Conexão estabelecida]    │
   │                           │
   │──── FIN ─────────────────>│   Encerrando conexão
   │<─── FIN-ACK ──────────────│
```

> **Pentest:** O Nmap usa variações desse handshake para detectar portas abertas/fechadas/filtradas.

#### Flags TCP Importantes
| Flag | Significado | Uso em Hacking |
|------|------------|----------------|
| SYN | Iniciar conexão | SYN scan, SYN flood (DoS) |
| ACK | Confirmação | ACK scan para bypass de firewall |
| FIN | Encerrar conexão | FIN scan |
| RST | Reset (rejeição) | Indica porta fechada |
| PSH | Enviar dados imediatamente | — |
| URG | Dados urgentes | — |

---

### 6. UDP — Protocolo Sem Conexão

- Não tem handshake
- Mais rápido, mas sem garantia de entrega
- Usado por: DNS (porta 53), DHCP, jogos online, streaming, VoIP

```
Cliente            Servidor
   │                   │
   │──── dados ───────>│   Envia e torce para chegar
   │                   │
```

> **Pentest:** Varredura UDP é mais lenta e menos confiável. Nmap tem opção `-sU`.

---

### 7. Portas e Serviços Comuns

Decorar essas portas é fundamental. Elas aparecem em **todo** CTF e pentest.

| Porta | Protocolo | Serviço | Vulnerabilidades Comuns |
|-------|----------|---------|------------------------|
| 21 | TCP | FTP | Login anônimo, força bruta |
| 22 | TCP | SSH | Força bruta, chaves fracas |
| 23 | TCP | Telnet | Sem criptografia, texto claro |
| 25 | TCP | SMTP | Open relay, spam |
| 53 | TCP/UDP | DNS | Zone transfer, DNS spoofing |
| 80 | TCP | HTTP | Todas as vulnerabilidades web |
| 110 | TCP | POP3 | Credenciais em texto claro |
| 135 | TCP | RPC (Windows) | MS08-067, EternalBlue |
| 139/445 | TCP | SMB (Windows) | EternalBlue, Pass-the-Hash |
| 443 | TCP | HTTPS | Depende da aplicação |
| 3306 | TCP | MySQL | Credenciais padrão, injeção |
| 3389 | TCP | RDP (Windows) | Força bruta, BlueKeep |
| 5432 | TCP | PostgreSQL | Credenciais padrão |
| 6379 | TCP | Redis | Sem autenticação por padrão |
| 8080 | TCP | HTTP alternativo | Admin panels, aplicações |

---

### 8. DNS — Sistema de Nomes de Domínio

#### Como Funciona
```
Navegador pede "google.com"
      ↓
Resolver local (/etc/hosts) — tem? → retorna IP
      ↓ não tem
Servidor DNS Recursivo do ISP
      ↓
Root Nameserver (.) → indica .com nameserver
      ↓
TLD Nameserver (.com) → indica ns1.google.com
      ↓
Authoritative Nameserver (google) → retorna 142.250.X.X
      ↓
Navegador usa o IP para conectar
```

#### Tipos de Registros DNS
| Tipo | Função |
|------|--------|
| A | Nome → IPv4 |
| AAAA | Nome → IPv6 |
| CNAME | Alias (apelido) |
| MX | Servidor de e-mail |
| TXT | Texto livre (usado em SPF, DKIM) |
| NS | Nameserver autoritativo |
| PTR | IP → Nome (reverso) |
| SOA | Start of Authority — informações da zona |

#### Ataques Relacionados
- **DNS Zone Transfer:** Transfere todos os registros de uma zona (revela subdomínios)
- **DNS Enumeration:** Bruteforce de subdomínios
- **DNS Spoofing/Poisoning:** Responde com IP falso
- **DNS Tunneling:** Exfiltração de dados via DNS

```bash
# Enumerar registros DNS
nslookup -type=any alvo.com
dig any alvo.com
dig axfr alvo.com @ns1.alvo.com    # Tenta zone transfer

# Subdomínios
sublist3r -d alvo.com
amass enum -d alvo.com
```

---

### 9. HTTP/HTTPS

#### Anatomia de uma Requisição HTTP
```
GET /login HTTP/1.1
Host: exemplo.com
User-Agent: Mozilla/5.0 ...
Accept: text/html
Cookie: sessao=abc123
Content-Type: application/json

{"usuario": "admin", "senha": "123456"}
```

#### Métodos HTTP
| Método | Uso | Relevância |
|--------|-----|-----------|
| GET | Busca dados | Parâmetros na URL — SQLi, XSS |
| POST | Envia dados | Corpo da requisição — SQLi, CSRF |
| PUT | Atualiza recurso | Upload de arquivos maliciosos |
| DELETE | Remove recurso | Deleção não autorizada |
| OPTIONS | Lista métodos permitidos | Reconhecimento |
| HEAD | Só o cabeçalho | Reconhecimento furtivo |

#### Códigos de Status
| Código | Significado | Uso em Hacking |
|--------|------------|----------------|
| 200 | OK | Recurso existe |
| 301/302 | Redirect | Bypass de autenticação |
| 400 | Bad Request | Erro de input |
| 401 | Unauthorized | Requer autenticação |
| 403 | Forbidden | Existe mas está bloqueado |
| 404 | Not Found | Não existe |
| 500 | Server Error | Vazamento de informação |
| 503 | Service Unavailable | DoS efetivo |

---

### 10. Wireshark — Análise de Tráfego

O Wireshark captura e analisa pacotes de rede em tempo real.

#### Instalação
```bash
sudo apt install wireshark
```

#### Filtros Essenciais
```
# Por protocolo
http
dns
tcp
udp

# Por IP
ip.addr == 192.168.1.10
ip.src == 192.168.1.10
ip.dst == 192.168.1.10

# Por porta
tcp.port == 80
tcp.port == 443

# Por conteúdo
http contains "password"
tcp contains "admin"

# Combinações
http and ip.src == 192.168.1.10
dns or dhcp
```

#### Dicas de Análise
1. **Follow TCP Stream:** Clique direito em um pacote → "Follow" → "TCP Stream" — vê a conversa completa
2. **Export Objects:** File → Export Objects → HTTP — extrai arquivos transferidos
3. **Credentials em texto claro:** Use o filtro `http.request.method == POST` e procure senhas

---

## Exercícios Práticos

- [ ] **Exercício 1:** No terminal, use `ip a`, `ss -tulnp` e `ip route` no seu Kali. Entenda cada saída.
- [ ] **Exercício 2:** Calcule manualmente o range de hosts das redes: `10.0.0.0/8`, `172.20.0.0/16` e `192.168.5.0/27`
- [ ] **Exercício 3:** Use `dig` e `nslookup` para enumerar os registros DNS de um domínio público (ex: `dig any google.com`)
- [ ] **Exercício 4:** Abra o Wireshark, visite algumas páginas HTTP (não HTTPS), e capture senhas em texto claro no tráfego
- [ ] **Exercício 5:** Complete o room [**Networking** no TryHackMe](https://tryhackme.com/room/bpnetworking)
- [ ] **Exercício 6:** Use o Netcat para criar uma conexão simples: `nc -lvp 4444` em um terminal e `nc 127.0.0.1 4444` em outro

---

## Checklist de Progresso

- [ ] Explico as 7 camadas do modelo OSI e cito ataques em cada camada
- [ ] Entendo o Three-Way Handshake do TCP
- [ ] Calculo sub-redes com CIDR sem usar calculadora
- [ ] Conheço as portas mais importantes e seus serviços
- [ ] Sei enumerar registros DNS de um alvo
- [ ] Analiso capturas de tráfego no Wireshark e extraio informações
- [ ] Entendo as diferenças entre HTTP GET e POST e seus riscos
- [ ] Consigo descrever o que acontece desde digitar uma URL até a página carregar

---

## Recursos

| Recurso | Tipo | Link |
|--------|------|------|
| TryHackMe: Pre-Security Path | Trilha guiada | [tryhackme.com/path/outline/presecurity](https://tryhackme.com/path/outline/presecurity) |
| Cisco Networking Basics | Curso gratuito | [skillsforall.com](https://skillsforall.com/course/networking-basics) |
| Professor Messer Network+ | YouTube gratuito | [professormesser.com](https://www.professormesser.com) |
| Wireshark Tutorial Oficial | Documentação | [wireshark.org/docs](https://www.wireshark.org/docs/) |
| Subnet Calculator | Ferramenta | [subnet.today](https://subnet.today) |
| ipcalc (Linux) | Ferramenta CLI | `apt install ipcalc` |
| Computerphile: How DNS Works | Vídeo | YouTube |

---

**Módulo anterior:** [01 - Linux](../01-linux/README.md) | **Próximo módulo:** [03 - Programação](../03-programacao/README.md)
