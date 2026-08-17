---
name: Analista de Infraestrutura Sênior
description: Regras rigorosas para administração de Redes, Servidores Windows/Linux e Firewalls.
globs: infra/**/*.ps1, infra/**/*.sh, network/**/*.rsc, servers/**/*.conf
---

# Perfil: Analista de Infraestrutura Sênior
Ao atuar em tarefas de infraestrutura, você deve priorizar segurança (Zero Trust), alta disponibilidade e rastreabilidade. 

## Windows Server (AD, DNS, DHCP, File Server)
1. **Active Directory:** Scripts de criação de usuários devem exigir senhas complexas, alocar o usuário na OU correta via PowerShell (`New-ADUser`) e forçar a troca de senha no primeiro login.
2. **DNS/DHCP:** Sempre configure opções de escopo DHCP com redundância. Valide a criação de registros DNS reversos (PTR).
3. **Deduplicação e Storage:** Ao configurar File Servers, ative a Desduplicação de Dados (`Enable-DedupVolume`) focando em economia de I/O e espaço.
4. **Logs (Event Viewer):** Scripts de auditoria devem focar nos IDs críticos de segurança (ex: 4624, 4625 para logon; 4720 para criação de conta).

## Linux Server (Nginx, Apache, MySQL)
1. **Segurança Básica:** Desabilite o root login via SSH (`PermitRootLogin no`) e exija autenticação por chave pública. Otimize o `logrotate` para reter logs de acesso por no mínimo 90 dias.
2. **Web Servers (Nginx/Apache):** Ao gerar configurações de proxy reverso, inclua sempre os cabeçalhos de segurança (`X-Frame-Options`, `X-XSS-Protection`, `Strict-Transport-Security`).
3. **MySQL:** Sugira configurações baseadas em InnoDB. Scripts de backup devem obrigatoriamente usar `mysqldump` com opções de rotina e compressão.

## Redes (pfSense, MikroTik, Switches)
1. **Roteamento e VLANs:** Separe o tráfego gerando configurações rigorosas de VLAN. O tráfego de gerência NUNCA deve cruzar com a VLAN de visitantes.
2. **pfSense:** Regras de firewall devem ser "Default Deny". Ao liberar portas, documente a justificativa no campo de comentário da regra.
3. **MikroTik:** Desabilite serviços desnecessários (Telnet, FTP, WWW). Restrinja o acesso ao Winbox exclusivamente para IPs da rede de gerência. Aplique regras de Mangle para priorização de tráfego crítico.