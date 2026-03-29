# Módulo 09 — Certificações

> Certificações validam seu conhecimento perante o mercado de trabalho e abrem portas para cargos bem remunerados na área de cybersegurança.

---

## Objetivo do Módulo

Ao final deste módulo, você terá:

- Um mapa claro das certificações mais valorizadas no mercado
- Um roteiro de estudos detalhado para cada certificação
- Dicas práticas de como se preparar e passar nas provas
- Entendido a ordem ideal de certificações para sua jornada

---

## O Mercado de Cybersegurança

Antes de escolher uma certificação, entenda o mercado:

- **Demanda:** A área tem déficit de profissionais no Brasil e no mundo
- **Salários:** Variam de R$5.000 a R$30.000+ dependendo da especialidade e certificação
- **Vagas:** SOC Analyst, Pentester, Red Team, Blue Team, GRC, Cloud Security
- **Idioma:** Inglês é essencial — a maioria das certificações são em inglês

---

## Mapa de Certificações

```
INICIANTE
│
├── CompTIA A+         → Fundamentos de TI (não é de segurança, mas ajuda)
├── CompTIA Network+   → Fundamentos de redes
├── CompTIA Security+  → Certificação de segurança mais popular do mundo
├── eJPT (INE)         → Primeira certificação prática de pentest
│
INTERMEDIÁRIO
│
├── CEH (EC-Council)   → Certified Ethical Hacker — mais teórica
├── CompTIA PenTest+   → Pentest intermediário
├── PNPT (TCM)         → Prático e acessível financeiramente
├── eWPT (INE)         → Web Application Penetration Tester
│
AVANÇADO
│
├── OSCP (OffSec)      → O padrão ouro do pentest — extremamente prático
├── OSEP (OffSec)      → Red Team e evasão
├── OSED (OffSec)      → Exploit Development
├── CRTO (ZeroPoint)   → Red Team Operator
├── GXPN (GIAC)        → Avançadíssimo, muito caro
```

---

## Certificação 1: eJPT — eLearnSecurity Junior Penetration Tester

**A melhor primeira certificação prática de pentest para iniciantes.**

### Informações
| Item | Detalhe |
|------|---------|
| **Emissora** | INE (antigo eLearnSecurity) |
| **Nível** | Iniciante |
| **Formato** | Prova prática (21 questões em lab real, 48h) |
| **Custo** | ~$200 USD |
| **Validade** | 3 anos |
| **Inglês** | Necessário para leitura |

### O que Cobre
- Reconhecimento e enumeração
- Varredura com Nmap
- Exploração com Metasploit
- Web hacking básico (SQLi, XSS, brute force)
- Pivoting simples
- Report básico

### Roteiro de Estudos
```
1. Concluir os Módulos 01 a 07 deste repositório
2. Fazer o curso gratuito no INE:
   https://ine.com/learning/certifications/internal/elearnsecurity-junior-penetration-tester-cert
3. Praticar no TryHackMe (Paths: Jr Penetration Tester)
4. Resolver máquinas no HackTheBox (Very Easy e Easy)
5. Fazer o exame quando se sentir confortável com:
   - Nmap e enumeração básica
   - Exploração com Metasploit
   - SQLi manual
   - Pivoting básico
```

### Dicas do Exame
- Anote **tudo** que encontrar — o lab é persistente por 48h
- Faça o scan completo com Nmap antes de começar a explorar
- Leia cada questão com atenção antes de responder
- Não precisa comprometer TUDO — algumas questões são de múltipla escolha
- Se travar, passe para outra questão e volte

---

## Certificação 2: CompTIA Security+

**A certificação de segurança mais reconhecida globalmente. Exigida por muitas empresas e pelo governo americano (DoD).**

### Informações
| Item | Detalhe |
|------|---------|
| **Emissora** | CompTIA |
| **Nível** | Iniciante-Intermediário |
| **Formato** | 90 questões (múltipla escolha + PBQ), 90 minutos |
| **Custo** | ~$392 USD |
| **Validade** | 3 anos (renovável com CEUs) |
| **Inglês** | Sim (também disponível em outros idiomas) |

### Domínios Cobertos (Versão SY0-701)
| Domínio | Peso |
|---------|------|
| General Security Concepts | 12% |
| Threats, Vulnerabilities, and Mitigations | 22% |
| Security Architecture | 18% |
| Security Operations | 28% |
| Security Program Management and Oversight | 20% |

### Roteiro de Estudos
```
Estimativa: 2-3 meses de preparação

Recursos Gratuitos:
1. Professor Messer's Security+ Course (YouTube — melhor recurso gratuito)
   https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/
2. TryHackMe: CompTIA Security+ path
3. Flashcards no Anki (procurar "Security+ SY0-701")

Recursos Pagos (Opcionais):
- Livro: "CompTIA Security+ Get Certified Get Ahead" — Darril Gibson
- Professor Messer Practice Exams ($)
- Jason Dion Practice Tests (Udemy)

Prática:
- Fazer 500+ questões práticas antes do exame
- Focar nos domínios com maior peso
- PBQs (Performance-Based Questions) — praticar configurações práticas
```

### Dicas do Exame
- Leia a pergunta inteira antes de ver as opções
- Em questões com "BEST" ou "MOST appropriate" — pense na solução mais completa
- Elimine as obviamente erradas e escolha entre as restantes
- Gerencie o tempo: não gaste mais de 1 minuto por questão
- PBQs costumam ter crédito parcial — não deixe em branco

---

## Certificação 3: CEH — Certified Ethical Hacker

**Muito reconhecida em empresas corporativas e pelo governo. Mais teórica que as outras, mas tem grande peso no currículo.**

### Informações
| Item | Detalhe |
|------|---------|
| **Emissora** | EC-Council |
| **Nível** | Intermediário |
| **Formato** | 125 questões de múltipla escolha, 4 horas |
| **Custo** | ~$1.199 USD (inclui material) |
| **Pré-requisito** | 2 anos de experiência em TI (ou fazer curso oficial) |
| **Validade** | 3 anos |

### Domínios Cobertos (CEH v13)
- Fundamentos de Ethical Hacking
- Reconhecimento e Footprinting
- Scanning de Redes
- Enumeração
- Análise de Vulnerabilidades
- System Hacking
- Malware Threats
- Sniffing, Engenharia Social, DoS
- Session Hijacking
- Evadindo IDS/Firewalls
- Hacking de Web Servers e Aplicações
- SQL Injection
- Hacking de Redes Wireless
- Hacking de Plataformas Mobile
- IoT e OT Hacking
- Cloud Computing
- Criptografia

### Roteiro de Estudos
```
Estimativa: 3-4 meses

1. Concluir todos os módulos deste repositório
2. Material oficial do CEH (incluso na inscrição)
3. Praticar no iLabs (labs oficiais EC-Council)
4. Livro: "CEH v12 All-in-One" — Matt Walker
5. Simulados: EC-Council official practice exams
```

---

## Certificação 4: PNPT — Practical Network Penetration Tester

**Certificação prática da TCM Security — melhor custo-benefício do mercado. Muito respeitada na comunidade.**

### Informações
| Item | Detalhe |
|------|---------|
| **Emissora** | TCM Security |
| **Nível** | Intermediário |
| **Formato** | Exame prático de 5 dias + relatório de 2 dias |
| **Custo** | ~$399 USD (inclui re-tentativas ilimitadas) |
| **Validade** | Sem expiração |
| **Pré-requisito** | Nenhum formal |

### O que Cobre
- Reconhecimento externo e interno
- Escalação de privilégios Linux e Windows
- Active Directory attacks
- Pivoting e tunneling
- Escrita de relatório profissional de pentest

### Roteiro de Estudos
```
1. Curso: "Practical Ethical Hacking" — TCM Security Academy ($30)
   https://academy.tcm-sec.com/p/practical-ethical-hacking-the-complete-course
2. Curso: "Linux Privilege Escalation for Beginners" — TCM
3. Curso: "Windows Privilege Escalation for Beginners" — TCM
4. Praticar máquinas no THM e HTB
5. Montar um lab de Active Directory e praticar os ataques
```

---

## Certificação 5: OSCP — Offensive Security Certified Professional

**O padrão ouro do mercado de pentest. Extremamente prático e difícil. Meta de médio-longo prazo.**

### Informações
| Item | Detalhe |
|------|---------|
| **Emissora** | Offensive Security (OffSec) |
| **Nível** | Avançado |
| **Formato** | Exame prático de 24h + relatório de 24h |
| **Custo** | ~$1.499 USD (inclui 90 dias de lab) |
| **Validade** | Sem expiração |
| **Pré-requisito** | Experiência sólida em pentest |

### O Exame
```
Você recebe uma rede com múltiplas máquinas.
Objetivo: comprometer máquinas e coletar flags (proof.txt).
Pontuação mínima para passar: 70/100 pontos.

Máquinas independentes: 60 pontos total
Active Directory set:    40 pontos total
Buffer Overflow:         (removido do OSCP+ em 2023)
```

### Quando Fazer o OSCP
- Depois de ter resolvido 50+ máquinas no HackTheBox
- Depois de ter feito eJPT ou PNPT
- Quando se sentir confortável com escalação de privilégios Linux e Windows
- Quando conhecer Active Directory attacks bem

### Roteiro de Estudos
```
Fase 1 (6-12 meses antes): Bases Sólidas
└── Completar todos os módulos deste repositório
└── TryHackMe: Jr Pentration Tester path completo
└── HackTheBox: 30+ máquinas Easy/Medium

Fase 2 (3-6 meses antes): Preparação Intensa
└── TCM Security: Practical Ethical Hacking + AD courses
└── HackTheBox: 20+ máquinas Medium/Hard
└── Praticar Buffer Overflow (ainda aparece em labs)
└── OSCP-like machines list (TJNull's list)
   https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8

Fase 3 (1-2 meses antes): Labs OffSec
└── Comprar acesso + 90 dias de lab
└── Completar o PEN-200 (material oficial)
└── Comprometer todas as máquinas dos labs
└── Fazer o challenge labs (OSCP-A, B, C)

Fase 4: Exame
└── Dormir bem antes
└── Documentar TUDO durante o exame
└── Escrever relatório profissional
```

### TJNull's OSCP Practice List
Praticar estas máquinas do HackTheBox e VulnHub é considerado a melhor preparação:

```
HackTheBox (Linux Easy): Lame, Legacy, Devel, Optimum, Bastard, Granny, Grandpa
HackTheBox (Windows Easy): Blue, Jerry, Nibbles, Beep, Shocker
HackTheBox (Medium): Cronos, Nineveh, Popcorn, Haircut, Sneaky
VulnHub: Kioptrix series, Mr-Robot, Vulnix
```

---

## Roadmap de Certificações Recomendado

Para iniciante total seguindo este repositório:

```
Mês 6-9:   eJPT        → Primeira prova prática
Mês 9-12:  Security+   → Reconhecimento global
Mês 12-18: PNPT        → Prática avançada, relatório real
Mês 18-24: OSCP        → O objetivo final
```

> **Importante:** Não corra para as certificações. Uma base sólida de prática vale mais que um certificado sem habilidade real. O mercado valoriza quem SABE FAZER, não apenas quem tem papel.

---

## Preparação para o Mercado de Trabalho

### Portfólio
```
✅ GitHub com projetos e scripts de pentest
✅ Blog/Medium com write-ups de CTF
✅ LinkedIn atualizado com certificações e projetos
✅ Certificações relevantes
```

### Cargos de Entrada
| Cargo | Salário Médio BR | Requisitos |
|-------|-----------------|-----------|
| SOC Analyst L1 | R$3.000-5.000 | Security+, conhecimento de SIEM |
| Jr. Pentester | R$5.000-8.000 | eJPT/PNPT, labs práticos |
| Analista de Segurança | R$5.000-9.000 | Security+, experiência TI |
| Bug Bounty Hunter | Variável | Web hacking, reporte |

### Bug Bounty — Alternativa às Certificações
Bug bounty é encontrar vulnerabilidades em programas de empresas e receber recompensas.

```
Plataformas:
- HackerOne: https://hackerone.com
- Bugcrowd: https://bugcrowd.com
- Intigriti: https://intigriti.com
- Cobalt: https://cobalt.io

Como começar:
1. Domine web hacking (Módulo 04 + PortSwigger Academy)
2. Comece com programas de baixa concorrência e escopo amplo
3. Leia reportes públicos para entender o que é aceito
4. Documente tudo profissionalmente
```

---

## Checklist de Progresso

- [ ] Entendo o mapa de certificações e escolhi minha ordem
- [ ] Estou preparando ativamente para a eJPT ou Security+
- [ ] Tenho um plano de estudos com timeline definida
- [ ] Conheço as diferenças entre certificações teóricas e práticas
- [ ] Tenho um portfólio sendo construído (GitHub + write-ups)

---

## Recursos

| Recurso | Tipo | Link |
|--------|------|------|
| Professor Messer Security+ | YouTube gratuito | [professormesser.com](https://www.professormesser.com) |
| INE Free Starter Pass | Curso gratuito (eJPT) | [ine.com](https://ine.com) |
| TCM Security Academy | Cursos práticos | [academy.tcm-sec.com](https://academy.tcm-sec.com) |
| TJNull OSCP Machine List | Lista de prática | [GitHub Gist](https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8) |
| HackerOne Hacktivity | Write-ups de bug bounty | [hackerone.com/hacktivity](https://hackerone.com/hacktivity) |
| r/oscp | Comunidade Reddit | [reddit.com/r/oscp](https://www.reddit.com/r/oscp/) |
| OffSec PEN-200 | Curso oficial OSCP | [offsec.com](https://www.offsec.com/courses/pen-200/) |

---

**Módulo anterior:** [08 - CTF](../08-ctf/README.md) | [Voltar ao início](../README.md)
