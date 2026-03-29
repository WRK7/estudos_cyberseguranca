# Módulo 01 — Linux

> O Linux é o sistema operacional do hacker. Aprender Linux não é opcional — é o passo mais importante depois dos fundamentos.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Navegar e manipular o sistema de arquivos Linux com confiança
- Entender e gerenciar permissões de arquivos e usuários
- Escrever scripts Bash para automação de tarefas
- Usar o Kali Linux como sua plataforma principal de hacking
- Compreender como o Linux é explorado durante um pentest

---

## Por que Linux?

- Mais de 90% dos servidores web rodam Linux
- Todas as principais ferramentas de hacking rodam nativamente em Linux
- O Kali Linux (distro de pentest) é baseado em Debian
- Entender Linux = entender onde vivem as configurações, senhas e logs em sistemas-alvo

---

## Conteúdos

### 1. Instalação e Configuração

#### Opção A: Kali Linux em VM (Recomendado para Iniciantes)
1. Baixe o VirtualBox: [virtualbox.org](https://www.virtualbox.org)
2. Baixe o Kali VM: [kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines)
3. Importe no VirtualBox: **Arquivo → Importar Appliance**
4. Login: `kali` / `kali`

#### Opção B: WSL2 no Windows (Prática Rápida)
```powershell
# No PowerShell como administrador:
wsl --install -d kali-linux
```

#### Opção C: Dual Boot
Instale o Kali ao lado do Windows — mais performático, requer mais cuidado.

---

### 2. Sistema de Arquivos Linux

#### Estrutura de Diretórios
```
/                   ← Raiz (root de tudo)
├── /bin            ← Comandos essenciais (ls, cp, mv)
├── /etc            ← Arquivos de configuração do sistema ← IMPORTANTE para pentest
├── /home           ← Diretórios dos usuários (/home/joao)
├── /root           ← Diretório home do superusuário
├── /tmp            ← Arquivos temporários (frequentemente writable — útil em exploits)
├── /var            ← Logs e dados variáveis (/var/log/)
├── /usr            ← Programas instalados pelo usuário
├── /opt            ← Software de terceiros
└── /proc           ← Sistema de arquivos virtual — informações do kernel em tempo real
```

#### Arquivos Críticos para Pentest
| Arquivo | Conteúdo |
|--------|---------|
| `/etc/passwd` | Lista de usuários do sistema |
| `/etc/shadow` | Hashes de senhas (requer root para ler) |
| `/etc/sudoers` | Quem pode executar o quê como root |
| `/etc/hosts` | Mapeamento local de nomes → IPs |
| `/var/log/auth.log` | Tentativas de login |
| `~/.bash_history` | Histórico de comandos do usuário |
| `~/.ssh/id_rsa` | Chave privada SSH — ouro em um pentest |

---

### 3. Comandos Essenciais

#### Navegação
```bash
pwd                     # Diretório atual
ls -la                  # Lista arquivos com detalhes e ocultos
ls -lah                 # Com tamanhos legíveis
cd /etc                 # Vai para /etc
cd ~                    # Vai para o home
cd -                    # Volta para o diretório anterior
```

#### Manipulação de Arquivos
```bash
touch arquivo.txt       # Cria arquivo vazio
mkdir pasta             # Cria diretório
cp arquivo destino      # Copia
mv arquivo destino      # Move ou renomeia
rm arquivo              # Apaga (sem confirmação!)
rm -rf pasta/           # Apaga pasta inteira (cuidado!)
cat arquivo.txt         # Mostra conteúdo
less arquivo.txt        # Mostra com rolagem (q para sair)
head -n 10 arquivo      # Primeiras 10 linhas
tail -f /var/log/syslog # Últimas linhas em tempo real
```

#### Busca de Arquivos (Crucial em Pentests)
```bash
find / -name "senha.txt" 2>/dev/null    # Busca por nome
find / -perm -4000 2>/dev/null          # Busca arquivos com SUID (escalação de privilégio!)
find /home -name "*.key" 2>/dev/null    # Busca chaves privadas
grep -r "password" /etc/ 2>/dev/null    # Busca a palavra "password" nos arquivos
which nmap                              # Onde está o executável
locate passwd                           # Busca rápida (precisa do updatedb)
```

#### Rede
```bash
ip a                    # Endereços IP das interfaces
ip route                # Tabela de rotas
ss -tulnp               # Portas abertas e processos
netstat -tulnp          # Alternativa ao ss
ping 8.8.8.8            # Testa conectividade
curl https://example.com # Faz requisição HTTP
wget https://url/arquivo # Baixa arquivo
```

#### Processos
```bash
ps aux                  # Lista todos os processos
ps aux | grep apache    # Filtra processos
top                     # Monitor em tempo real
kill 1234               # Mata processo pelo PID
kill -9 1234            # Força a morte do processo
```

#### Usuários e Grupos
```bash
whoami                  # Usuário atual
id                      # UID, GID e grupos
who                     # Quem está logado
last                    # Últimos logins
su - joao               # Muda para o usuário joao
sudo comando            # Executa como root
sudo -l                 # Lista o que VOCÊ pode executar como root ← importante em CTF
adduser joao            # Cria novo usuário
passwd joao             # Define/muda senha
```

---

### 4. Permissões de Arquivos

```
-rwxr-xr-- 1 joao staff 1234 jan 1 /home/joao/script.sh
 │││└──┘└─┘
 │││  │   └── Outros (r-- = leitura apenas)
 │││  └─────── Grupo (r-x = leitura e execução)
 ││└────────── Dono (rwx = leitura, escrita e execução)
 │└─────────── Tipo (- = arquivo, d = diretório, l = link)
```

#### Octal (usado com chmod)
| Octal | Binário | Permissões |
|-------|---------|-----------|
| 7 | 111 | rwx |
| 6 | 110 | rw- |
| 5 | 101 | r-x |
| 4 | 100 | r-- |
| 0 | 000 | --- |

```bash
chmod 755 script.sh     # rwxr-xr-x
chmod +x script.sh      # Adiciona execução para todos
chmod 600 id_rsa        # Chave SSH (só dono lê/escreve)
chown joao:staff arq    # Muda dono e grupo
```

#### SUID, SGID e Sticky Bit (Relevante para Escalação)
```bash
# SUID (Set User ID) — executa como o dono do arquivo, não como quem chamou
chmod u+s /usr/bin/programa
# Se um binário SUID for do root, pode ser explorado para escalar privilégios!

# Encontrar todos SUID no sistema:
find / -perm -4000 -type f 2>/dev/null
```

---

### 5. Shell Scripting Bash

Scripts Bash automatizam tarefas repetitivas e são usados em payloads e exploits.

#### Estrutura Básica
```bash
#!/bin/bash
# Isso é um comentário

echo "Olá, hacker!"

# Variáveis
nome="Kali"
echo "Bem-vindo ao $nome"

# Lendo input
read -p "Digite seu IP alvo: " ip_alvo
echo "Varrendo $ip_alvo..."
```

#### Condicionais
```bash
if [ $USER == "root" ]; then
    echo "Você é root!"
else
    echo "Você é $USER"
fi
```

#### Loops
```bash
# For loop — iterar sobre uma lista
for ip in 192.168.1.{1..254}; do
    ping -c 1 -W 1 $ip > /dev/null && echo "$ip está ativo"
done

# While loop
contador=0
while [ $contador -lt 10 ]; do
    echo "Tentativa $contador"
    ((contador++))
done
```

#### Script Útil: Varredura de Hosts Ativos
```bash
#!/bin/bash
# Uso: ./ping_sweep.sh 192.168.1

rede=$1

for host in $(seq 1 254); do
    ping -c 1 -W 1 ${rede}.${host} > /dev/null 2>&1 && \
    echo "[+] ${rede}.${host} está ativo"
done
```

#### Redirecionamento e Pipes
```bash
comando > arquivo.txt       # Salva saída (sobrescreve)
comando >> arquivo.txt      # Salva saída (adiciona)
comando 2>/dev/null         # Joga erros fora
comando1 | comando2         # Passa saída de um para outro

# Exemplo prático:
cat /etc/passwd | cut -d: -f1 | sort    # Lista nomes de usuários
```

---

### 6. Gerenciamento de Pacotes (Kali/Debian)

```bash
apt update                  # Atualiza lista de pacotes
apt upgrade                 # Atualiza pacotes instalados
apt install nmap            # Instala o nmap
apt remove nmap             # Remove o nmap
apt search ferramenta       # Busca pacote
dpkg -l | grep nmap         # Verifica se está instalado
```

---

### 7. SSH — Acesso Remoto

```bash
# Conectar em um servidor
ssh usuario@192.168.1.10

# Conectar com chave privada
ssh -i chave.pem usuario@servidor

# Copiar arquivos via SCP
scp arquivo.txt usuario@servidor:/tmp/
scp usuario@servidor:/etc/passwd .

# Gerar par de chaves
ssh-keygen -t rsa -b 4096
```

---

## Exercícios Práticos

- [ ] **Exercício 1:** Complete os níveis 0-15 do [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) — usa apenas Linux no terminal
- [ ] **Exercício 2:** Liste todos os arquivos SUID no Kali Linux e pesquise o que cada um faz
- [ ] **Exercício 3:** Crie um script Bash que receba um IP e mostre: hostname, portas abertas (com ping e nc), e usuário atual
- [ ] **Exercício 4:** Pratique o módulo **"Linux Fundamentals"** no [TryHackMe](https://tryhackme.com/room/linuxfundamentals1) (3 partes)
- [ ] **Exercício 5:** Encontre e leia os arquivos `/etc/passwd` e `/etc/hosts` do seu Kali. Entenda cada campo.

---

## Checklist de Progresso

- [ ] Tenho o Kali Linux instalado e funcionando
- [ ] Navego pelo sistema de arquivos sem precisar de interface gráfica
- [ ] Entendo o sistema de permissões (rwx, octal, SUID)
- [ ] Sei buscar arquivos sensíveis com `find` e `grep`
- [ ] Escrevo scripts Bash com variáveis, condicionais e loops
- [ ] Completo os 15+ primeiros níveis do OverTheWire Bandit
- [ ] Sei me conectar via SSH e transferir arquivos com SCP
- [ ] Entendo o conteúdo de `/etc/passwd` e `/etc/shadow`

---

## Recursos

| Recurso | Tipo | Link |
|--------|------|------|
| OverTheWire: Bandit | Prática | [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/) |
| TryHackMe: Linux Fundamentals | Curso guiado | [tryhackme.com](https://tryhackme.com/room/linuxfundamentals1) |
| The Linux Command Line (Livro) | Livro gratuito | [linuxcommand.org/tlcl.php](https://linuxcommand.org/tlcl.php) |
| Kali Linux Revealed | PDF gratuito | [kali.training](https://kali.training) |
| explainshell.com | Ferramenta | [explainshell.com](https://explainshell.com) |
| Bash Scripting Cheatsheet | Referência | [devhints.io/bash](https://devhints.io/bash) |
| Linux Journey | Tutorial interativo | [linuxjourney.com](https://linuxjourney.com) |

---

**Módulo anterior:** [00 - Fundamentos](../00-fundamentos/README.md) | **Próximo módulo:** [02 - Redes](../02-redes/README.md)
