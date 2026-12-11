# Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux
projeto Dio
#  Simulação de Ataques de Força Bruta com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio da **DIO** (*Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux*), focado na compreensão de ataques de autenticação em ambiente controlado, análise de vulnerabilidades e medidas de prevenção.

> **Aviso Ético e Legal:** Todos os testes descritos neste projeto foram executados exclusivamente em laboratório isolado (rede *Host-Only* no VirtualBox) contra máquinas virtuais preparadas para fins educacionais (**Metasploitable 2** e **DVWA**). Nunca execute técnicas de força bruta em sistemas sem autorização expressa.

---

##  Objetivos do Projeto

* Compreender diferenças entre força bruta tradicional, *password spraying* e *credential stuffing*.
* Utilizar o **Kali Linux** e o **Medusa** para simular cenários contra serviços de rede e aplicação web (**FTP**, **HTTP/DVWA** e **SMB**).
* Documentar comandos, *wordlists*, validações de acesso e recomendações de mitigação.
* Estruturar evidências técnicas em um portfólio no **GitHub**.

---

##  Arquitetura do Ambiente

| Componente | Função | Rede | Observações |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | Máquina atacante / auditoria | Host-Only | Executa Nmap, Medusa, enum4linux e smbclient |
| **Metasploitable 2** | Alvo vulnerável (FTP, SMB, DVWA) | Host-Only | Isolado da rede externa para segurança do laboratório |

---

##  Estrutura do Repositório

```text
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── passwords.txt
│   └── smb_users.txt
└── images/
