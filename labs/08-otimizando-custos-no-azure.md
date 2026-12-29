# 📘 Laboratório: Microsoft Azure - Otimizando Custos no Azure

## Descrição do Desafio

Este laboratório tem como objetivo explorar e documentar as **estratégias, ferramentas e boas práticas de planejamento e otimização de custos no Microsoft Azure**, cobrindo o **levantamento de orçamento para migração *on-premises* → nuvem**, os **3 passos da Calculadora de TCO**, **3 simulações práticas na Calculadora de Preços do Azure** (com servidor, banco de dados, armazenamento e rede), o papel do **Software Assurance / Benefício Híbrido do Azure (AHB)**, a **simulação e categorias de Máquinas Virtuais Linux** e as **recomendações de melhoria do Azure Advisor**.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Compreender a importância de levantar **custos e orçamento antes da migração** para evitar surpresas financeiras e pedidos de *rollback*;
- Explicar os **3 passos da Calculadora de TCO** (*Definir cargas de trabalho*, *Ajustar suposições* e *Exibir relatório*) e como realizar estimativas atuais na **Calculadora de Preços do Azure**;
- Descrever como o **Software Assurance** e o **Benefício Híbrido do Azure (AHB)** reduzem drasticamente o custo de licenciamento de **Windows Server** e **SQL Server**;
- Comparar **3 cenários reais de simulação** envolvendo computação (VMs), banco de dados (Azure SQL), armazenamento (Storage Account com LRS vs. GRS) e rede (Largura de Banda);
- Diferenciar as **categorias de Máquinas Virtuais** no Azure e analisar modelos de cobrança (*Pago conforme o uso*, *Planos de Economia de 1 e 3 anos* e *Spot*);
- Utilizar as **recomendações do Azure Advisor** no Portal do Azure para otimização contínua de custos.

---

## 🧠 Conceitos Aprendidos

### 1. Planejamento de Custos: *On-Premises* para a Nuvem e Risco de *Rollback*

Ao migrar uma infraestrutura local (*on-premises*) para a nuvem, levantar previamente os custos operacionais (OpEx) e o orçamento total é uma etapa crítica de governança.

- **Por que simular antes de migrar?** Se os custos em nuvem não forem estimados com precisão (considerando computação 24x7, redundância de armazenamento, licenciamento e tráfego de saída), a fatura mensal pode superar o orçamento aprovado pela diretoria — levando a empresa a solicitar um ***rollback*** (retorno da carga de trabalho para o ambiente *on-premises*), gerando retrabalho e desperdício de investimento.
- **Calculadora de TCO (*Total Cost of Ownership*) vs. Calculadora de Preços:**
  - A **Calculadora de TCO** foi projetada para comparar o custo total de propriedade do ambiente local (energia, refrigeração, espaço físico, mão de obra, hardware) com o Azure, estruturada em **3 passos**:
    1. **Definir suas cargas de trabalho:** informar servidores, bancos de dados, armazenamento e largura de banda de rede do ambiente local;
    2. **Ajustar suposições:** configurar moeda, cobertura do **Software Assurance**, redundância geográfica (**GRS**) e custos operacionais de energia/TI;
    3. **Exibir relatório:** visualizar o comparativo de economia estimada em até 5 anos entre o ambiente local e o Azure.
  - > **Nota de atualização:** A Microsoft descontinuou a versão pública avulsa da Calculadora de TCO, direcionando análises de TCO/ROI completas para o **Azure Migrate (Business Case)** no Portal do Azure e mantendo a **Calculadora de Preços do Azure** (`azure.microsoft.com/pt-br/pricing/calculator/`) para simulações públicas detalhadas.

---

### 2. Software Assurance e Benefício Híbrido do Azure (AHB)

O **Software Assurance (SA)** é um programa de benefícios de licenciamento da Microsoft para clientes com contratos corporativos. Quando ativo para **Windows Server** ou **SQL Server**, ele habilita o **Benefício Híbrido do Azure (*Azure Hybrid Benefit — AHB*)**.

**Como funciona na prática:**
- Permite **reaproveitar licenças locais existentes** (com Software Assurance ativo) ao executar máquinas virtuais Windows ou instâncias do Azure SQL na nuvem;
- Em vez de pagar pelo pacote completo (*computação + licença*), a empresa paga **apenas pela infraestrutura de computação**;
- Pode gerar **economia de até 40% em Máquinas Virtuais** e, quando combinado com **Instâncias Reservadas ou Planos de Economia**, a redução total pode chegar a **até 82%** em relação ao preço padrão *Pay-As-You-Go*.

---

### 3. Categorias de Máquinas Virtuais no Azure

Ao dimensionar servidores na nuvem, o Azure organiza suas séries de Máquinas Virtuais em **categorias especializadas**, permitindo escolher o equilíbrio ideal entre vCPU, memória RAM, disco e aceleradores:

| Categoria | Características Principais | Casos de Uso Típicos |
|---|---|---|
| **Uso geral** (*General purpose*) | Relação equilibrada entre CPU e memória (ex.: séries **B**, **D**, **DC**) | Servidores web, ambientes de dev/teste, bancos de dados de pequeno e médio porte |
| **Computação otimizada** (*Compute optimized*) | Alta proporção de CPU para memória (ex.: série **F**) | Servidores de aplicativos de alto tráfego, processamento em lote, jogos, APIs |
| **Memória otimizada** (*Memory optimized*) | Alta proporção de memória RAM para CPU (ex.: séries **E**, **M**) | Bancos de dados relacionais pesados, caches em memória (Redis), SAP HANA, BI |
| **Armazenamento otimizado** (*Storage optimized*) | Alto throughput de disco e IOPS com armazenamento NVMe local (ex.: série **L**) | Big Data, bancos NoSQL (Cassandra, MongoDB), data warehousing |
| **GPU** | Placas gráficas dedicadas (NVIDIA / AMD) (ex.: séries **N**) | Treinamento e inferência de IA/ML, renderização gráfica, virtualização pesada |
| **Computação de alto desempenho** (*HPC*) | CPUs mais rápidas com rede de altíssima largura de banda/baixa latência (InfiniBand) (ex.: série **H**) | Simulações científicas, dinâmica de fluidos, modelagem financeira complexa |

---

### 4. Azure Advisor (*Advisor Recommendations*)

No **Portal do Azure**, o **Azure Advisor** é um consultor digital gratuito que analisa continuamente a telemetria e a configuração dos recursos implantados e gera **recomendações práticas** em cinco pilares (incluindo **Custo**).

**Principais recomendações de otimização de custos no Azure Advisor:**
- **Redimensionamento ou desligamento de VMs subutilizadas:** identifica máquinas virtuais com baixo uso de CPU/rede e sugere reduzir o tamanho (*right-sizing*) ou desligá-las fora do horário comercial;
- **Compra de Instâncias Reservadas ou Planos de Economia:** analisa o histórico de uso contínuo e indica quanto pode ser economizado ao migrar de *Pago conforme o uso* para compromissos de 1 ou 3 anos;
- **Eliminação de recursos órfãos:** alerta sobre discos gerenciados não anexados e endereços IP públicos ociosos que continuam gerando cobrança;
- **Otimização de bancos de dados Azure SQL:** sugere consolidação em *pools elásticos* ou redução de vCores ociosos.

---

## 🛠️ Passo a Passo do Laboratório

### Parte 1: 3 Simulações na Calculadora de Preços do Azure

Acessando a [Calculadora de Preços do Azure](https://azure.microsoft.com/pt-br/pricing/calculator/), foram configurados os 4 pilares da infraestrutura (**Servidor/VM**, **Banco de Dados**, **Armazenamento** e **Rede/Largura de Banda**) na região **Sul do Brasil (`Brazil South`)** e moeda **Real (`BRL — R$`)** em **3 cenários distintos**:

#### 🔹 Simulação 1 — Cenário Base (*Pago Conforme o Uso* / Sem Software Assurance)
- **Máquinas Virtuais:** `5` x `D2s v3` (2 vCPUs, 8 GB RAM), Windows, 730 h/mês, *Pago conforme o uso*, Licença incluída (`R$ 5.377,75/mês`);
- **Contas de Armazenamento:** `20 TB` (Uso geral v2, camada Quente/Hot, redundância `LRS`) (`R$ 3.927,64/mês`);
- **Banco de Dados SQL do Azure:** Banco único, vCore, Propósito geral, `1–2 vCore`, `5 GB`, Licença Pré-pago (`R$ 3.343,64/mês`);
- **Largura de Banda:** Saída da Internet, `25 GB`, Sul do Brasil (`R$ 0,00/mês`).
- **Total Mensal:** **`R$ 12.649,04`** | **Total Anual:** **`R$ 151.788,44`**

![Simulação 1 - Cenário Base na Calculadora de Preços do Azure](images/08-otimizando-custos-no-azure/simulacao-1-cenario-base.png)

---

#### 🔹 Simulação 2 — Cenário Otimizado (Com Software Assurance / Benefício Híbrido + Plano de Economia)
Mantendo exatamente a mesma capacidade da Simulação 1, mas aplicando **Software Assurance (Benefício Híbrido do Azure — AHB)** e compromisso de **1 ano** (Plano de Economia nas VMs e Reserva de 1 ano no SQL):
- **Máquinas Virtuais:** `5` x `D2s v3`, Windows com **AHB** + **Plano de economia de 1 ano** (`R$ 2.589,04/mês` — redução de **51,9%**);
- **Contas de Armazenamento:** `20 TB`, camada Quente/Hot, `LRS` (`R$ 3.927,64/mês`);
- **Banco de Dados SQL do Azure:** `1–2 vCore`, `5 GB`, com **AHB** + **Reserva de 1 ano** (`R$ 1.619,64/mês` — redução de **51,6%**);
- **Largura de Banda:** `25 GB` (`R$ 0,00/mês`).
- **Total Mensal:** **`R$ 8.136,31`** | **Total Anual:** **`R$ 97.635,76`** *(economia de **R$ 4.512,73/mês** ou **35,7%** sobre o cenário base)*

![Simulação 2 - Cenário Otimizado com AHB e Plano de Economia](images/08-otimizando-custos-no-azure/simulacao-2-beneficio-hibrido-ahb.png)

---

#### 🔹 Simulação 3 — Cenário Corporativo Escalado (Maior Capacidade + Redundância Geográfica GRS)
Simulando a expansão do ambiente com alta disponibilidade geográfica no armazenamento:
- **Máquinas Virtuais:** `10` x `D4s v3` (4 vCPUs, 16 GB RAM), Windows com **AHB** + **Plano de economia de 1 ano** (`R$ 10.356,14/mês`);
- **Contas de Armazenamento:** `50 TB`, camada Quente/Hot, redundância **`GRS`** (replicação geográfica) (`R$ 20.422,15/mês`);
- **Banco de Dados SQL do Azure:** `1–4 vCore`, `100 GB`, com **AHB** + **Reserva de 1 ano** (`R$ 3.389,34/mês`);
- **Largura de Banda:** `100 GB` (`R$ 0,00/mês`).
- **Total Mensal:** **`R$ 34.167,63`** | **Total Anual:** **`R$ 410.011,59`**

![Simulação 3 - Cenário Corporativo Escalado com GRS](images/08-otimizando-custos-no-azure/simulacao-3-corporativo-grs.png)

---

### 📊 Relatório Comparativo das 3 Simulações

| Componente | Simulação 1 (Base PAYG) | Simulação 2 (Otimizada AHB + 1 ano) | Simulação 3 (Escalada + GRS) |
|---|---|---|---|
| **Servidores (VMs Windows)** | 5x D2s v3 (Lic. incluída) — `R$ 5.377,75` | 5x D2s v3 (AHB + 1 ano) — `R$ 2.589,04` | 10x D4s v3 (AHB + 1 ano) — `R$ 10.356,14` |
| **Banco de Dados (Azure SQL)** | 2 vCores, 5 GB (Pré-pago) — `R$ 3.343,64` | 2 vCores, 5 GB (AHB + 1 ano) — `R$ 1.619,64` | 4 vCores, 100 GB (AHB + 1 ano) — `R$ 3.389,34` |
| **Armazenamento (Storage)** | 20 TB Hot, LRS — `R$ 3.927,64` | 20 TB Hot, LRS — `R$ 3.927,64` | 50 TB Hot, **GRS** — `R$ 20.422,15` |
| **Rede (Largura de Banda)** | 25 GB — `R$ 0,00` | 25 GB — `R$ 0,00` | 100 GB — `R$ 0,00` |
| **Total Mensal Estimado** | **`R$ 12.649,04`** | **`R$ 8.136,31`** | **`R$ 34.167,63`** |
| **Total Anual Estimado** | **`R$ 151.788,44`** | **`R$ 97.635,76`** | **`R$ 410.011,59`** |

**Principais conclusões do relatório:**
1. Apenas ativando o **Software Assurance (Benefício Híbrido do Azure)** e planos de compromisso de 1 ano (Simulação 1 → Simulação 2), a empresa reduz o orçamento anual de **`R$ 151.788,44`** para **`R$ 97.635,76`** (**economia de `R$ 54.152,68/ano`**) sem perder capacidade computacional.
2. Na Simulação 3, observa-se que o armazenamento com redundância geográfica (**GRS**) em grandes volumes (`50 TB`) representa quase **60% do custo mensal** (`R$ 20.422,15`), reforçando a importância de avaliar camadas de acesso (*Cool* / *Archive*) e políticas de ciclo de vida para dados frios.

---

### Parte 2: Simulação de Máquina Virtual Linux (Preços por Categoria e Modelo de Economia)

Acessando a página oficial de [Preços – Máquinas Virtuais do Linux](https://azure.microsoft.com/pt-br/pricing/details/virtual-machines/linux/), configuramos os filtros:
- **Sistema Operacional/Software:** `Ubuntu`
- **Categoria:** `Uso geral` | **Série de VMs:** `Série BSV2`
- **Região:** `East US` | **Moeda:** `Brasil – Real – BRL (R$)` (`1 USD = 5.87 BRL`)
- **Exibir preços por:** `Mês` | **Modelo de comparação:** `Plano de economia (1 e 3 anos)`

![Filtros configurados na página de Preços de VMs Linux](images/08-otimizando-custos-no-azure/vm-linux-filtros-brl.png)

#### Valores observados na tabela (`Série Bs v2 — última geração`):

| Instância | vCPU(s) | RAM | Pago conforme o uso | Plano de economia 1 ano | Plano de economia 3 anos | Spot |
|---|---|---|---|---|---|---|
| **B2ts v2** | 2 | 1 GiB | R$ 44,5647/mês | R$ 29,8669/mês (~32%) | R$ 20,0541/mês (~54%) | R$ 40,1082/mês (~9%) |
| **B2ls v2** | 2 | 4 GiB | R$ 178,2586/mês | R$ 119,4247/mês (~33%) | R$ 80,2164/mês (~54%) | R$ 160,4328/mês (~9%) |
| **B2s v2** | 2 | 8 GiB | R$ 356,5173/mês | R$ 238,8494/mês (~33%) | R$ 160,4328/mês (~54%) | R$ 320,8656/mês (~9%) |
| **B4ls v2** | 4 | 8 GiB | R$ 629,9043/mês | R$ 422,0359/mês (~33%) | R$ 283,4570/mês (~54%) | R$ 566,9139/mês (~9%) |
| **B4s v2** | 4 | 16 GiB | R$ 711,3205/mês | R$ 476,5848/mês (~33%) | R$ 320,0942/mês (~55%) | R$ 640,1885/mês (~10%) |
| **B8s v2** | 8 | 32 GiB | R$ 1.426,9261/mês | R$ 956,0405/mês (~33%) | R$ 642,1168/mês (~55%) | R$ 1.284,2335/mês (~9%) |

![Tabela de descontos de VMs Linux - Plano de Economia e Spot](images/08-otimizando-custos-no-azure/vm-linux-tabela-descontos.png)

---

## 🔗 Recursos Úteis

- [Calculadora de Preços do Microsoft Azure](https://azure.microsoft.com/pt-br/pricing/calculator/)
- [Preços – Máquinas Virtuais do Linux | Microsoft Azure](https://azure.microsoft.com/pt-br/pricing/details/virtual-machines/linux/)
- [Entendendo o TCO e Business Case no Azure (Microsoft FinOps Blog)](https://techcommunity.microsoft.com/blog/finopsblog/understanding-the-total-cost-of-ownership/4419195/)
- [Documentação do Azure Advisor — Recomendações de Custo](https://learn.microsoft.com/pt-br/azure/advisor/advisor-cost-recommendations)
- [Benefício Híbrido do Azure (Software Assurance)](https://azure.microsoft.com/pt-br/pricing/hybrid-benefit/)
