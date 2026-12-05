# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Este repositório contém a documentação técnica e os recursos para a simulação controlada de um ataque de força bruta (Brute Force) contra serviços de rede comuns, utilizando o **Kali Linux** e a ferramenta **Medusa** tendo como alvo a máquina vulnerável **Metasploitable 2**.

> ⚠️ **Aviso de Isenção de Responsabilidade (Disclaimer):** Todo o conteúdo deste repositório foi desenvolvido estritamente para fins educacionais e acadêmicos. O uso destas ferramentas em sistemas sem autorização expressa é ilegal e punível por lei.

---

## 📋 Cenário de Laboratório

*   **Atacante:** Kali Linux (IP dinâmico na rede interna)
*   **Alvo:** Metasploitable 2 (IP dinâmico na rede interna)
*   **Ferramenta Utilizada:** Medusa (versão v2.2 ou superior)
*   **Protocolos Testados:** FTP (porta 21) e SMB (porta 445)

---

## 🛠️ Como Funciona o Ataque de Força Bruta?

O ataque consiste em testar sistematicamente combinações de credenciais de login a partir de listas pré-definidas de nomes de usuários (*users wordlist*) e de senhas (*passwords wordlist*) até que uma credencial válida seja encontrada.

Neste projeto, as listas criadas contêm as credenciais padrão do Metasploitable 2 e termos comumente fracos:

*   **Usuários:** `admin`, `user`, `root`, `service`, `msfadmin`, `guest`
*   **Senhas:** `123456`, `password`, `admin`, `admin123`, `msfadmin`, `qwerty`, `letmein`

---

## 🚀 Guia de Execução

### 1. Varredura e Enumeração de Portas
Antes de realizar o ataque, identifique se os serviços alvo estão ativos na máquina hospedeira:
```bash
nmap -sV -p 21,445 <IP_DO_METASPLOITABLE>
```

### 2. Executando o Medusa

Com as listas `users.txt` e `passwords.txt` salvas no diretório atual, execute os comandos a seguir:

*   **Ataque contra o serviço FTP:**
    ```bash
    medusa -h <IP_DO_METASPLOITABLE> -U users.txt -P passwords.txt -M ftp
    ```

*   **Ataque contra o serviço SMB:**
    ```bash
    medusa -h <IP_DO_METASPLOITABLE> -U users.txt -P passwords.txt -M smb
    ```

---

## 🔒 Medidas de Mitigação

Para blindar servidores contra as tentativas de invasão simuladas neste guia, recomenda-se:

1.  **Políticas Estritas de Complexidade de Senhas:** Impedir o uso de senhas curtas, padrões óbvios ou palavras de dicionário.
2.  **Mecanismo de Bloqueio de Contas (Account Lockout):** Suspender temporariamente contas de usuários após 3 a 5 tentativas consecutivas de login malsucedidas.
3.  **Implementação de Multi-Factor Authentication (MFA):** Essencial para neutralizar logins automáticos mesmo em casos onde a senha foi comprometida.
4.  **Rate Limiting:** Limitar e atrasar requisições repetitivas vindas de um mesmo endereço IP.
5.  **Monitoramento Ativo de Logs:** Utilizar soluções de SIEM para emitir alertas rápidos ao detectar falhas em massa em portas administrativas.
