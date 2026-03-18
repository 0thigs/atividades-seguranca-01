# Resolução de Exercícios: UFW vs. iptables

Este documento contém a resolução dos exercícios propostos, comparando os comandos do **UFW (Uncomplicated Firewall)** com o **iptables**.

## Parte 1: Verificação e Políticas Padrão

### 1. Verificar Status
Como verificar o status atual do firewall e quais regras estão ativas?

*   **UFW:**
    ```bash
    sudo ufw status verbose
    ```
*   **iptables:**
    ```bash
    sudo iptables -L -n -v
    ```

### 2. Habilitar e Desabilitar
Como habilitar e desabilitar o UFW? Por que o iptables não tem um comando simples?

*   **UFW:**
    ```bash
    sudo ufw enable
    sudo ufw disable
    ```
*   **iptables:**
    O `iptables` é uma interface direta para o Netfilter (módulo do kernel). Ele não é um "serviço" que liga ou desliga, mas sim uma tabela de regras que está sempre ativa. Para "desabilitar", costuma-se limpar todas as regras (Flush) e definir as políticas padrão como `ACCEPT`.

### 3. Política Padrão (Entrada)
Configurar a política padrão para negar todo o tráfego que entra (INPUT).

*   **UFW:**
    ```bash
    sudo ufw default deny incoming
    ```
*   **iptables:**
    ```bash
    sudo iptables -P INPUT DROP
    ```

### 4. Política Padrão (Saída)
Configurar a política padrão para permitir todo o tráfego que sai (OUTPUT).

*   **UFW:**
    ```bash
    sudo ufw default allow outgoing
    ```
*   **iptables:**
    ```bash
    sudo iptables -P OUTPUT ACCEPT
    ```

---

## Parte 2: Liberação Básica por Porta/Protocolo

### 5. Liberar SSH (TCP)
Permitir conexões de entrada na porta 22/tcp.

*   **UFW:**
    ```bash
    sudo ufw allow 22/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
    ```

### 6. Liberar HTTP (TCP)
Permitir conexões de entrada na porta 80/tcp.

*   **UFW:**
    ```bash
    sudo ufw allow 80/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
    ```

### 7. Liberar TCP Porta Alta
Permitir conexões de entrada na porta 8080/tcp.

*   **UFW:**
    ```bash
    sudo ufw allow 8080/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
    ```

### 8. Liberar DNS (UDP)
Permitir conexões de entrada na porta 53/udp.

*   **UFW:**
    ```bash
    sudo ufw allow 53/udp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT
    ```

### 9. Regras Essenciais (iptables)
Permitir loopback e conexões estabelecidas.

*   **Loopback (lo):**
    ```bash
    sudo iptables -A INPUT -i lo -j ACCEPT
    ```
*   **Estabelecidas/Relacionadas:**
    ```bash
    sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    ```
    *(Nota: O UFW já faz isso automaticamente por padrão).*

---

## Parte 3: Bloqueio e Rejeição

### 10. Bloquear Porta (Deny/Drop)
Negar explicitamente o tráfego na porta 3306/tcp (MySQL).

*   **UFW:**
    ```bash
    sudo ufw deny 3306/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 3306 -j DROP
    ```

### 11. Rejeitar Porta (Reject)
Rejeitar explicitamente informando o remetente (porta 5432/tcp).

*   **UFW:**
    ```bash
    sudo ufw reject 5432/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 5432 -j REJECT
    ```

### 12. Bloquear um IP
Bloquear todo tráfego vindo de 1.2.3.4.

*   **UFW:**
    ```bash
    sudo ufw deny from 1.2.3.4
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -s 1.2.3.4 -j DROP
    ```

---

## Parte 4: Regras Contextuais (IP, Interface)

### 13. Liberar Porta para um IP Específico
Permitir SSH (22/tcp) apenas para o IP 192.168.1.100.

*   **UFW:**
    ```bash
    sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp -s 192.168.1.100 --dport 22 -j ACCEPT
    ```

### 14. Liberar Porta para uma Interface Específica
Permitir MySQL (3306) vindo da interface eth1.

*   **UFW:**
    ```bash
    sudo ufw allow in on eth1 to any port 3306 proto tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -i eth1 -p tcp --dport 3306 -j ACCEPT
    ```

### 15. Bloquear Pacotes Inválidos (iptables)
Como bloquear pacotes considerados `INVALID`.

*   **iptables:**
    ```bash
    sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
    ```

---

## Parte 5: Gerenciamento de Regras

### 16. Listar Regras com Números
*   **UFW:**
    ```bash
    sudo ufw status numbered
    ```
*   **iptables:**
    ```bash
    sudo iptables -L INPUT -n --line-numbers
    ```

### 17. Deletar uma Regra por Número
Deletar a regra número 5 da cadeia de entrada.

*   **UFW:**
    ```bash
    sudo ufw delete 5
    ```
*   **iptables:**
    ```bash
    sudo iptables -D INPUT 5
    ```

### 18. Resetar Tudo (Flush)
*   **UFW:**
    ```bash
    sudo ufw reset
    ```
*   **iptables:**
    ```bash
    sudo iptables -F
    sudo iptables -X
    sudo iptables -t nat -F
    sudo iptables -t nat -X
    sudo iptables -P INPUT ACCEPT
    sudo iptables -P FORWARD ACCEPT
    sudo iptables -P OUTPUT ACCEPT
    ```

---

## Parte 6: Nível Intermediário

### 19. Rate Limiting (Força Bruta)
Proteger SSH com limite de tentativas.

*   **UFW:**
    ```bash
    sudo ufw limit ssh
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
    sudo iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
    ```

### 20. Logging (Registro)
Logar tentativas na porta 5432 antes de bloquear.

*   **UFW:**
    ```bash
    sudo ufw log 5432/tcp
    ```
*   **iptables:**
    ```bash
    sudo iptables -A INPUT -p tcp --dport 5432 -j LOG --log-prefix "FW_PORT_5432: "
    sudo iptables -A INPUT -p tcp --dport 5432 -j DROP
    ```

### 21. NAT / Redirecionamento de Porta (80 -> 8080)
Redirecionar tráfego da porta 80 para a 8080 local.

*   **UFW:**
    *(Requer edição manual do arquivo `/etc/ufw/before.rules` na tabela `*nat`)*.
*   **iptables:**
    ```bash
    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
    ```
