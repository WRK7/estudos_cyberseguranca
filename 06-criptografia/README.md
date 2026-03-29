# Módulo 06 — Criptografia

> A criptografia é o escudo da segurança da informação. Entendê-la permite saber quando ela está sendo usada corretamente — e quando está sendo usada de forma vulnerável.

---

## Objetivo do Módulo

Ao final deste módulo, você será capaz de:

- Entender os princípios de criptografia simétrica e assimétrica
- Identificar e quebrar hashes com ferramentas adequadas
- Compreender como TLS/HTTPS funciona e quais são suas fraquezas
- Usar GPG para criptografar e assinar arquivos
- Reconhecer e resolver desafios de esteganografia em CTFs

---

## Conteúdos

### 1. Conceitos Fundamentais

#### Terminologia Essencial
| Termo | Definição |
|-------|-----------|
| **Plaintext** | Dado original, legível |
| **Ciphertext** | Dado cifrado, ilegível |
| **Cifrar/Encriptar** | Converter plaintext → ciphertext |
| **Decifrar/Decriptar** | Converter ciphertext → plaintext |
| **Chave** | Segredo usado para cifrar/decifrar |
| **Algoritmo** | Método matemático usado |
| **Hash** | Função unidirecional — não tem "decifrar" |
| **Salt** | Dado aleatório adicionado antes do hash |

#### Objetivos da Criptografia (CIA + mais)
- **Confidencialidade** — Só destinatários autorizados leem
- **Integridade** — Dado não foi alterado
- **Autenticidade** — Confirma quem enviou
- **Não-repúdio** — Emissor não pode negar que enviou

---

### 2. Cifras Clássicas (CTF)

Cifras antigas são muito comuns em CTFs de nível iniciante.

#### Cifra de César
```
Plaintext:  HACKTHEBOX
Deslocamento: 3
Ciphertext: KDFNWKHERA

Decifrar: subtrair o deslocamento
```

```python
def cesar(texto, deslocamento):
    resultado = ""
    for char in texto.upper():
        if char.isalpha():
            resultado += chr((ord(char) - 65 + deslocamento) % 26 + 65)
        else:
            resultado += char
    return resultado

# Força bruta (testar todos os 25 deslocamentos)
for i in range(1, 26):
    print(f"Deslocamento {i:2d}: {cesar('KDFNWKHERA', -i)}")
```

#### ROT13
```
ROT13 é César com deslocamento 13
A ↔ N, B ↔ O, etc.

echo "UNPXGURONA" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

#### Cifra de Vigenère
```
Chave: KEY
Plaintext:  HACKTHEBOX
Ciphertext: RIJGBPMYLM

# Ataque: análise de frequência quando a chave é curta
```

#### Cifra de Substituição
```
A→X, B→Q, C→F, ...
Ataque: análise de frequência das letras
# Em inglês: E, T, A, O, I, N são as mais frequentes
```

#### Base64 e Base32 (não é criptografia, mas é encoding)
```bash
echo "HACK" | base64                    # SEFDSA==
echo "SEFDSA==" | base64 -d             # HACK

echo "HACK" | base32                    # JAQSA===
echo "JAQSA===" | base32 -d             # HACK
```

#### Ferramentas Online para CTF
- [CyberChef](https://gchq.github.io/CyberChef/) — "canivete suíço" de encodings e cifras
- [dcode.fr](https://www.dcode.fr) — Identifica e decifra cifras clássicas
- [CrackStation](https://crackstation.net) — Quebra hashes online

---

### 3. Hashing — Funções de Mão Única

Hash não é criptografia — é uma função de mão única para verificar integridade.

#### Características
- **Determinístico:** Mesma entrada → mesmo hash
- **Irreversível:** Não se pode obter o original a partir do hash
- **Sensível:** Qualquer mudança na entrada muda completamente o hash
- **Tamanho fixo:** Independente do input

#### Algoritmos Comuns
| Algoritmo | Tamanho | Status |
|-----------|---------|--------|
| MD5 | 128 bits (32 hex) | Quebrado — não usar para segurança |
| SHA-1 | 160 bits (40 hex) | Descontinuado |
| SHA-256 | 256 bits (64 hex) | Seguro e amplamente usado |
| SHA-512 | 512 bits (128 hex) | Muito seguro |
| bcrypt | Variável | Ideal para senhas |
| Argon2 | Variável | Recomendado para senhas (atual) |

#### Identificar um Hash
```bash
# Pelo tamanho
32 chars  → MD5
40 chars  → SHA-1
64 chars  → SHA-256
128 chars → SHA-512

# Pelo prefixo
$1$  → MD5 crypt
$2a$ → bcrypt
$5$  → SHA-256 crypt (Linux /etc/shadow)
$6$  → SHA-512 crypt (Linux /etc/shadow)

# Ferramentas
hash-identifier "5f4dcc3b5aa765d61d8327deb882cf99"
hashid "5f4dcc3b5aa765d61d8327deb882cf99"
```

#### Quebrar Hashes

**John the Ripper:**
```bash
# Criar arquivo com hash
echo "5f4dcc3b5aa765d61d8327deb882cf99" > hash.txt

# Ataque de dicionário
john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt

# Com regras
john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt --rules

# Verificar resultado
john hash.txt --show

# Para /etc/shadow do Linux
unshadow /etc/passwd /etc/shadow > combined.txt
john combined.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

**Hashcat:**
```bash
# Modo de ataque: 0 = dicionário, 3 = brute force, 6 = híbrido
# Identificar tipo (hash mode)
hashcat --example-hashes | grep -i md5

# MD5 (-m 0)
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt

# SHA-256 (-m 1400)
hashcat -m 1400 hash.txt /usr/share/wordlists/rockyou.txt

# bcrypt (-m 3200) — muito lento
hashcat -m 3200 hash.txt /usr/share/wordlists/rockyou.txt

# NTLM Windows (-m 1000)
hashcat -m 1000 hash.txt /usr/share/wordlists/rockyou.txt

# Com regras (melhora muito o desempenho)
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

#### Salt — Por que Importa
```python
import hashlib, os

# Sem salt — mesma senha = mesmo hash
senha = "123456"
hash_sem_salt = hashlib.md5(senha.encode()).hexdigest()
# Resultado sempre: e10adc3949ba59abbe56e057f20f883e
# → Atacante usa rainbow tables!

# Com salt — cada hash é único
salt = os.urandom(16).hex()
hash_com_salt = hashlib.sha256((salt + senha).encode()).hexdigest()
# Resultado diferente toda vez → rainbow tables inúteis
```

---

### 4. Criptografia Simétrica

Uma única chave para cifrar E decifrar. Rápida, mas o problema é compartilhar a chave com segurança.

#### Algoritmos
| Algoritmo | Status | Uso |
|-----------|--------|-----|
| **AES-256** | Seguro (padrão atual) | HTTPS, disk encryption, VPNs |
| **AES-128** | Seguro | Geral |
| **3DES** | Legado | Não usar em novos sistemas |
| **DES** | Quebrado | Histórico apenas |
| **RC4** | Quebrado | Histórico apenas |
| **ChaCha20** | Seguro | Alternativa ao AES em mobile |

#### Modos de Operação AES (Relevante para CTF)
| Modo | Vulnerabilidade |
|------|----------------|
| ECB (Electronic Codebook) | Padrões visíveis — **nunca usar** |
| CBC (Cipher Block Chaining) | IV previsível → Padding Oracle Attack |
| GCM (Galois/Counter Mode) | Seguro quando implementado corretamente |
| CTR (Counter) | Seguro, mas reutilizar nonce é fatal |

#### Python — AES com biblioteca `cryptography`
```python
from cryptography.fernet import Fernet

# Gerar chave
chave = Fernet.generate_key()
f = Fernet(chave)

# Cifrar
plaintext = b"Mensagem secreta!"
ciphertext = f.encrypt(plaintext)
print(f"Cifrado: {ciphertext}")

# Decifrar
decifrado = f.decrypt(ciphertext)
print(f"Decifrado: {decifrado.decode()}")
```

---

### 5. Criptografia Assimétrica

Par de chaves: **pública** (qualquer um pode cifrar) e **privada** (só você decifra). Resolve o problema da troca de chaves.

```
Alice quer mandar mensagem secreta para Bob:

1. Bob gera par: chave pública + chave privada
2. Bob compartilha a chave pública (pode ser pública mesmo)
3. Alice cifra a mensagem com a chave pública de Bob
4. Só Bob pode decifrar — com sua chave privada
```

#### RSA — O Algoritmo Mais Famoso
- Baseado na dificuldade de fatorar números grandes
- Segurança depende do tamanho da chave (2048 ou 4096 bits)

**Fraquezas em CTF:**
```
- Chave muito pequena (< 512 bits) → fatorável
- n compartilhado entre dois pares → Common Factor Attack
- e = 3 com mensagem pequena → Cube Root Attack
- Mesmo n com dois e diferentes → Common Modulus Attack
```

**Ferramentas:**
```bash
# RsaCtfTool — automatiza ataques RSA em CTF
python3 RsaCtfTool.py --publickey chave.pub --uncipherfile mensagem.enc
```

#### Curvas Elípticas (ECC)
- Mais eficiente que RSA (menor chave, mesma segurança)
- Usado em: ECDSA (assinaturas), ECDH (troca de chaves)
- Presente em: Bitcoin, TLS 1.3, SSH moderno

---

### 6. TLS/HTTPS — Criptografia na Web

TLS combina criptografia assimétrica (troca de chaves) + simétrica (dados).

#### TLS Handshake (Simplificado)
```
Cliente                              Servidor
   │                                     │
   │── ClientHello (versões TLS, cifras) ─>│
   │<─ ServerHello (versão escolhida) ────│
   │<─ Certificate (chave pública) ───────│
   │── Key Exchange ────────────────────>│
   │   [ambos derivam a mesma chave]     │
   │<══ Dados cifrados com AES ══════════│
   │══> Dados cifrados com AES ─────────>│
```

#### Certificados SSL/TLS
```bash
# Ver certificado de um site
openssl s_client -connect exemplo.com:443 2>/dev/null | openssl x509 -noout -text

# Verificar data de expiração
echo | openssl s_client -connect exemplo.com:443 2>/dev/null | \
  openssl x509 -noout -dates

# Testssl.sh — auditoria completa de TLS
testssl.sh https://exemplo.com
```

#### Vulnerabilidades TLS Históricas
| Nome | CVE | Descrição |
|------|-----|-----------|
| POODLE | CVE-2014-3566 | SSLv3 padding oracle |
| BEAST | CVE-2011-3389 | CBC IV previsível em TLS 1.0 |
| HEARTBLEED | CVE-2014-0160 | Leitura de memória via OpenSSL |
| LOGJAM | CVE-2015-4000 | Downgrade de Diffie-Hellman |
| DROWN | CVE-2016-0800 | SSLv2 afeta TLS |

---

### 7. GPG — Criptografia Prática

GPG (GNU Privacy Guard) implementa o padrão OpenPGP para criptografia e assinaturas digitais.

```bash
# Gerar par de chaves
gpg --gen-key

# Listar chaves
gpg --list-keys

# Exportar chave pública
gpg --export --armor usuario@email.com > chave_publica.asc

# Importar chave pública de outra pessoa
gpg --import chave_publica.asc

# Cifrar arquivo para alguém
gpg --encrypt --recipient destinatario@email.com arquivo.txt
# Gera: arquivo.txt.gpg

# Decifrar
gpg --decrypt arquivo.txt.gpg

# Assinar digitalmente
gpg --sign arquivo.txt

# Verificar assinatura
gpg --verify arquivo.txt.gpg

# Cifrar com senha simétrica (sem par de chaves)
gpg --symmetric --cipher-algo AES256 arquivo.txt
```

---

### 8. Esteganografia

Esteganografia é a arte de **esconder** informação dentro de outro dado (imagem, áudio, texto) sem que a existência da mensagem seja óbvia.

> Diferença: Criptografia torna a mensagem ilegível. Esteganografia oculta a existência da mensagem.

#### Ferramentas para CTF

**Análise de Imagens:**
```bash
# Metadados
exiftool imagem.jpg
file imagem.jpg

# Strings visíveis
strings imagem.jpg | grep -E "[a-zA-Z0-9]{8,}"

# Comparar bytes
xxd imagem.jpg | head -50

# Steghide — ocultar/extrair dados em JPG
steghide embed -cf imagem.jpg -sf segredo.txt -p "senha"
steghide extract -sf imagem.jpg -p "senha"

# Binwalk — arquivos embutidos
binwalk imagem.jpg
binwalk --extract imagem.jpg

# Zsteg — PNG e BMP
zsteg imagem.png
zsteg -a imagem.png      # Testa todos os métodos

# Stegsolve (Java) — análise visual de planos de bits
```

**Análise de Áudio:**
```bash
# Audacity — visual no espectrograma (pode ter texto escondido!)
# Abrir → View → Spectrogram

# Sonic Visualizer
# Steghide funciona em WAV também
```

**LSB Steganography (Técnica Comum):**
```
O bit menos significativo (LSB) de cada pixel é alterado.
Mudança imperceptível visualmente, mas contém dados.

Pixel original: 10110101  (R: 181)
Com dado oculto: 10110100 (R: 180) ← apenas 1 de diferença!
```

**Desafio de Esteganografia — Checklist:**
```bash
# 1. file imagem.jpg              ← Tipo real vs extensão
# 2. exiftool imagem.jpg          ← Metadados
# 3. strings imagem.jpg           ← Texto visível
# 4. binwalk imagem.jpg           ← Arquivos embutidos
# 5. steghide extract -sf img.jpg ← Dados ocultos
# 6. zsteg imagem.png             ← LSB e outros
# 7. xxd imagem.jpg | tail        ← Verificar final do arquivo
```

---

## Exercícios Práticos

- [ ] **Exercício 1:** Quebre hashes MD5, SHA1 e SHA256 com o John the Ripper usando a wordlist `rockyou.txt`
- [ ] **Exercício 2:** Criptografe um arquivo com GPG, compartilhe com alguém (ou decifre você mesmo) e verifique a assinatura
- [ ] **Exercício 3:** No CyberChef, decodifique uma sequência de: Base64 → ROT13 → Cifra de César
- [ ] **Exercício 4:** Faça os desafios de Crypto no [PicoCTF](https://picoctf.org)
- [ ] **Exercício 5:** Extraia dados ocultos de imagens usando Steghide e Binwalk em um CTF do TryHackMe
- [ ] **Exercício 6:** Complete o room [**Cryptography for Beginners**](https://tryhackme.com/room/cryptographyintro) no TryHackMe

---

## Checklist de Progresso

- [ ] Identifico tipos de hash pelo tamanho/prefixo
- [ ] Quebro hashes com John the Ripper e Hashcat
- [ ] Entendo a diferença entre simétrico, assimétrico e hash
- [ ] Sei decifrar cifras clássicas (César, ROT13, Vigenère, Base64)
- [ ] Uso o CyberChef com confiança
- [ ] Configuro e uso GPG para criptografar e assinar
- [ ] Executo análise básica de esteganografia em imagens

---

## Recursos

| Recurso | Tipo | Link |
|--------|------|------|
| CyberChef | Ferramenta online | [gchq.github.io/CyberChef](https://gchq.github.io/CyberChef/) |
| CrackStation | Quebra de hashes online | [crackstation.net](https://crackstation.net) |
| dcode.fr | Cifras clássicas | [dcode.fr](https://www.dcode.fr) |
| Cryptohack | Aprendizado prático de criptografia | [cryptohack.org](https://cryptohack.org) |
| PicoCTF Crypto | Desafios iniciantes | [picoctf.org](https://picoctf.org) |
| RsaCtfTool | Ataques RSA automatizados | [GitHub](https://github.com/RsaCtfTool/RsaCtfTool) |
| Rockyou.txt (Kali) | Wordlist de senhas | `/usr/share/wordlists/rockyou.txt.gz` |

---

**Módulo anterior:** [05 - Sistemas](../05-sistemas/README.md) | **Próximo módulo:** [07 - Ferramentas](../07-ferramentas/README.md)
