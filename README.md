# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido como parte do desafio da **DIO**, com o objetivo de simular cenários controlados de ataques de força bruta e *password spraying* utilizando **Kali Linux**, **Medusa** e ambientes intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**), além de documentar estratégias de mitigação.

> **Aviso Legal:** Todos os testes descritos neste repositório foram realizados exclusivamente em ambiente de laboratório isolado (rede *Host-Only*), com fins educacionais e de estudo em segurança da informação.

---

## Arquitetura do Laboratório

O ambiente foi configurado no **VirtualBox** utilizando duas máquinas virtuais conectadas em uma **rede interna isolada (Host-Only)**, garantindo que nenhum tráfego saísse para a internet ou afetasse redes externas:

| Máquina | Função | Sistema Operacional | IP (Exemplo) |
| :--- | :--- | :--- | :--- |
| **Atacante** | Execução dos testes e varreduras | Kali Linux | `192.168.56.101` |
| **Alvo** | Serviços vulneráveis (FTP, Web, SMB) | Metasploitable 2 | `192.168.56.102` |

### Reconhecimento inicial (Nmap)
Antes de iniciar os testes, foi feita uma varredura para identificar portas abertas e serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
