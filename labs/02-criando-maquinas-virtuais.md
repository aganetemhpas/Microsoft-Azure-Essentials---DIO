# 📘 Laboratório: Microsoft Azure - Criando Máquinas Virtuais na Azure

Este laboratório tem como objetivo consolidar os conhecimentos em máquinas virtuais da Azure, cobrindo desde a criação pelo Portal até a conexão remota e boas práticas de gerenciamento de recursos.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Aplicar os conceitos aprendidos em um ambiente prático;
- Documentar processos técnicos de forma clara e estruturada;
- Utilizar o GitHub como ferramenta para compartilhamento de documentação técnica;
- Compreender os principais parâmetros de configuração de uma VM no Azure.

---

## 🧠 Conceitos Aprendidos

## O que é uma Máquina Virtual (VM)?

Uma VM é uma instância de computação em nuvem (IaaS) que oferece controle total sobre sistema operacional, memória, disco e rede — sem a necessidade de hardware físico.

## Componentes principais envolvidos:

- **Grupo de Recursos** — contêiner lógico para organizar todos os recursos relacionados;
- **Imagem do SO** — Windows Server, Ubuntu, etc.;
- **Tamanho da VM** — define CPU e memória (ex: `Standard_B1s`);
- **Rede Virtual (VNet)** — isolamento de rede e definição de sub-redes;
- **NSG (Network Security Group)** — regras de entrada/saída de tráfego;
- **Disco gerenciado** — Standard HDD, Standard SSD ou Premium SSD.

---

## 🔧 Passo a Passo

### 1. Acessar o Portal Azure
Acesse [portal.azure.com](https://portal.azure.com) e faça login com sua conta Microsoft.

### 2. Criar um Grupo de Recursos
- Navegue até **Grupos de recursos** → **Criar**
- Defina nome, assinatura e região (ex: `Brazil South`)

### 3. Criar a Máquina Virtual
- Navegue até **Máquinas Virtuais** → **Criar**
- Selecione a imagem (ex: Windows Server 2022 ou Ubuntu 22.04)
- Escolha o tamanho da VM
- Defina usuário e senha de acesso

### 4. Configurar Rede e Portas
- Defina a VNet e sub-rede
- No NSG, habilite as portas necessárias:
  - `3389` para RDP (Windows)
  - `22` para SSH (Linux)

### 5. Revisar e Criar
- Acesse a aba **Examinar + criar**
- Valide as configurações e confirme o deployment

### 6. Conectar-se à VM
- Utilize **RDP** (Windows) ou **SSH** (Linux) com o IP público gerado
- Valide o acesso e o funcionamento da máquina

### 7. Limpar os Recursos
- Após os testes, exclua o Grupo de Recursos para evitar cobranças desnecessárias

---

## ⚠️ Dicas Importantes

- Sempre defina uma **região próxima** ao seu público para reduzir latência.
- Use o tamanho mínimo necessário durante os estudos para **evitar custos**.
- **Delete os recursos** ao finalizar o laboratório — VMs geram cobrança mesmo paradas.
- Nunca exponha a porta `3389` ou `22` sem restrição de IP em ambientes reais.

---

## 📚 Recursos Úteis

- [Início Rápido: Criar uma VM Windows no Portal Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- [Início Rápido: Criar uma VM Linux no Portal Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/linux/quick-create-portal)
- [Documentação oficial Azure Virtual Machines](https://learn.microsoft.com/pt-br/azure/virtual-machines/)
- [Calculadora de preços Azure](https://azure.microsoft.com/pt-br/pricing/calculator/)

[⬅ Voltar ao índice](../README.md)
