# 📘 Laboratório: Microsoft Azure - Configurando uma Instância de Banco de Dados

## Descrição do Desafio

Este laboratório tem como objetivo praticar o processo de configuração de uma instância de Banco de Dados na plataforma Microsoft Azure, documentando o aprendizado como material de apoio para estudos e futuras implementações.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Aplicar os conceitos aprendidos em um ambiente prático;
- Documentar processos técnicos de forma clara e estruturada;
- Utilizar o GitHub como ferramenta para compartilhamento de documentação técnica.

---

## 🧠 Conceitos Aprendidos

### O que é o Azure SQL Managed Instance?

É um serviço de banco de dados relacional totalmente gerenciado na nuvem, compatível com o SQL Server, que oferece alta disponibilidade, backups automáticos e escalabilidade — sem necessidade de gerenciar a infraestrutura subjacente.

## Modelos de implantação disponíveis no Azure:

- **Azure SQL Database** — banco de dados como serviço (DBaaS), ideal para novas aplicações;
- **Azure SQL Managed Instance** — maior compatibilidade com SQL Server on-premises, ideal para migrações;
- **SQL Server em VM** — controle total, indicado quando se precisa de acesso ao SO.

### Principais componentes envolvidos:

- **Grupo de Recursos** — contêiner lógico para organizar todos os recursos;
- **Servidor lógico** — ponto de gerenciamento de autenticação e firewall;
- **Instância Gerenciada** — o mecanismo de banco de dados em si;
- **VNet / Sub-rede dedicada** — obrigatória para o Managed Instance;
- **Camada de serviço** — General Purpose ou Business Critical;
- **Redundância de backup** — local, zonal ou geográfica.

---

## 🔧 Passo a Passo

### 1. Acessar o Portal Azure
Acesse [portal.azure.com](https://portal.azure.com) e faça login com sua conta Microsoft.

### 2. Criar um Grupo de Recursos
- Navegue até **Grupos de recursos** → **Criar**
- Defina nome, assinatura e região (ex: `Brazil South`)

### 3. Criar a Instância Gerenciada de SQL
- Pesquise por **Instâncias Gerenciadas de SQL** na barra de busca
- Clique em **Criar**
- Preencha os campos:
  - **Nome da instância** — identificador único
  - **Região** — mesma do grupo de recursos
  - **Camada de computação** — General Purpose (estudos) ou Business Critical (produção)
  - **vCores e armazenamento** — defina conforme a necessidade
  - **Autenticação** — SQL ou Azure Active Directory

### 4. Configurar a Rede Virtual
- O Managed Instance exige uma **VNet com sub-rede dedicada**
- Crie uma nova VNet ou selecione uma existente
- A sub-rede não pode ser compartilhada com outros recursos

### 5. Configurar Backup e Redundância
- Selecione o tipo de redundância de armazenamento de backup:
  - **Localmente redundante (LRS)** — para estudos/dev
  - **Geograficamente redundante (GRS)** — para produção

### 6. Revisar e Criar
- Acesse a aba **Examinar + criar**
- Valide todas as configurações
- Confirme o deployment — *a criação pode levar até 6 horas*

### 7. Conectar-se à Instância
- Após o deployment, obtenha o **host de conexão** na visão geral da instância
- Utilize o **SQL Server Management Studio (SSMS)** ou **Azure Data Studio** para conectar
- Informe o host, usuário e senha definidos na criação

## 8. Limpar os Recursos
- Exclua o Grupo de Recursos ao finalizar para **evitar cobranças**



## ⚠️ Dicas Importantes

- O **Managed Instance é significativamente mais caro** que o SQL Database comum — use apenas pelo tempo necessário durante os estudos.
- A criação da instância pode levar bastante tempo; planeje com antece

[⬅ Voltar ao índice](../README.md)
