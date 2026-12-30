# 📘 Laboratório: Microsoft Azure - Ferramentas de Implantação na Azure

## Descrição do Desafio

Este laboratório tem como objetivo explorar e documentar as **ferramentas de gerenciamento e implantação de recursos no Microsoft Azure**, com foco no uso prático do **Azure Cloud Shell** (armazenamento associado, **Azure CLI (`az`)**, **PowerShell** e **upload/download de arquivos**), além de revisar o papel do **Portal do Azure**, **Azure Arc**, **Azure Resource Manager (ARM)**, **Infraestrutura como Código (IaC)**, **Modelos ARM (JSON)** e **Bicep**.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Comparar o **Portal do Azure**, o **Azure Cloud Shell**, o **Azure PowerShell** e a **CLI do Azure (`az`)**;
- Configurar e utilizar o **Azure Cloud Shell** no Portal (incluindo a criação/associação da **Storage Account** e o **upload/download de arquivos**);
- Descrever a finalidade do **Azure Arc** para gerenciamento híbrido e multinuvem (**AWS** e **GCP**);
- Explicar o papel do **Azure Resource Manager (ARM)** como camada central de gerenciamento;
- Descrever os benefícios de **Infraestrutura como Código (IaC)**, **Modelos do ARM (JSON)** e **Bicep**.

---

## 🧠 Conceitos Aprendidos

### 1. Ferramentas para interagir com o Azure

| Ferramenta | Tipo | Quando usar / Características |
|---|---|---|
| **Portal do Azure** | Interface gráfica (Web) | Gerenciamento visual pelo navegador (`portal.azure.com`). Ótimo para explorar serviços, visualizar painéis e fazer ajustes pontuais. |
| **Azure Cloud Shell** | Terminal no navegador | Shell interativo e autenticado dentro do Portal (ícone `>_` na barra superior). Oferece **Bash (CLI do Azure)** e **PowerShell** sem precisar instalar nada na máquina local. |
| **CLI do Azure (`az`)** | Linha de comando multiplataforma | Comandos concisos com o prefixo `az` (ex.: `az group create`). Muito usada em **Bash**, Linux/macOS/Windows e pipelines CI/CD. |
| **Azure PowerShell** | Linha de comando / Scripts (cmdlets) | Módulos `Az` no padrão *Verbo-Substantivo* (ex.: `New-AzResourceGroup`). Ideal para automação em escala e familiar para administradores Windows. |

**Importante sobre o Azure Cloud Shell:**
- Na primeira utilização, **é necessário associar uma Conta de Armazenamento (*Storage Account*)** (com compartilhamento de arquivos Azure Files) para persistir arquivos, scripts e configurações no diretório `clouddrive`;
- Permite **alternar livremente** entre **Bash** e **PowerShell** — e mesmo dentro do PowerShell você pode usar o comando `az` da Azure CLI se preferir;
- Possui recurso nativo de **Upload e Download de arquivos** pela barra de ferramentas do terminal (ex.: subir um template ARM JSON / `.bicep` ou baixar logs e relatórios gerados).

---

### 2. Azure Arc

O **Azure Arc** estende o plano de gerenciamento e a governança do Azure para recursos que estão **fora do Azure**:
- **Ambientes locais (*on-premises*)**;
- **Outras nuvens** — como **AWS** e **GCP**;
- **Computação de borda (*edge*)**.

Com ele, servidores físicos/VMs, clusters Kubernetes e bancos de dados externos podem receber **tags**, **Azure Policy**, **RBAC** e monitoramento diretamente pelo Portal do Azure.

---

### 3. Azure Resource Manager (ARM) e Infraestrutura como Código (IaC)

#### Azure Resource Manager (ARM)
O **ARM** é a **camada central de gerenciamento** que permite **criar, atualizar e excluir recursos** na assinatura do Azure. Toda requisição — seja vinda do Portal, PowerShell, Azure CLI ou SDKs — passa pelo ARM antes de chegar aos provedores de recursos, garantindo autenticação, autorização (RBAC), políticas e bloqueios consistentes.

#### Infraestrutura como Código (IaC)
- Garante **consistência na implantação** em todo o ecossistema de nuvem;
- Permite **gerenciar a configuração em escala**;
- Provisiona rapidamente ambientes adicionais (dev, homologação, produção) com base em uma **configuração e um *build* padrão**.

#### Modelos do ARM (*ARM Templates*)
Arquivos em formato **JSON** (*JavaScript Object Notation*) usados para criar e implantar infraestrutura no Azure **sem escrever comandos imperativos de programação**.

**Principais características:**
- **Sintaxe declarativa** — você declara o estado desejado, não o passo a passo;
- **Resultados repetíveis** — múltiplas execuções mantêm o ambiente consistente;
- **Orquestração** — gerencia dependências e implanta recursos em paralelo;
- **Arquivos modulares** — permite reutilizar templates menores;
- **Validação integrada** — verifica erros antes de executar a implantação;
- **Código exportável** — permite exportar o JSON de recursos já criados no Portal.

#### Bicep
Linguagem específica de domínio (**DSL**) da Microsoft que usa **sintaxe declarativa** para implantar recursos **apenas dentro do Azure**. É mais simples, limpa e legível que JSON, sendo compilada automaticamente para um modelo ARM na hora da implantação.

| Ferramenta IaC | Escopo | Formato / Sintaxe |
|---|---|---|
| **ARM Template** | Apenas Azure | **JSON** (declarativo) |
| **Bicep** | Apenas Azure | **DSL própria `.bicep`** (declarativa, compila para ARM JSON) |
| **Terraform** | Multinuvem (Azure, AWS, GCP etc.) | HCL (declarativo) |

---

## 🔧 Passo a Passo (Azure Cloud Shell & Implantação)

### Parte 1 — Abrir e configurar o Azure Cloud Shell
1. No [Portal do Azure](https://portal.azure.com), clique no ícone do **Cloud Shell (`>_`)** na barra superior direita;
2. Escolha o ambiente inicial: **Bash** ou **PowerShell**;
3. **Criar/vincular a Storage Account:** como é necessário ter uma conta de armazenamento para executar comandos com persistência no Cloud Shell, clique em **Criar armazenamento** (ou selecione *Mostrar configurações avançadas* para escolher assinatura, grupo de recursos, região e nome da **Storage Account**);
4. Aguarde a montagem do terminal e do diretório persistente (`clouddrive`).

### Parte 2 — Executar comandos com Azure CLI (`az`) ou PowerShell
Você pode usar o **`az`** diretamente no Bash (ou até mesmo dentro da sessão PowerShell):

```bash
# Verificar a assinatura ativa
az account show

# Listar grupos de recursos existentes
az group list --output table

# Criar um grupo de recursos de teste
az group create --name rg-lab-implantacao --location brazilsouth

# Criar uma conta de armazenamento via CLI
az storage account create \
  --name stlabimplantacao01 \
  --resource-group rg-lab-implantacao \
  --location brazilsouth \
  --sku Standard_LRS
```

Equivalente em **Azure PowerShell** (`Az`):

```powershell
# Listar grupos de recursos
Get-AzResourceGroup

# Criar um grupo de recursos de teste
New-AzResourceGroup -Name "rg-lab-implantacao" -Location "brazilsouth"
```

#### Comandos PowerShell (`Az`) por recurso — exemplo prático com VNet

No Azure, os cmdlets do PowerShell seguem o padrão **`Verbo-AzRecurso`** (ex.: `New-`, `Get-`, `Set-`, `Remove-`). Abaixo está o exemplo completo com **Rede Virtual (`VNet`)** e um guia rápido para outros recursos comuns:

**Exemplo completo — Rede Virtual (`VNet`):**

```powershell
# 1. Definir a sub-rede
$subnetConfig = New-AzVirtualNetworkSubnetConfig `
  -Name "snet-app" `
  -AddressPrefix "10.0.1.0/24"

# 2. Criar a VNet já com a sub-rede
$vnet = New-AzVirtualNetwork `
  -Name "vnet-lab-implantacao" `
  -ResourceGroupName "rg-lab-implantacao" `
  -Location "brazilsouth" `
  -AddressPrefix "10.0.0.0/16" `
  -Subnet $subnetConfig

# 3. Adicionar uma nova sub-rede a uma VNet existente
$vnet = Get-AzVirtualNetwork -Name "vnet-lab-implantacao" -ResourceGroupName "rg-lab-implantacao"
Add-AzVirtualNetworkSubnetConfig -Name "snet-dados" -AddressPrefix "10.0.2.0/24" -VirtualNetwork $vnet | Set-AzVirtualNetwork

# 4. Consultar VNets do grupo de recursos
Get-AzVirtualNetwork -ResourceGroupName "rg-lab-implantacao" | Select-Object Name, Location, AddressSpace

# 5. Remover a VNet
Remove-AzVirtualNetwork -Name "vnet-lab-implantacao" -ResourceGroupName "rg-lab-implantacao" -Force
```

**Resumo rápido de cmdlets PowerShell por recurso:**

| Recurso do Azure | Criar | Consultar / Listar | Remover |
|---|---|---|---|
| **Grupo de Recursos** | `New-AzResourceGroup` | `Get-AzResourceGroup` | `Remove-AzResourceGroup` |
| **Rede Virtual (`VNet`)** | `New-AzVirtualNetwork` | `Get-AzVirtualNetwork` | `Remove-AzVirtualNetwork` |
| **Sub-rede** | `New-AzVirtualNetworkSubnetConfig` / `Add-AzVirtualNetworkSubnetConfig` | `Get-AzVirtualNetworkSubnetConfig` | `Remove-AzVirtualNetworkSubnetConfig` |
| **NSG (Regras de Rede)** | `New-AzNetworkSecurityGroup` | `Get-AzNetworkSecurityGroup` | `Remove-AzNetworkSecurityGroup` |
| **Conta de Armazenamento** | `New-AzStorageAccount` | `Get-AzStorageAccount` | `Remove-AzStorageAccount` |
| **Máquina Virtual (`VM`)** | `New-AzVM` | `Get-AzVM` | `Remove-AzVM` |

> 💡 No Portal do Azure, você também pode consultar a documentação oficial de cada recurso clicando no botão do **Cloud Shell** ou pesquisando `Get-Help <cmdlet> -Examples` dentro do próprio PowerShell.

### Parte 3 — Upload e Download de arquivos no Cloud Shell
Na barra superior do painel do Cloud Shell, clique no ícone **Gerenciar arquivos** (setas de envio/recebimento):
- **Carregar (*Upload*):** selecione um arquivo do seu computador (ex.: `template.json` ou `main.bicep`) e envie para o diretório do Cloud Shell;
- **Baixar (*Download*):** informe o caminho do arquivo dentro do Cloud Shell (ex.: `saida-recursos.json`) para salvá-lo no computador local.

Exemplo de validação/implantação de um **modelo ARM (JSON)** após o *upload*:

```bash
# Validar o template antes de implantar
az deployment group validate \
  --resource-group rg-lab-implantacao \
  --template-file template.json

# Implantar o template no grupo de recursos
az deployment group create \
  --resource-group rg-lab-implantacao \
  --template-file template.json
```

### Parte 4 — Exportar um modelo ARM pelo Portal
1. Abra o grupo de recursos `rg-lab-implantacao` no Portal do Azure;
2. No menu lateral, em **Automação**, clique em **Exportar modelo**;
3. Visualize ou faça download do arquivo **JSON** gerado — útil para reaproveitar a configuração como código (IaC).

### Parte 5 — Limpar os recursos de teste
```bash
# Remove o grupo de recursos e tudo o que foi criado dentro dele
az group delete --name rg-lab-implantacao --yes --no-wait
```

> ⚠️ Atenção: só remova a **Storage Account** criada para o Cloud Shell se não precisar mais manter arquivos/scripts salvos no `clouddrive`.

---

## ⚠️ Dicas Importantes

- O **Azure Cloud Shell** exige uma **Storage Account** ativa para persistir arquivos e configurações — lembre-se de que ela gera um pequeno custo de armazenamento de arquivos enquanto existir.
- Mesmo dentro do modo **PowerShell** do Cloud Shell, você pode rodar comandos **`az`** da Azure CLI.
- Use **Upload/Download** para versionar seus arquivos `.json` e `.bicep` fora do Cloud Shell (ex.: em um repositório Git).
- Sempre execute `az deployment group validate` antes de implantar alterações críticas em ambientes reais.
- Para projetos **exclusivamente no Azure**, prefira **Bicep** em vez de escrever JSON puro manualmente — é mais legível e fácil de manter.

---

## 📚 Recursos Úteis

- [Ferramentas de gerenciamento e implantação no Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-features-tools-manage-deploy-azure-resources/1-introduction)
- [Finalidade do Azure Arc (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-features-tools-manage-deploy-azure-resources/3-describe-purpose-of-azure-arc)
- [O que é Infraestrutura como Código no Azure (Microsoft Learn)](https://learn.microsoft.com/en-us/devops/deliver/what-is-infrastructure-as-code#deploy-iac-on-azure)
- [Documentação do Azure Cloud Shell](https://learn.microsoft.com/pt-br/azure/cloud-shell/overview)
- [Documentação do Bicep](https://learn.microsoft.com/pt-br/azure/azure-resource-manager/bicep/overview)

[⬅ Voltar ao índice](../README.md)
