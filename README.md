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
Antes de rodar qualquer ferramenta, montei duas listas básicas na pasta de trabalho para testar as combinações:
- `usuarios.txt`: nomes de usuários comuns e padrões de sistema (`admin`, `msfadmin`, `user`, `root`, `guest`).
- `senhas.txt`: senhas fracas que aparecem muito em ambientes mal configurados (`123456`, `admin`, `password`, `msfadmin`, `12345678`).

---

## 2. Ataque de Força Bruta no Serviço FTP
O primeiro teste foi mirando na porta 21 (FTP). Como o protocolo não tem bloqueio nativo após tentativas falhas nessa configuração antiga, o Medusa consegue testar várias combinações rápido.

**Comando utilizado:**
```bash

medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4
