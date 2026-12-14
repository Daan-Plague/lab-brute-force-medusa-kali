# Laboratório de Brute Force com Medusa e Kali Linux

Repositório criado para documentar os estudos e práticas do desafio de cibersegurança da DIO, focado em entender como funcionam os ataques de força bruta em diferentes serviços e, principalmente, como proteger esses ambientes.

## Objetivo da Prática
O foco aqui foi simular cenários reais de falha de autenticação em um ambiente totalmente controlado e isolado, usando o **Kali Linux** como máquina atacante e o **Metasploitable 2** (junto com o **DVWA**) como alvo.

---

## Cenário do Laboratório
Para os testes não vazarem para fora da máquina local, a topologia foi pensada em rede interna (*Host-Only*):
- **Atacante:** Kali Linux (ferramentas: `medusa`, `smbclient`, `nmap`)
- **Alvo:** Metasploitable 2 (serviços FTP, SMB e aplicação web DVWA ativos)

---

## 1. Preparando as Wordlists
Antes de rodar qualquer ferramenta, montei duas listas básicas na pasta `wordlists/` para testar as combinações:
- `usuarios.txt`: nomes de usuários comuns e padrões de sistema (`admin`, `msfadmin`, `user`, `root`, `guest`).
- `senhas.txt`: senhas fracas que aparecem muito em ambientes mal configurados (`123456`, `admin`, `password`, `msfadmin`, `12345678`).

---

## 2. Ataque de Força Bruta no Serviço FTP
O primeiro teste foi mirando na porta 21 (FTP). Como o protocolo não tem bloqueio nativo após tentativas falhas nessa configuração antiga, o Medusa consegue testar várias combinações rápido.

**Comando utilizado:**
`medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4`

- `-h`: IP da máquina alvo na rede interna.
- `-U` e `-P`: apontam para os arquivos de usuários e senhas.
- `-M ftp`: define o módulo do serviço que será atacado.
- `-t 4`: limita a 4 conexões simultâneas para não travar o serviço durante o teste.

**Resultado:** O Medusa retornou `[SUCCESS]` assim que encontrou o par `msfadmin:msfadmin`.

---

## 3. Força Bruta em Formulário Web (DVWA)
Para aplicações web, o processo muda um pouco porque precisamos passar os parâmetros exatos da requisição HTTP (método POST, campos do formulário e a mensagem de erro que indica quando o login falhou).

**Comando utilizado:**
`medusa -h 192.168.56.101 -u admin -P wordlists/senhas.txt -M http -m FORM:/dvwa/login.php -m DENY-SIGNAL:"Login failed"`

**Observação prática:** Aqui fixei o usuário `admin` com `-u` minúsculo e deixei o Medusa variar apenas a senha. O parâmetro `DENY-SIGNAL` é essencial para a ferramenta saber diferenciar uma tentativa errada da resposta de sucesso.

---

## 4. Enumeração SMB e Password Spraying
Em ambientes corporativos, testar várias senhas para um único usuário costuma bloquear a conta rápido. Por isso, o teste no protocolo SMB (portas 139/445) seguiu a lógica de *Password Spraying* — testar uma única senha comum contra vários usuários da lista.

**Comando utilizado:**
`medusa -h 192.168.56.101 -U wordlists/usuarios.txt -p msfadmin -M smbnt`

Depois de confirmar uma credencial válida, validei o acesso listando os compartilhamentos disponíveis na máquina alvo:
`smbclient -L //192.168.56.101 -U msfadmin`

---

## Como Mitigar Esses Ataques (Defesa)
Analisando o comportamento dos testes, fica claro que ataques de força bruta só funcionam quando há falha básica de configuração. Algumas medidas diretas para evitar isso:

1. **Bloqueio de conta (Account Lockout):** Limitar o número de tentativas falhas (ex: bloquear por 15 minutos após 5 erros seguidos).
2. **Autenticação Multifator (MFA):** Mesmo que a senha vaze ou seja descoberta via wordlist, o atacante não entra sem o segundo fator.
3. **Política de senhas fortes:** Barrar senhas curtas, sequenciais ou baseadas em palavras de dicionário.
4. **Uso de chaves SSH e desativação de protocolos legados:** Substituir FTP por SFTP e exigir autenticação por chave pública em vez de senha.
5. **Monitoramento e IPS/Fail2Ban:** Configurar ferramentas como o *Fail2Ban* no Linux para banir automaticamente o IP que gerar muitas falhas de autenticação em sequência.
