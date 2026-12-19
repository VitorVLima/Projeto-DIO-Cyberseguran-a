# Simulação de Ataques de Força Bruta com Medusa e Kali Linux

Projeto desenvolvido para o desafio prático do bootcamp da **DIO (Digital Innovation One)** com o objetivo de documentar cenários de auditoria de credenciais em ambiente controlado e propor medidas de mitigação.

---

## 🛠️ Ambiente e Ferramentas
- **Hypervisor:** VirtualBox (Rede Interna / Host-Only)
- **Atacante:** Kali Linux
- **Alvo:** Metasploitable 2 (`192.168.56.102`)
- **Aplicação Web:** DVWA (Damn Vulnerable Web Application)
- **Ferramentas:** Nmap, Medusa

---

## 📋 Etapas Documentadas

### 1. Configuração da Rede e Reconhecimento
- Configuração das duas VMs em rede isolada (*Host-Only*).
- Varredura de portas e serviços ativos com Nmap.
- **Evidências:**
  ![Configuração de Rede](./images/rede-host-only.png)
  ![Varredura Nmap](./images/nmap-reconhecimento.png)

### 2. Cenário 1: Força Bruta em FTP (Porta 21)
- **Objetivo:** Testar credenciais contra o serviço FTP utilizando wordlists simples (`wordlists/usuarios.txt` e `wordlists/senhas.txt`).
- **Resultado:** *(Insira aqui o que encontrou / print)*
- **Evidência:**
  ![Teste FTP](./images/ftp-teste.png)

### 3. Cenário 2: Automação em Formulário Web (DVWA)
- **Objetivo:** Automatizar tentativas de login no formulário web da aplicação DVWA.
- **Resultado:** *(Insira aqui o que encontrou / print)*
- **Evidência:**
  ![Teste DVWA](./images/dvwa-web-teste.png)

### 4. Cenário 3: Enumeração e Password Spraying em SMB (Portas 139/445)
- **Objetivo:** Enumerar usuários e testar senhas comuns contra o serviço SMB.
- **Resultado:** *(Insira aqui o que encontrou / print)*
- **Evidência:**
  ![Teste SMB](./images/smb-teste1.png)
  ![Teste SMB](./images/smb-teste2.png)

---

## 🛡️ Medidas de Mitigação

| Serviço | Vulnerabilidade | Mitigação |
| :--- | :--- | :--- |
| **FTP (21)** | Credenciais em texto claro e sem limite de tentativas | Migrar para SFTP, desativar login anônimo, aplicar Fail2Ban |
| **Web (DVWA)** | Ausência de proteção contra automação no login | Rate Limiting, CAPTCHA, MFA e bloqueio temporário |
| **SMB (139/445)** | Exposição e enumeração de usuários | Restringir via firewall/VPN, desativar SMBv1 e monitorar logs |

---

## ⚠️ Aviso Legal
Todos os testes documentados neste repositório foram realizados exclusivamente em um ambiente virtualizado e isolado (*Host-Only*), com fins educacionais.
