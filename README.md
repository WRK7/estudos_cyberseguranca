# 🔐 Estudos de Cybersegurança e Hacking Ético

> Repositório pessoal de estudos completos em cybersegurança, do zero até certificações avançadas.

---

## Índice

- [Sobre este repositório](#sobre-este-repositório)
- [Roadmap Visual](#roadmap-visual)
- [Timeline Sugerida](#timeline-sugerida)
- [Estrutura de Módulos](#estrutura-de-módulos)
- [Plataformas de Prática](#plataformas-de-prática)
- [Cursos Recomendados](#cursos-recomendados)
- [Livros Essenciais](#livros-essenciais)
- [Canais e Podcasts](#canais-e-podcasts)
- [Montagem do Laboratório](#montagem-do-laboratório)
- [Código de Ética](#código-de-ética)

---

## Sobre este Repositório

Este repositório foi criado para organizar e documentar uma jornada completa de aprendizado em **cybersegurança** e **hacking ético**, partindo do zero absoluto até estar preparado para:

- Certificações profissionais (eJPT, Security+, CEH, OSCP)
- Competições CTF (Capture The Flag)
- Bug Bounty e Pentesting profissional
- Entender como ataques reais funcionam para se defender melhor

**Todos os estudos aqui têm fins educacionais e éticos.** Hackear sistemas sem autorização é crime.

---

## Roadmap Visual

```mermaid
flowchart TD
    A["🖥️ FASE 0 - Fundamentos de TI\nLógica, Binário, SO, Internet"] --> B
    B["🐧 FASE 1 - Linux + Redes\nTerminal, TCP/IP, Wireshark"] --> C
    C["🐍 FASE 2 - Programação\nPython, Bash, Scripts de ataque"] --> D
    D["🌐 FASE 3 - Web Hacking\nOWASP Top 10, Burp Suite, SQLi"] --> E
    E["⚙️ FASE 4 - Sistemas\nExploits, Privilege Escalation, AD"] --> F
    F["🏆 FASE 5 - Especialização\nCTFs, Bug Bounty, Certificações"]

    A --> G["📚 Estudo Paralelo\nCriptografia + Ferramentas"]
    G --> D
```

---

## Timeline Sugerida

| Fase | Período | Conteúdo Principal | Horas/Semana |
|------|---------|-------------------|--------------|
| **Fase 0** | Mês 1–2 | Fundamentos de TI, lógica, binário, como a internet funciona | 8–10h |
| **Fase 1** | Mês 2–4 | Linux aprofundado + Redes e protocolos | 10–12h |
| **Fase 2** | Mês 4–6 | Python para hacking + Bash scripting | 10–12h |
| **Fase 3** | Mês 6–9 | Web Hacking + Ferramentas ofensivas | 12–15h |
| **Fase 4** | Mês 9–12 | Sistemas, exploits, Active Directory | 12–15h |
| **Fase 5** | Mês 12+ | CTFs, Bug Bounty, Certificações | Contínuo |

> **Dica:** Estas estimativas consideram dedicação de fim de semana + noites. Adapte ao seu ritmo. O importante é a consistência, não a velocidade.

---

## Estrutura de Módulos

| Módulo | Descrição | Pré-requisito |
|--------|-----------|---------------|
| [00 - Fundamentos](./00-fundamentos/README.md) | Lógica, SO, internet, binário, hexadecimal | Nenhum |
| [01 - Linux](./01-linux/README.md) | Terminal, permissões, shell scripting, Kali Linux | Módulo 00 |
| [02 - Redes](./02-redes/README.md) | Modelo OSI, TCP/IP, DNS, HTTP, Wireshark | Módulo 00 |
| [03 - Programação](./03-programacao/README.md) | Python para hacking, Bash, automação | Módulo 01 |
| [04 - Web Hacking](./04-web-hacking/README.md) | OWASP Top 10, SQLi, XSS, CSRF, Burp Suite | Módulos 02 e 03 |
| [05 - Sistemas](./05-sistemas/README.md) | Exploits, privilege escalation, Active Directory | Módulos 01, 02, 03 |
| [06 - Criptografia](./06-criptografia/README.md) | Hash, cifras, TLS, GPG, esteganografia | Módulo 03 |
| [07 - Ferramentas](./07-ferramentas/README.md) | Nmap, Metasploit, Hydra, John, Gobuster | Módulos 01 a 03 |
| [08 - CTF](./08-ctf/README.md) | Guia de CTFs, plataformas, write-ups | Módulos 01 a 04 |
| [09 - Certificações](./09-certificacoes/README.md) | eJPT, Security+, CEH, OSCP | Todos os módulos |

---

## Plataformas de Prática

### Gratuitas (começar aqui)
| Plataforma | Foco | Nível |
|-----------|------|-------|
| [TryHackMe](https://tryhackme.com) | Aprendizado guiado, CTF-like | Iniciante → Avançado |
| [OverTheWire](https://overthewire.org/wargames/) | Wargames de Linux e exploração | Iniciante → Intermediário |
| [HackTheBox (free tier)](https://www.hackthebox.com) | Máquinas reais para hackear | Intermediário → Avançado |
| [PicoCTF](https://picoctf.org) | CTF voltado para iniciantes | Iniciante |
| [CTFtime](https://ctftime.org) | Calendário de competições CTF | Todos os níveis |
| [VulnHub](https://www.vulnhub.com) | VMs vulneráveis para download | Iniciante → Avançado |
| [DVWA](https://dvwa.co.uk) | App web vulnerável para praticar | Iniciante |
| [PortSwigger Web Academy](https://portswigger.net/web-security) | Web hacking completo e gratuito | Iniciante → Avançado |
| [Root-Me](https://www.root-me.org) | Desafios variados de segurança | Todos os níveis |

### Pagas (opcionais, mas muito recomendadas)
| Plataforma | Foco | Investimento |
|-----------|------|--------------|
| [HackTheBox Pro Labs](https://www.hackthebox.com/hacker/pro-labs) | Labs corporativos realistas | $$ |
| [TCM Security Academy](https://academy.tcm-sec.com) | Cursos práticos de pentest | $$ |
| [INE (eJPT)](https://ine.com) | Certificação eJPT | $$ |
| [Offensive Security (OSCP)](https://www.offsec.com) | A certificação mais respeitada | $$$ |

---

## Cursos Recomendados

### Gratuitos
- **[CS50 Introduction to Computer Science](https://cs50.harvard.edu/x/)** — Harvard, fundamentos sólidos
- **[Cybersecurity Basics - IBM](https://www.coursera.org/learn/intro-cyber-security)** — Coursera, auditável grátis
- **[Google Cybersecurity Certificate](https://grow.google/certificates/cybersecurity/)** — Coursera, muito completo
- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — O melhor curso gratuito de web hacking
- **[TryHackMe Learning Paths](https://tryhackme.com/paths)** — Trilhas guiadas por nível

### Pagos (altamente recomendados)
- **[Practical Ethical Hacking - TCM Security](https://academy.tcm-sec.com/p/practical-ethical-hacking-the-complete-course)** — Melhor custo-benefício para iniciantes
- **[Zero to Mastery: Ethical Hacking](https://zerotomastery.io/courses/learn-ethical-hacking/)** — Completo e bem produzido
- **[Udemy: The Complete Ethical Hacking Bootcamp](https://www.udemy.com/course/complete-ethical-hacking-bootcamp-zero-to-mastery/)** — Excelente quando em promoção

---

## Livros Essenciais

### Iniciante
| Livro | Autor | Nota |
|-------|-------|------|
| *The Web Application Hacker's Handbook* | Stuttard & Pinto | Web hacking clássico |
| *Hacking: The Art of Exploitation* | Jon Erickson | Fundamentos profundos |
| *Penetration Testing* | Georgia Weidman | Prático e completo |

### Intermediário / Avançado
| Livro | Autor | Nota |
|-------|-------|------|
| *The Hacker Playbook 3* | Peter Kim | Pentest moderno |
| *Red Team Development and Operations* | Joe Vest | Operações red team |
| *Violent Python* | TJ O'Connor | Python para hacking |
| *Black Hat Python* | Justin Seitz | Python avançado para segurança |

### Gratuitos Online
- **[The Linux Command Line](https://linuxcommand.org/tlcl.php)** — Livro gratuito, fundamental
- **[Kali Linux Revealed](https://kali.training/downloads/Kali-Linux-Revealed-1st-edition.pdf)** — PDF oficial e gratuito

---

## Canais e Podcasts

### YouTube (PT-BR)
| Canal | Conteúdo |
|-------|----------|
| [Hacking na Web](https://www.youtube.com/@HackingnawEB) | Web hacking, CTF, dicas |
| [Papo Binário](https://www.youtube.com/@PapoBinário) | Segurança em geral, muito didático |
| [Desec Security](https://www.youtube.com/@DesecSecurity) | Pentest e segurança ofensiva |
| [Jhonatan Garcia](https://www.youtube.com/@JhonatanGarcia) | Hacking ético para iniciantes |

### YouTube (EN)
| Canal | Conteúdo |
|-------|----------|
| [IppSec](https://www.youtube.com/@ippsec) | Write-ups de HackTheBox (referência absoluta) |
| [TCM Security](https://www.youtube.com/@TCMSecurityAcademy) | Tutoriais completos de pentest |
| [John Hammond](https://www.youtube.com/@_JohnHammond) | CTF, malware, hacking |
| [LiveOverflow](https://www.youtube.com/@LiveOverflow) | Baixo nível, exploits, CTF |
| [David Bombal](https://www.youtube.com/@davidbombal) | Redes, Python, hacking ético |
| [NetworkChuck](https://www.youtube.com/@NetworkChuck) | Redes e Linux de forma dinâmica |

### Podcasts
- **Darknet Diaries** — Histórias reais de hacking e crimes digitais
- **Segurança Legal** (PT-BR) — Segurança da informação no contexto brasileiro
- **Risky Business** — Notícias e análises de cybersegurança

---

## Montagem do Laboratório

Um laboratório virtual permite praticar com segurança, sem risco de problemas legais.

### Passo a Passo

#### 1. Instalar um Hypervisor (escolha um)
- **[VirtualBox](https://www.virtualbox.org/wiki/Downloads)** — Gratuito, funciona bem para iniciantes
- **[VMware Workstation Player](https://www.vmware.com/products/workstation-player.html)** — Gratuito para uso pessoal, mais performático

#### 2. Baixar e Instalar o Kali Linux
```
https://www.kali.org/get-kali/#kali-virtual-machines
```
> Baixe a versão "Pre-built VM" para importar diretamente no VirtualBox/VMware.
> Login padrão: `kali` / `kali`

#### 3. Criar uma Rede Isolada
No VirtualBox: **Arquivo → Preferências → Redes → Host-Only Networks → Criar**

Isso garante que suas VMs se comuniquem entre si, mas fiquem isoladas da internet real.

#### 4. Máquinas-Alvo para Praticar
| VM | Download | Nível |
|----|----------|-------|
| Metasploitable 2 | [VulnHub](https://www.vulnhub.com/entry/metasploitable-2,29/) | Iniciante |
| DVWA | [GitHub](https://github.com/digininja/DVWA) | Iniciante |
| VMs do TryHackMe | Via navegador (sem download) | Todos |
| VMs do VulnHub | [vulnhub.com](https://www.vulnhub.com) | Variado |

#### 5. Configuração Mínima Recomendada do PC
| Componente | Mínimo | Recomendado |
|-----------|--------|-------------|
| RAM | 8 GB | 16 GB |
| Armazenamento | 60 GB livres | 100+ GB |
| CPU | Dual-core com virtualização | Quad-core |

> **Dica:** Ative a virtualização (VT-x/AMD-V) na BIOS do seu computador se as VMs não iniciarem.

---

## Código de Ética

> **"Com grandes poderes vêm grandes responsabilidades."**

Ao estudar hacking ético, você deve:

- ✅ **Só hackear sistemas com permissão explícita** (seus próprios, laboratórios, plataformas de prática)
- ✅ **Reportar vulnerabilidades encontradas** para os responsáveis (responsible disclosure)
- ✅ **Usar o conhecimento para defender, proteger e educar**
- ❌ **NUNCA acessar sistemas de terceiros sem autorização** — isso é crime (Lei 12.737/2012 no Brasil)
- ❌ **NUNCA usar ferramentas ofensivas em redes públicas ou corporativas sem autorização**

### Leis Relevantes (Brasil)
- **Lei 12.737/2012** (Lei Carolina Dieckmann) — Criminaliza invasão de dispositivos
- **Lei 9.609/1998** — Propriedade intelectual de software
- **LGPD (Lei 13.709/2018)** — Proteção de dados pessoais

---

## Progresso Geral

- [ ] Fase 0 — Fundamentos concluída
- [ ] Fase 1 — Linux + Redes concluída
- [ ] Fase 2 — Programação concluída
- [ ] Fase 3 — Web Hacking concluída
- [ ] Fase 4 — Sistemas concluída
- [ ] Primeiro CTF completado
- [ ] Primeira certificação obtida
- [ ] Primeiro bug bounty reportado

---

*Última atualização: Março de 2026 — Em constante evolução.*
