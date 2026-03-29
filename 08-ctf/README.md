# Módulo 08 — CTF (Capture The Flag)

> CTFs são competições de hacking onde você resolve desafios para encontrar "flags" — strings secretas que provam que você completou o desafio. É a melhor forma de praticar hacking de forma legal e divertida.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Entender o formato e as categorias de competições CTF
- Usar as plataformas mais populares para praticar
- Aplicar uma metodologia de resolução de desafios
- Escrever write-ups profissionais
- Participar de competições ao vivo no CTFtime

---

## O que é um CTF?

CTF (Capture The Flag) é uma competição de cybersegurança onde participantes resolvem desafios de hacking para encontrar strings secretas chamadas **flags**, normalmente no formato:

```
flag{este_e_o_texto_secreto}
picoCTF{exemplo_de_flag}
HTB{hash_ou_texto}
```

Existem dois formatos principais:

| Formato | Descrição |
|---------|-----------|
| **Jeopardy** | Desafios independentes por categoria e pontuação. Mais comum para iniciantes. |
| **Attack-Defense** | Times atacam e defendem serviços simultaneamente. Mais avançado. |

---

## Categorias de Desafios

### Web
Exploração de aplicações web.
- SQL Injection, XSS, CSRF, IDOR, SSRF
- Command Injection, LFI/RFI, JWT fraco
- Ferramentas: Burp Suite, SQLMap, navegador

### Pwn (Binary Exploitation)
Exploração de binários compilados.
- Buffer Overflow, Format String
- Return-Oriented Programming (ROP)
- Heap Exploitation
- Ferramentas: GDB, pwndbg, pwntools, ROPgadget

### Reverse Engineering (RE)
Entender como um programa funciona sem o código fonte.
- Descompilar executáveis, analizar assembly
- Cracking de programas, análise de malware
- Ferramentas: Ghidra, IDA Free, Radare2, strings, ltrace, strace

### Criptografia
Quebrar sistemas criptográficos mal implementados.
- RSA fraco, AES ECB, Caesar, Vigenère, XOR
- Hashes, Base64, codificações diversas
- Ferramentas: CyberChef, Python, SageMath, RsaCtfTool

### Forensics
Análise de dados para encontrar evidências.
- Análise de imagens de disco, memória RAM
- Recuperação de arquivos deletados, metadados
- Análise de capturas de rede (PCAP), logs
- Ferramentas: Volatility, Autopsy, Wireshark, Binwalk, Foremost

### Steganografia
Encontrar dados ocultos em arquivos.
- Imagens, áudio, texto, PDFs
- LSB, metadados, arquivos embutidos
- Ferramentas: Steghide, Binwalk, Exiftool, Zsteg, Stegsolve, Sonic Visualizer

### OSINT (Open Source Intelligence)
Coletar informações públicas para resolver desafios.
- Geolocalização por fotos, metadados, redes sociais
- Wayback Machine, Google Dorks, Shodan
- Ferramentas: Google, Shodan, TheHarvester, Maltego

### Misc (Miscellaneous)
Desafios que não se encaixam nas categorias acima.
- Programação, lógica, puzzles
- Encoding, trivia sobre segurança

### Hardware / IoT
Análise de firmware e comunicação de hardware.
- UART, JTAG, SPI
- Análise de firmware de roteadores

---

## Plataformas de Prática

### Para Iniciantes (Começar Aqui)
| Plataforma | Formato | Por que usar |
|-----------|---------|-------------|
| [PicoCTF](https://picoctf.org) | Jeopardy | Feito para estudantes, muito didático |
| [TryHackMe](https://tryhackme.com) | Guiado + CTF-like | Aprende e pratica ao mesmo tempo |
| [OverTheWire](https://overthewire.org/wargames/) | Wargames | Foca em Linux e fundamentos |
| [CryptoHack](https://cryptohack.org) | Jeopardy Crypto | Melhor plataforma para aprender crypto |

### Intermediário
| Plataforma | Formato | Por que usar |
|-----------|---------|-------------|
| [HackTheBox](https://www.hackthebox.com) | Machines + CTF | Máquinas realistas, grande comunidade |
| [VulnHub](https://www.vulnhub.com) | VMs para download | Offline, infinitas opções |
| [CTFlearn](https://ctflearn.com) | Jeopardy | Desafios organizados por dificuldade |
| [Root-Me](https://www.root-me.org) | Jeopardy | Muitas categorias, bom conteúdo |

### Competições ao Vivo
| Plataforma | Formato |
|-----------|---------|
| [CTFtime](https://ctftime.org) | Calendário de todos os CTFs do mundo |
| [HackTheBox CTF Events](https://ctf.hackthebox.com) | CTFs específicos do HTB |

### Por Categoria Específica
| Categoria | Plataforma |
|----------|-----------|
| Web | [PortSwigger Web Academy](https://portswigger.net/web-security) |
| Pwn | [pwn.college](https://pwn.college) |
| RE | [crackmes.one](https://crackmes.one) |
| Crypto | [CryptoHack](https://cryptohack.org) |
| OSINT | [Sofia Santos OSINT](https://gralhix.com/list-of-osint-exercises/) |

---

## Metodologia de Resolução

### Para Desafios Web
```
1. Recon
   └── Inspecionar código-fonte (Ctrl+U)
   └── DevTools → Network, Console, Application
   └── Leer robots.txt, sitemap.xml
   └── Wappalyzer (identificar tecnologias)

2. Enumerar
   └── Gobuster/FFuf para diretórios
   └── Burp Suite para interceptar requisições

3. Testar Vulnerabilidades
   └── Parâmetros na URL → SQLi, XSS, LFI
   └── Formulários → CSRF, injection
   └── Cookies e tokens → manipulação

4. Explorar e capturar flag
```

### Para Desafios de Crypto
```
1. Identificar o tipo de cifra/encoding
   └── CyberChef → "Magic" (detecta automaticamente)
   └── Tamanho do hash → tipo de algoritmo
   └── dcode.fr → identifica cifras clássicas

2. Procurar fraquezas
   └── Chave curta? → brute force
   └── Base64/Base32? → decodificar direto
   └── RSA? → verificar parâmetros fracos

3. Aplicar ataque
4. Decifrar e encontrar a flag
```

### Para Forensics / Steganografia
```
1. Análise inicial
   └── file arquivo           ← Tipo real
   └── exiftool arquivo       ← Metadados
   └── strings arquivo        ← Texto visível
   └── xxd arquivo | head     ← Bytes iniciais (magic bytes)

2. Procurar dados ocultos
   └── binwalk arquivo        ← Arquivos embutidos
   └── steghide extract       ← Dados em imagens
   └── zsteg arquivo.png      ← LSB e outros

3. Análise de capturas de rede (PCAP)
   └── Wireshark → filtros por protocolo
   └── Follow TCP/HTTP Stream
   └── Export Objects (arquivos transferidos)

4. Análise de memória (Volatility)
```

### Para Challenges de Pwn
```
1. Análise básica
   └── file binario           ← Arquitetura, stripped?
   └── checksec binario       ← Proteções ativas (ASLR, NX, PIE)
   └── strings binario        ← Strings úteis

2. Análise dinâmica
   └── ltrace / strace        ← Chamadas de biblioteca e sistema
   └── GDB com pwndbg         ← Debug interativo

3. Análise estática
   └── Ghidra ou IDA Free     ← Decompilar
   └── Procurar função main, funções interessantes

4. Desenvolver exploit (pwntools)
```

---

## OverTheWire — Guia de Início

OverTheWire é o melhor ponto de partida para iniciantes absolutos.

### Bandit (Linux para iniciantes)
```bash
# Nível 0 — conectar via SSH
ssh bandit0@bandit.labs.overthewire.org -p 2220
# Senha: bandit0

# Cada nível você encontra a senha para o próximo
# bandit0 → bandit1 → bandit2 → ... → bandit34

# Conceitos cobertosPor nível:
# 0-5:   ls, cat, find, file, du, uniq, strings
# 6-10:  find avançado, grep, sort, tr
# 11-15: codificações, openssl, nc, xxd
# 16-20: SSL, portas, bash avançado
# 21-26: cron, scripts, setuid
```

---

## Como Escrever Write-ups

Write-ups documentam a solução de um desafio. São essenciais para:
- Fixar o aprendizado
- Construir portfólio
- Ajudar a comunidade

### Estrutura de um Bom Write-up
```markdown
# [Nome do CTF] — [Nome do Desafio] [Categoria] [Pontos]

## Informações
- **CTF:** NomeCTF 2024
- **Categoria:** Web
- **Pontos:** 200
- **Dificuldade:** Médio

## Descrição
[Copie a descrição original do desafio]

## Reconhecimento
[O que você notou ao começar? Screenshots, código-fonte, etc.]

## Solução
[Passo a passo detalhado de como você chegou à flag]

### Passo 1: [Título]
[Descrição + comandos/código usados]

### Passo 2: [Título]
[...]

## Flag
```
ctf{a_flag_aqui}
```

## Ferramentas Utilizadas
- Burp Suite
- SQLMap

## Lições Aprendidas
[O que você aprendeu com este desafio]
```

### Onde Publicar Write-ups
- [Medium](https://medium.com) — fácil de usar, boa visibilidade
- [GitHub Pages](https://pages.github.com) — seu próprio site
- [CTFtime Write-ups](https://ctftime.org/writeups) — específico para CTF
- [dev.to](https://dev.to) — comunidade de desenvolvimento

---

## Primeiros Passos Recomendados

### Semana 1-2: Fundamentos
- [ ] Criar conta no TryHackMe
- [ ] Completar o "Pre-Security" path
- [ ] Jogar os primeiros 10 níveis do Bandit (OverTheWire)

### Semana 3-4: Primeiro CTF
- [ ] Criar conta no PicoCTF
- [ ] Resolver pelo menos 10 desafios de categorias variadas
- [ ] Escrever seu primeiro write-up (mesmo que simples)

### Mês 2+: Evoluir
- [ ] Criar conta no HackTheBox
- [ ] Resolver as primeiras máquinas "Very Easy" ou "Easy"
- [ ] Participar de um CTF ao vivo no CTFtime (qualquer um iniciante)
- [ ] Juntar-se a um time de CTF (Discord, Reddit r/netsec)

---

## Recursos e Ferramentas por Categoria

### General
| Ferramenta | Uso |
|-----------|-----|
| [CyberChef](https://gchq.github.io/CyberChef/) | Encoding, decodificação, análise |
| [dcode.fr](https://www.dcode.fr) | Cifras clássicas |
| Python + CyberChef | 90% dos desafios de crypto e misc |

### Forensics
```bash
volatility3 -f dump.mem windows.info   # Análise de memória
autopsy                                  # Análise de disco
foremost -i imagem.dd -o /tmp/resultado  # Recuperação de arquivos
```

### OSINT
- [Shodan](https://www.shodan.io) — buscador de dispositivos
- [Censys](https://search.censys.io) — alternativa ao Shodan
- [Wayback Machine](https://web.archive.org) — histórico de sites
- [Google Dorks](https://www.exploit-db.com/google-hacking-database) — buscas avançadas
- [GeoGuessr](https://www.geoguessr.com) — praticar geolocalização

---

## Checklist de Progresso CTF

- [ ] Criei contas nas principais plataformas (THM, HTB, PicoCTF)
- [ ] Completei os 15 primeiros níveis do Bandit
- [ ] Resolvi pelo menos 20 desafios no PicoCTF
- [ ] Completei minha primeira máquina no HackTheBox
- [ ] Escrevi pelo menos 3 write-ups
- [ ] Participei de pelo menos 1 CTF ao vivo
- [ ] Tenho uma metodologia clara para cada categoria

---

## Comunidades

- **Discord:** TryHackMe, HackTheBox, CTF Community
- **Reddit:** r/netsec, r/hacking, r/LiveOverflow
- **Twitter/X:** Seguir #CTF, @LiveOverflow, @ippsec
- **Telegram:** Grupos de CTF em português

---

**Módulo anterior:** [07 - Ferramentas](../07-ferramentas/README.md) | **Próximo módulo:** [09 - Certificações](../09-certificacoes/README.md)
