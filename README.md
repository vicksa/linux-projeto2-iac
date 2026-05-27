# 🖥️ Infraestrutura como Código — Servidor Web Apache

> Projeto do desafio **DIO** | Linux: Provisionamento automatizado de servidor Apache com script Bash.

---

## 📋 Descrição

Este projeto implementa o conceito de **Infraestrutura como Código (IaC)** por meio de um script Bash que provisiona automaticamente um servidor web **Apache2** completo, realizando:

- Atualização do sistema
- Instalação de dependências (`wget`, `curl`, `unzip`)
- Instalação e configuração do Apache2
- Download e deploy de site estático
- Ajuste de permissões
- Relatório final com IP de acesso

---

## 🚀 Como Usar

### Pré-requisitos

- Linux (Ubuntu 20.04/22.04 ou Debian 11/12)
- Acesso root (`sudo`)
- Conexão com a internet

### Execução

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/iac-apache-server.git
cd iac-apache-server

# 2. Dê permissão de execução ao script
chmod +x provisionar-webserver.sh

# 3. Execute como root
sudo ./provisionar-webserver.sh
```

---

## 📂 Estrutura do Projeto

```
iac-apache/
├── provisionar-webserver.sh   # Script principal de provisionamento
└── README.md                  # Documentação do projeto
```

---

## ⚙️ O que o Script Faz

| Etapa | Ação |
|-------|------|
| 1 | Verifica root e conexão com a internet |
| 2 | Atualiza o índice de pacotes (`apt-get update`) |
| 3 | Instala `unzip`, `wget` e `curl` |
| 4 | Instala o **Apache2** |
| 5 | Habilita e inicia o serviço Apache2 |
| 6 | Baixa o site da DIO via GitHub |
| 7 | Faz deploy dos arquivos em `/var/www/html` |
| 8 | Ajusta permissões (`www-data`, `755`) |
| 9 | Reinicia o Apache e exibe o relatório |

---

## 📄 Logs

O script gera um log detalhado em:

```
/var/log/provisioning-apache.log
```

---

## 🌐 Acesso ao Site

Após a execução, o site estará disponível em:

- **Local:** `http://<IP-LOCAL>`
- **Público:** `http://<IP-PÚBLICO>` *(se firewall/security group permitir porta 80)*

---

## 📚 Conceitos Aplicados

- **IaC (Infrastructure as Code):** Infraestrutura definida e provisionada via código
- **Idempotência:** O script verifica se o Apache já está instalado antes de reinstalar
- **Logging:** Todas as ações são registradas em arquivo de log
- **Tratamento de erros:** `set -euo pipefail` + mensagens de erro descritivas

---

## 🔗 Referências

- [Projeto base — DIO GitHub](https://github.com/denilsonbonatti/linux-projeto2-iac)
- [Site de exemplo — DIO](https://github.com/denilsonbonatti/linux-site-dio)
- [Documentação Apache2](https://httpd.apache.org/docs/)
