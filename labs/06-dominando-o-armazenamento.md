# 📘 Laboratório: Microsoft Azure - Dominando o Armazenamento na Azure

## Descrição do Desafio

Este laboratório tem como objetivo praticar e documentar os conceitos de **armazenamento no Microsoft Azure**: contas de armazenamento, serviços de armazenamento, camadas de acesso, opções de redundância e ferramentas de gerenciamento e migração de dados.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Comparar os serviços de armazenamento do Azure;
- Descrever as camadas de acesso e as opções de redundância;
- Descrever as opções de conta de armazenamento e os tipos de armazenamento;
- Identificar ferramentas para mover arquivos (AzCopy, Gerenciador de Armazenamento e Sincronização de Arquivos);
- Descrever as opções de migração (Migrações para Azure e Azure Data Box).

---

## 🧠 Conceitos Aprendidos

### Conta de Armazenamento

- Deve ter um **nome globalmente exclusivo**;
- Fornece acesso à Internet em todo o mundo, por meio de pontos de extremidade públicos;
- Define quais serviços de armazenamento e qual opção de redundância serão usados.

### Serviços de armazenamento do Azure

| Serviço | Descrição |
|---|---|
| **Blob do Azure** | Otimizado para grandes quantidades de dados não estruturados, como texto ou dados binários |
| **Disco do Azure** | Discos para máquinas virtuais, aplicativos e outros serviços |
| **Fila do Azure** | Armazenamento de mensagens (até 64 KB cada) para grandes volumes de mensagens |
| **Arquivos do Azure** | Compartilhamento de arquivos de rede altamente disponível, acessado via protocolo SMB |
| **Tabelas do Azure** | Armazenamento chave/atributo de dados estruturados não relacionais, sem esquema |

### Redundância de armazenamento

Define como os dados são replicados para garantir durabilidade e disponibilidade (por exemplo, dentro de um datacenter, entre zonas ou entre regiões).

### Ferramentas para gerenciar e mover arquivos

- **AzCopy** — utilitário de linha de comando para copiar blobs ou arquivos de/para a conta de armazenamento (sincronização em uma direção);
- **Gerenciador de Armazenamento do Azure** — interface gráfica, semelhante ao Windows Explorer, compatível com Windows, macOS e Linux;
- **Sincronização de Arquivos do Azure** — sincroniza Arquivos do Azure e servidores locais de forma bidirecional; a camada de nuvem mantém os arquivos acessados com frequência no local, liberando espaço.

### Opções de migração

- **Migrações para o Azure** — plataforma unificada de avaliação e migração, com ferramentas integradas e autônomas;
- **Azure Data Box** — dispositivo físico para transferir até 80 TB de dados; útil para mover backups de recuperação de desastre, migrar dados de locais com pouca ou nenhuma conectividade e atender requisitos de conformidade.

---

## 🔧 Passo a Passo

### Parte 1 — Criando a conta de armazenamento

No portal, acesse **Contas de armazenamento** → **Criar** e configure cada aba:

| Aba | O que configurei |
|---|---|
| **Básico** | Assinatura, grupo de recursos, nome (único globalmente) e região. Escolha do **desempenho**: *Standard* (uso geral, discos magnéticos/SSD econômicos) ou *Premium* (baixa latência, para cargas que exigem alto desempenho). Escolha da **redundância**: LRS, ZRS, GRS ou GZRS (veja a tabela abaixo) |
| **Avançado** | **Camada de acesso padrão do blob: Quente (Hot)**, por ser o acesso mais frequente e adequado para testes |
| **Rede** | Acesso público habilitado de todas as redes, pois é um ambiente de **teste** |
| **Proteção de dados** | **Desabilitei a exclusão temporária (soft delete)** de blobs e de contêineres |
| **Criptografia** | Mantive a criptografia em repouso padrão do Azure |
| **Marcas** | Mantive o padrão |
| **Examinar** | Validação das configurações e criação da conta |

> ⚠️ Em ambientes reais, evite rede pública irrestrita e mantenha a exclusão temporária habilitada para proteger contra exclusões acidentais.

**Opções de redundância**

| Sigla | Nome | Como replica |
|---|---|---|
| **LRS** | Armazenamento com redundância local | 3 cópias em um único datacenter |
| **ZRS** | Armazenamento com redundância de zona | 3 cópias em zonas de disponibilidade diferentes da mesma região |
| **GRS** | Armazenamento com redundância geográfica | LRS na região primária + cópia assíncrona em uma região secundária |
| **GZRS** | Redundância de zona + geográfica | ZRS na região primária + cópia em uma região secundária |

**Camadas de acesso do blob:** **Quente (Hot)** para acesso frequente, **Fria (Cool)** para acesso esporádico, **Cold** para acesso raro e **Arquivo (Archive)** para dados quase nunca acessados (recuperação mais lenta e menor custo de armazenamento).

### Parte 2 — Armazenamento de dados da conta

Após criada, o menu **Armazenamento de dados** da conta mostra os serviços disponíveis:

- **Contêineres** — organizam os **blobs** (dados não estruturados);
- **Compartilhamentos de arquivos** — Arquivos do Azure (SMB/NFS);
- **Filas** — mensagens entre componentes da aplicação;
- **Tabelas** — dados estruturados chave/atributo, não relacionais.

**Criando um contêiner:** em **Contêineres** → **+ Contêiner**, defina o nome e o nível de acesso anônimo (mantenha *Privado* sempre que possível) e crie. Depois é possível carregar blobs.

**Tokens de acesso compartilhado (SAS):** permitem dar acesso **delegado e temporário** a recursos da conta sem expor a chave de acesso. Ao gerar o token, define-se as permissões (leitura, escrita, listagem etc.), o período de validade e, opcionalmente, o IP de origem. O resultado é uma URL com o token que pode ser compartilhada com segurança.

### Parte 3 — Compartilhamento de arquivos (Arquivos do Azure)

Em **Compartilhamentos de arquivos** → **+ Compartilhamento de arquivos**:
- Defina o nome;
- Selecione o **protocolo** (SMB ou NFS);
- Selecione a **camada de acesso**;
- **Desabilitei o backup**, pois o ambiente é de teste.

**Mapeando o compartilhamento em uma máquina física:** o SMB usa a porta **445**, que muitos provedores de internet (operadoras) **bloqueiam**. Por isso, o mapeamento direto no computador pessoal pode falhar. A alternativa recomendada é **criar uma máquina virtual no Azure** e mapear o compartilhamento a partir dela (ou usar VPN/ExpressRoute para ter conectividade privada).

### Parte 4 — Ferramentas para gerenciar e mover arquivos

- **AzCopy** — linha de comando para copiar blobs/arquivos de e para a conta (uma direção);
- **Gerenciador de Armazenamento do Azure** — interface gráfica (Windows, macOS e Linux);
- **Sincronização de Arquivos do Azure** — sincroniza servidores locais e Arquivos do Azure nos dois sentidos, com camada de nuvem para liberar espaço local.

### Parte 5 — Migração de dados para o Azure

**Migrações para o Azure (Azure Migrate)** é a plataforma unificada para **descobrir, avaliar e migrar** cargas de trabalho locais. No portal, os objetivos da migração são:

- **Servidores, bancos de dados e aplicativos Web** — descoberta e migração de ambientes completos;
- **Bancos de dados (somente)** — avaliação e migração apenas de bancos locais;
- **Aplicativos Web** — migração de aplicações web;
- **Data Box** — transferência física de grandes volumes de dados.

**Azure Data Box**

Dispositivo físico, robusto e criptografado, enviado pela Microsoft. Você copia os dados nele, devolve o equipamento e a Microsoft os carrega na sua conta de armazenamento. Armazena até **80 TB** por dispositivo (modelo Data Box). Casos de uso:
- Migrar grandes volumes quando a rede seria muito lenta ou cara;
- Locais remotos com conectividade limitada ou inexistente;
- Mover backups de recuperação de desastre para o Azure;
- Exportar dados do Azure para atender requisitos de conformidade/regulatórios.

**Dúvida de estudo: tenho um PostgreSQL local. Como migrar para o Azure? Posso manter os dois sincronizados?**

- **Destino:** o serviço gerenciado equivalente é o **Azure Database for PostgreSQL (Servidor Flexível)**. Também é possível rodar PostgreSQL em uma VM (IaaS), com mais controle e mais administração.
- **Migração offline:** `pg_dump`/`pg_restore` (ou `pg_dumpall`). Simples, mas exige janela de indisponibilidade durante a cópia.
- **Migração online (quase sem indisponibilidade):** o **serviço de migração do Azure para PostgreSQL** (e o Azure Database Migration Service) copia os dados e continua replicando as alterações até o momento do *cutover*, quando a aplicação passa a apontar para o Azure.
- **Posso manter os dois?** Sim, é possível, desde que você configure a replicação. O PostgreSQL oferece **replicação lógica** (publicação/assinatura, ou a extensão `pglogical`), que mantém o banco local e o do Azure sincronizados, em geral **em um sentido** (local → Azure). Sincronização **bidirecional** é mais complexa e exige tratar conflitos de escrita; na prática, define-se um banco como principal e o outro como réplica de leitura. Verifique requisitos de rede (VPN/ExpressRoute ou firewall) e versões compatíveis.

> _Esta dúvida foi pesquisada para estudo; confirme os detalhes na documentação oficial antes de aplicar em produção._

---

## 📚 Recursos Úteis

- [Contas de armazenamento do Azure](https://learn.microsoft.com/training/modules/describe-azure-storage-services/2-accounts)
- [Opções de redundância](https://learn.microsoft.com/training/modules/describe-azure-storage-services/3-redundancy)
- [Serviços de armazenamento do Azure](https://learn.microsoft.com/training/modules/describe-azure-storage-services/4-describe-azure-storage-services)
- [Opções de migração de dados](https://learn.microsoft.com/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options)

[⬅ Voltar ao índice](../README.md)
