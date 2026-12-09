Simulação de Ataque de Brute Force com Medusa e Kali Linux

> ⚠️ **Aviso Legal e Ético:** Este projeto foi desenvolvido exclusivamente para fins educacionais em um ambiente de laboratório isolado (Oracle VirtualBox), como parte do **Bootcamp Santander — Cibersegurança do Zero à Prática (DIO)**. Nunca execute testes de invasão ou auditorias de segurança em sistemas sem autorização expressa.

---

 Objetivo
Demonstrar, em ambiente controlado, como serviços expostos com credenciais fracas e ausência de políticas de bloqueio podem ser comprometidos por ataques de força bruta (*Brute Force*) e *Password Spraying*, além de documentar medidas práticas de defesa e mitigação.

---

Ambiente de Laboratório
- **Virtualizador:** Oracle VirtualBox
- **Rede:** Ambiente de rede local isolado
- **Máquina Atacante:** Kali Linux
- **Máquina Alvo:** Metasploitable 2 (`192.168.1.14`)
- **Ferramentas Utilizadas:** `Nmap`, `enum4linux`, `Medusa`, `ftp`, `smbclient`

---

Metodologia e Resultados Obtidos

 1. Reconhecimento e Mapeamento de Portas (Nmap)
Na varredura inicial contra o alvo do laboratório (`192.168.1.14`), foram mapeados os serviços ativos e filtrados:
- **Portas abertas (`open`):** `21/tcp` (FTP) e `80/tcp` (HTTP).
- **Portas filtradas (`filtered`):** `22/tcp` (SSH), `139/tcp` (NetBIOS) e `445/tcp` (SMB).


---

 2. Teste de Autenticação no Serviço FTP (`vsFTPd 2.3.4`)
Utilizando wordlists reduzidas de usuários (`users.txt`) e senhas comuns (`pass.txt`) criadas para o laboratório:
- **Achado:** Credencial padrão/fraca identificada (`msfadmin` / `msfadmin`).
- **Validação:** Acesso confirmado via cliente `ftp` (`230 Login successful`), identificando o serviço `vsFTPd 2.3.4` em sistema Unix.


---

3. Enumeração de Serviços SMB (`enum4linux`)
A enumeração do alvo com `enum4linux` (saída salva em `enum4_output.txt`) revelou informações críticas de exposição:
- **Sessão Nula (*Null Session*):** O servidor permitiu autenticação anônima (usuário e senha vazios).
- **Versão do Serviço:** `Samba 3.0.20-Debian` no grupo `WORKGROUP`.
- **Usuários enumerados:** `msfadmin`, `user`, `service`, `root`, `postgres`, entre outros.
- **Política de Senhas (Achado Crítico):**
  - Complexidade de senha: **Desativada** (`Disabled`)
  - Limite de bloqueio de conta (*Account Lockout Threshold*): **Nenhum** (`None`)
- **Compartilhamento exposto:** `//192.168.1.14/tmp` com mapeamento e listagem liberados.


---

4. Validação de Credenciais SMB (`Medusa` + `smbclient`)
Com base nos usuários descobertos na enumeração (`smb_users.txt`) e uma lista curta de senhas comuns (`senhas_spray.txt`):
- **Achado:** Autenticação bem-sucedida com a conta `msfadmin` (`ADMIN$ - Access Allowed`).
- **Validação:** A listagem de compartilhamentos via `smbclient` confirmou o acesso autenticado, expondo os compartilhamentos `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e o diretório pessoal `msfadmin` (*Home Directories*).


---

5. Teste Comparativo em Ambiente Externo Autorizado (`92.113.XX.XXX`)
Como validação comparativa, o mesmo teste de dicionário no serviço **FTP** foi executado contra o servidor de um projeto próprio (com autorização prévia; **últimos octetos do IP anonimizados por boas práticas de OPSEC**):
- **Escopo testado:** 16 combinações (4 usuários: `user`, `msfadmin`, `admin`, `root` × 4 senhas: `123456`, `password`, `qwerty`, `msfadmin`).
- **Resultado:** Nenhuma credencial fraca foi encontrada (`0` acessos bem-sucedidos).
- **Análise:** O contraste entre o alvo vulnerável de laboratório (`192.168.1.14`, comprometido em segundos) e o servidor real do projeto demonstra na prática a eficácia de não utilizar credenciais padrão ou senhas presentes em dicionários comuns.


---

6. Observação sobre Falsos Positivos (Teste HTTP)
Durante os testes na aplicação web (porta `80`), observou-se a geração de **falsos positivos** (respostas marcadas como sucesso para todas as combinações devido ao uso de parâmetros incompatíveis com o módulo selecionado). Registrar e validar manualmente cada achado é essencial em testes de invasão para evitar relatórios imprecisos.

---

Recomendações de Defesa e Mitigação
Para proteger ambientes reais contra os vetores demonstrados neste laboratório:

1. **Política de Senhas Fortes:** Eliminar credenciais padrão (`msfadmin`, `admin`, `123456`) e exigir senhas longas e complexas.
2. **Bloqueio de Tentativas (*Account Lockout* e `Fail2Ban`):** Configurar limite de tentativas falhas e bloqueio temporário de IPs suspeitos — corrigindo a falha crítica encontrada na política de senhas (`Account Lockout Threshold: None`).
3. **Autenticação Multifator (MFA):** Impede o acesso indevido mesmo quando uma senha é descoberta.
4. **Desativar Sessões Nulas e SMBv1:** Impedir enumeração anônima no Samba/SMB e atualizar para versões seguras (SMBv3) com criptografia.
5. **Princípio do Menor Privilégio e Firewall:** Desativar serviços legados desnecessários (como FTP sem criptografia, substituindo por SFTP) e restringir portas administrativas apenas a IPs autorizados.
6. **Monitoramento e Alertas:** Centralizar logs de autenticação (SIEM) para detectar padrões de *brute force* e *password spraying* em tempo real.

---

Conclusão
Este laboratório permitiu aplicar na prática o fluxo completo de um teste de autenticação: reconhecimento, enumeração de usuários e políticas de senha, validação controlada de credenciais fracas e definição de contramedidas reais. O exercício reforçou como a combinação de senhas padrão, ausência de bloqueio de tentativas e serviços desatualizados amplia drasticamente o risco de comprometimento de um servidor.
