# dio-medusa-kali-linux
# 🔐 Criando Ataques Brute Force com Medusa e Kali Linux

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte do desafio da DIO com o objetivo de estudar ataques de força bruta em ambientes controlados utilizando o Kali Linux, a ferramenta Medusa e máquinas vulneráveis como Metasploitable 2 e DVWA.

O laboratório foi criado em ambiente virtual utilizando VirtualBox e rede interna (Host-Only), permitindo a realização de testes seguros para fins educacionais e de aprendizado em cibersegurança ofensiva.

---

# 🎯 Objetivos

- Compreender ataques de força bruta em serviços FTP, SMB e aplicações Web;
- Utilizar o Medusa para automação de tentativas de login;
- Explorar vulnerabilidades em ambientes controlados;
- Documentar processos técnicos de forma organizada;
- Aplicar boas práticas de mitigação e defesa.

---

# 🖥️ Ambiente Utilizado

## Máquinas Virtuais

| Máquina | Sistema |
|---|---|
| Kali Linux | Sistema atacante |
| Metasploitable 2 | Máquina vulnerável |
| DVWA | Aplicação vulnerável |

---

# 🌐 Configuração de Rede

As máquinas foram configuradas no VirtualBox utilizando:

- Adaptador Host-Only
- Comunicação isolada entre as VMs
- Internet desabilitada na máquina vulnerável

Exemplo de IPs:

| Máquina | IP |
|---|---|
| Kali Linux | 192.168.56.10 |
| Metasploitable 2 | 192.168.56.101 |

---

# 🛠️ Ferramentas Utilizadas

- Kali Linux
- Medusa
- Nmap
- DVWA
- Metasploitable 2
- VirtualBox

---

# 🔎 Reconhecimento com Nmap

Antes dos ataques foi realizado o mapeamento de portas e serviços da máquina alvo.

## Comando utilizado

```bash
nmap -sV 192.168.56.101
