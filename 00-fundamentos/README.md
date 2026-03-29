# Módulo 00 — Fundamentos de TI

> Pré-requisito para todos os outros módulos. Aqui você constrói a base que vai sustentar todo o seu aprendizado em cybersegurança.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Entender como computadores representam e processam dados (binário, hexadecimal)
- Conhecer os sistemas operacionais e como eles funcionam internamente
- Explicar como a internet funciona (do cabo até o navegador)
- Usar a lógica computacional para resolver problemas simples

---

## Conteúdos

### 1. Sistemas de Numeração

Computadores falam em binário. Hackers falam em hexadecimal. Você precisa dominar os dois.

#### Binário (Base 2)
- Apenas dois dígitos: `0` e `1`
- Cada dígito é um **bit**
- 8 bits = 1 **byte**

| Decimal | Binário | Hexadecimal |
|---------|---------|-------------|
| 0 | 0000 | 0x0 |
| 1 | 0001 | 0x1 |
| 5 | 0101 | 0x5 |
| 10 | 1010 | 0xA |
| 15 | 1111 | 0xF |
| 255 | 11111111 | 0xFF |

#### Conversões importantes
```
Decimal → Binário: divida por 2, anote os restos de baixo para cima
Decimal → Hex: divida por 16, use A-F para 10-15
Hex → Binário: cada dígito hex = 4 bits
```

**Exemplo:**
```
42 decimal → 101010 binário → 2A hexadecimal
```

#### Recursos
- [Conversor Online](https://www.rapidtables.com/convert/number/) — Para treinar conversões
- [Video: Binário explicado do zero](https://www.youtube.com/watch?v=LpuPe81bc2w) — Papo Binário

---

### 2. Como os Computadores Funcionam

#### Componentes Essenciais
| Componente | Função no contexto de segurança |
|-----------|--------------------------------|
| **CPU** | Executa instruções — alvo de exploits de baixo nível |
| **RAM** | Armazena dados temporários — onde vivem senhas e chaves em memória |
| **Armazenamento (SSD/HD)** | Persiste dados — onde ficam arquivos, senhas salvas, logs |
| **Placa de Rede (NIC)** | Comunicação — ponto de entrada de ataques de rede |
| **BIOS/UEFI** | Inicialização do sistema — alvo de bootkits |

#### Registradores e Memória (Noção Básica)
- A CPU possui registradores internos: `EAX`, `EBX`, `ESP`, `EIP` (em 32-bit)
- O `EIP/RIP` aponta para a próxima instrução a executar — é o alvo do clássico **buffer overflow**

#### Recursos
- [How Computers Work - Khan Academy](https://www.khanacademy.org/computing/computer-science/how-computers-work2) — Gratuito
- [Computerphile no YouTube](https://www.youtube.com/@Computerphile) — Canal excelente sobre fundamentos

---

### 3. Sistemas Operacionais

#### O que é um Sistema Operacional?
É o software que gerencia o hardware e fornece serviços aos programas. É a camada entre você e o computador.

#### Componentes Relevantes para Segurança
| Componente | Relevância |
|-----------|-----------|
| **Kernel** | Núcleo do SO — exploits de kernel = controle total |
| **Processo** | Programa em execução — injeção de processos é técnica de ataque |
| **Usuário / Permissões** | Controle de acesso — escalonamento de privilégios é objetivo do atacante |
| **Filesystem** | Organização de arquivos — onde buscar credenciais e configurações |
| **Registro (Windows)** | Configurações do sistema — persistência de malware |
| **Chamadas de Sistema** | Interface programa ↔ kernel — explorada em ataques avançados |

#### Sistemas que você vai usar
- **Kali Linux** — Sua estação de trabalho para hacking
- **Ubuntu/Debian** — Alvo comum em servidores
- **Windows 10/11** — Alvo em ambientes corporativos
- **Windows Server** — Alvo com Active Directory

#### Recursos
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — Livro gratuito e excelente
- [CS50 Week 4 e 5](https://cs50.harvard.edu/x/) — Memória e estruturas

---

### 4. Como a Internet Funciona

Entender isso é fundamental para qualquer tipo de hacking de rede ou web.

#### O Caminho de uma Requisição

```
Você digita "google.com" no navegador
         ↓
[1] DNS Resolver — transforma "google.com" em "142.250.X.X"
         ↓
[2] TCP Handshake — seu computador e o servidor "combinam" a conexão
         ↓
[3] TLS Handshake — negocia criptografia (HTTPS)
         ↓
[4] Requisição HTTP GET /
         ↓
[5] Servidor responde com HTML/CSS/JS
         ↓
[6] Navegador renderiza a página
```

#### Conceitos-Chave
| Conceito | O que é | Por que importa para segurança |
|---------|---------|-------------------------------|
| **IP** | Endereço de um dispositivo na rede | Identificação e rastreamento |
| **Porta** | Canal específico de comunicação | Varredura de portas (Nmap) |
| **DNS** | "Catálogo telefônico" da internet | DNS Spoofing, envenenamento de cache |
| **HTTP/HTTPS** | Protocolo de transferência web | Base de todo web hacking |
| **TCP vs UDP** | Protocolos de transporte | Diferença crítica para exploits de rede |

#### Recursos
- [Como a Internet Funciona - Mozilla](https://developer.mozilla.org/pt-BR/docs/Learn/Common_questions/Web_mechanics/How_does_the_Internet_work)
- [DNS explicado - Cloudflare](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Série: How the Internet Works - CS50](https://www.youtube.com/watch?v=AEaKrq3SpW8)

---

### 5. Linha de Comando — Primeiros Passos

Antes de ir a fundo no Linux (Módulo 01), você precisa se familiarizar com o conceito.

#### Por que a Linha de Comando?
- Ferramentas de hacking rodam no terminal
- Servidores raramente têm interface gráfica
- Automação e scripting são feitos via CLI

#### Comandos Básicos para Conhecer Agora
```bash
# Navegação
pwd           # mostra onde você está
ls            # lista arquivos
cd pasta      # entra em uma pasta
cd ..         # volta uma pasta

# Arquivos
cat arquivo.txt     # mostra conteúdo
cp origem destino   # copia arquivo
mv origem destino   # move/renomeia
rm arquivo          # apaga arquivo

# Sistema
whoami        # seu usuário atual
ps aux        # lista processos
```

---

## Exercícios Práticos

- [ ] **Exercício 1:** Converta os números 42, 255, 128 e 16 para binário e hexadecimal (sem calculadora primeiro, depois confira online)
- [ ] **Exercício 2:** No Windows ou Linux, abra o terminal e navegue até 3 pastas diferentes usando apenas comandos
- [ ] **Exercício 3:** Acesse [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) e complete os 5 primeiros níveis
- [ ] **Exercício 4:** Use o [Wireshark](https://www.wireshark.org) para capturar pacotes na sua rede por 1 minuto e identifique qual protocolo aparece mais
- [ ] **Exercício 5:** Leia sobre o que acontece quando você digita uma URL no navegador e explique com suas próprias palavras

---

## Checklist de Progresso

- [ ] Entendo e sei converter entre decimal, binário e hexadecimal
- [ ] Sei o que são bits e bytes e como representam dados
- [ ] Conheço os componentes de um computador e seu papel em segurança
- [ ] Entendo o que é kernel, processo e permissão de usuário
- [ ] Sei descrever o caminho de uma requisição HTTP do início ao fim
- [ ] Conheço a diferença entre TCP e UDP
- [ ] Sei usar comandos básicos do terminal
- [ ] Completei os 5 primeiros níveis do OverTheWire Bandit

---

## Recursos Extras

- [Cisco Networking Basics](https://skillsforall.com/course/networking-basics) — Gratuito, certificado
- [Professor Messer's CompTIA A+](https://www.professormesser.com/free-a-plus-training/220-1101/220-1101-video/220-1101-training-course/) — Gratuito, fundamentos de hardware e SO
- [Explainshell](https://explainshell.com) — Cole qualquer comando e veja o que cada parte faz

---

**Próximo módulo:** [01 - Linux](../01-linux/README.md)
