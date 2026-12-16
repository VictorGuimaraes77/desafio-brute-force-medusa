# desafio-brute-force-medusa
Simulação de ataques de força bruta com Medusa no Kali Linux contra ambiente vulnerável (Metasploitable 2 e DVWA), com documentação e medidas de mitigação.
# Ataque de Força Bruta com Medusa e Kali Linux

Projeto prático do bootcamp de Cibersegurança da DIO, simulando testes de força bruta em ambiente controlado.

## Ambiente usado
- VirtualBox com rede *host-only*
- Kali Linux (atacante)
- Metasploitable 2 (alvo - IP `192.168.56.102`)

## O que foi testado

### 1. FTP
Testei uma lista simples de usuários (`pessoas.txt`) e senhas (`senhas.txt`) usando o módulo `ftp` do Medusa:
`medusa -h 192.168.56.102 -U pessoas.txt -P senhas.txt -M ftp`
Resultado: encontrou o usuário `msfadmin` com a senha `msfadmin`.

### 2. Formulário Web (DVWA)
Tentei rodar o módulo `web-form` apontando para `/dvwa/login.php`, mas o Medusa v2.3 barrou no código HTTP `302` (redirecionamento do próprio DVWA). Ficou registrado como uma limitação da ferramenta nesse cenário.

### 3. SMB (Password Spraying)
Testei a senha `msfadmin` contra a lista de usuários usando o módulo `smbnt`:
`medusa -h 192.168.56.102 -U pessoas.txt -p msfadmin -M smbnt`
Resultado: também encontrou a conta válida.

## Como evitar esse tipo de ataque
- Usar senhas fortes e diferentes para cada serviço
- Limitar a quantidade de tentativas de login (bloqueio temporário)
- Ativar autenticação em dois fatores (2FA) sempre que possível
