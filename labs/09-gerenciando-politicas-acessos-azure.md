# 📘 Laboratório: Microsoft Azure - Gerenciando Políticas em Acessos Azure

## Descrição do Desafio

Este laboratório tem como objetivo explorar as **ferramentas de governança e conformidade disponíveis na plataforma Azure**, simulando o uso de cada uma em um ambiente de teste: **Azure Policy** (atribuição, efeitos e painel de conformidade), **controle de acesso com RBAC**, **bloqueios de recursos** (*Delete* e *Read-only*), **Portal de Confiança do Serviço** e **Microsoft Purview**.

> ℹ️ **Sobre esta documentação:** o roteiro abaixo é uma **simulação guiada**, montada a partir do material do curso e da documentação oficial da Microsoft (Microsoft Learn). Os nomes de recursos são fictícios e os resultados descritos são os comportamentos esperados de cada ferramenta.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Descrever a finalidade do **Azure Policy** e diferenciar seus principais **efeitos** (*Deny*, *Audit*, *Modify*, *Append*, *DeployIfNotExists*, *AuditIfNotExists*);
- Atribuir políticas internas a um escopo e acompanhar o **painel de conformidade**;
- Conceder acesso com **RBAC** seguindo o princípio do menor privilégio;
- Aplicar e testar **bloqueios de recursos** (*Delete* / `CanNotDelete` e *Read-only* / `ReadOnly`);
- Explicar a diferença entre **Azure Policy**, **RBAC** e **bloqueios de recursos**;
- Navegar no **Portal de Confiança do Serviço** e entender o papel do **Microsoft Purview** na governança de dados.

---

## 🧠 Conceitos Aprendidos

### 1. Azure Policy

O **Azure Policy** ajuda a **impor padrões organizacionais e avaliar a conformidade em escala**, garantindo governança e consistência em relação a conformidade regulatória, segurança, custo e gerenciamento.

| Termo | Significado |
|---|---|
| **Definição de política** | A regra em si (ex.: "Locais permitidos"). Escrita em JSON, com uma condição e um efeito |
| **Iniciativa** | Conjunto de definições agrupadas para um objetivo maior (ex.: um padrão regulatório) |
| **Atribuição** | Aplicação de uma política ou iniciativa a um **escopo**: grupo de gerenciamento, assinatura ou grupo de recursos |
| **Exclusão** | Sub-escopo que fica fora da atribuição |
| **Conformidade** | Resultado da avaliação: recursos **Em conformidade** ou **Sem conformidade** |

#### Efeitos das políticas

| Efeito | O que faz | Bloqueia a criação? |
|---|---|---|
| **Deny** | Nega a criação/atualização de recursos fora do padrão | ✅ Sim |
| **Audit** | Permite a ação, mas registra o recurso como **sem conformidade** no log de atividades | ❌ Não |
| **Append** | Acrescenta campos/propriedades à requisição antes de criar o recurso | ❌ Não |
| **Modify** | Adiciona, altera ou remove propriedades e tags; corrige recursos existentes via **tarefa de correção** (exige identidade gerenciada) | ❌ Não |
| **AuditIfNotExists** | Audita se um recurso relacionado (ex.: extensão) não existe | ❌ Não |
| **DeployIfNotExists** | Implanta um recurso relacionado ausente via template; corrige existentes com **tarefa de correção** (exige identidade gerenciada) | ❌ Não |

**Tarefa de correção (*Remediation task*):** *Deny* impede problemas futuros e *Audit* apenas sinaliza. Para **corrigir recursos que já existem**, usa-se *Modify* ou *DeployIfNotExists* com uma tarefa de correção.

---

### 2. Controle de Acesso Baseado em Função (RBAC)

O RBAC define **quem** pode fazer **o quê** e **onde**. Uma atribuição de função combina três elementos: **entidade de segurança** (usuário, grupo, entidade de serviço ou identidade gerenciada) + **definição de função** + **escopo**.

| Função interna | Permissões |
|---|---|
| **Leitor** (*Reader*) | Apenas visualiza os recursos |
| **Colaborador** (*Contributor*) | Gerencia todos os recursos, mas **não** concede acesso a outras pessoas |
| **Proprietário** (*Owner*) | Acesso total, **incluindo** atribuir funções no RBAC |
| **Administrador de Acesso do Usuário** | Gerencia apenas o acesso (atribuições de função) |

Os escopos são hierárquicos e herdados: **Grupo de gerenciamento → Assinatura → Grupo de recursos → Recurso**.

---

### 3. Bloqueios de Recursos (*Resource Locks*)

Protegem recursos contra **exclusão ou modificação acidental** e podem ser aplicados na **assinatura**, no **grupo de recursos** ou em um **recurso individual**.

| Tipo no portal | Nome na CLI/API | Ler | Atualizar | Excluir |
|---|---|---|---|---|
| **Excluir** (*Delete*) | `CanNotDelete` | ✅ | ✅ | ❌ |
| **Somente leitura** (*Read-only*) | `ReadOnly` | ✅ | ❌ | ❌ |

**Regras importantes:**
- **Herança:** um bloqueio no escopo pai vale para todos os recursos filhos, inclusive os criados depois;
- **Precedência:** o bloqueio **mais restritivo** prevalece;
- **Sobrepõe o RBAC:** até um **Proprietário** precisa remover o bloqueio antes de excluir/alterar o recurso;
- **Plano de controle vs. plano de dados:** bloqueios atuam nas operações de gerenciamento (criar, alterar, excluir o recurso). Em geral **não** impedem operações de dados, como gravar blobs em um contêiner;
- Para criar ou remover bloqueios é preciso ter acesso a `Microsoft.Authorization/locks/*` (ex.: **Proprietário** ou **Administrador de Acesso do Usuário**).

---

### 4. Policy x RBAC x Bloqueios

| Ferramenta | Pergunta que responde | Exemplo |
|---|---|---|
| **RBAC** | *Quem* pode agir sobre os recursos? | Equipe de suporte com função **Leitor** |
| **Azure Policy** | *Como* os recursos devem ser configurados? | Só permitir recursos em `Brazil South` e `East US` |
| **Bloqueio de recurso** | O recurso pode ser **excluído ou alterado**? | Banco de produção com bloqueio **Excluir** |

---

### 5. Azure Blueprints (situação atual)

O **Azure Blueprints** reunia, em um pacote reutilizável, templates ARM, políticas, atribuições de função e bloqueios.

> ⚠️ **Em desativação:** a Microsoft está aposentando o Azure Blueprints (Preview) em fases. Desde **31/07/2026** não é possível criar novas definições, e a desativação completa ocorre em **31/01/2027**. Os substitutos recomendados são **Template Specs** (armazenar e versionar templates ARM/Bicep) e **Deployment Stacks** (gerenciar o ciclo de vida dos recursos, com *Deny Settings* no lugar dos bloqueios do blueprint), mantendo o **Azure Policy** como camada de governança.

---

### 6. Portal de Confiança do Serviço (*Service Trust Portal*)

Portal público da Microsoft (`servicetrust.microsoft.com`) com informações de **segurança, privacidade e conformidade** dos serviços de nuvem (Azure, Microsoft 365 e Dynamics 365):
- **Relatórios de auditoria** independentes (ex.: **SOC 1**, **SOC 2**, **ISO/IEC 27001**, **FedRAMP**) que podem ser baixados para apresentar a auditores;
- **Documentos e recursos de conformidade**, como materiais sobre **LGPD/GDPR**, proteção de dados e avaliação de risco;
- Parte do conteúdo exige login com uma conta organizacional do Microsoft Entra.

---

### 7. Microsoft Purview

Família de soluções de **governança, risco e conformidade de dados**, com visão unificada de dados **locais, multinuvem e SaaS**.
- **Descoberta de dados automatizada** (*Data Map*: mapeia onde os dados estão);
- **Classificação de dados confidenciais** (ex.: CPF, cartão de crédito);
- **Linhagem de dados de ponta a ponta** (de onde o dado vem e para onde vai);
- **Gerenciador de Conformidade** (*Compliance Manager*): traduz regulamentações em avaliações e **ações de melhoria**, gerando uma **pontuação de conformidade**. Essa pontuação mede o progresso interno da organização e **não** é uma certificação.

---

## 🔧 Passo a Passo (Simulação no Portal Azure)

**Cenário:** uma empresa quer garantir que os recursos de teste fiquem somente em regiões aprovadas, sejam identificados por tags, tenham acesso restrito e não sejam excluídos por engano.

| Item | Valor usado na simulação |
|---|---|
| Grupo de recursos | `rg-lab-governanca` |
| Região | `Brazil South` |
| Tag do grupo | `Ambiente: Laboratorio` |
| Recurso de teste | Conta de armazenamento `stlabgovernanca01` |

### Parte 1 — Preparar o ambiente
1. No portal, acesse **Grupos de recursos** → **Criar**;
2. Informe a assinatura, o nome `rg-lab-governanca` e a região `Brazil South`;
3. Na aba **Marcas**, adicione `Ambiente: Laboratorio`;
4. Clique em **Revisar + criar** → **Criar**.

### Parte 2 — Azure Policy: restringir regiões (efeito *Deny*)
1. Pesquise por **Policy** → menu **Criação** → **Atribuições** → **Atribuir política**;
2. Na aba **Básico**:
   - **Escopo:** assinatura → grupo de recursos `rg-lab-governanca`;
   - **Definição de política:** pesquise e selecione a política interna **Locais permitidos** (*Allowed locations*);
   - **Nome da atribuição:** `Restringir regioes - laboratorio`;
3. Na aba **Parâmetros**, selecione os locais permitidos: `Brazil South` e `East US`;
4. Em **Mensagens de não conformidade**, informe: *"Recursos de laboratório só podem ser criados em Brazil South ou East US."*;
5. **Revisar + criar** → **Criar**.

**Teste:** tentar criar uma conta de armazenamento no grupo `rg-lab-governanca` na região `West Europe`.

**Resultado esperado:** a validação falha com o erro `RequestDisallowedByPolicy`, mostrando o nome da atribuição e a mensagem de não conformidade. Ao repetir a criação em `Brazil South`, a conta `stlabgovernanca01` é criada normalmente.

### Parte 3 — Azure Policy: padronizar tags (efeito *Modify* + correção)
1. Em **Policy** → **Atribuir política**, escolha a política interna **Herdar uma marca do grupo de recursos se ausente** (*Inherit a tag from the resource group if missing*);
2. **Escopo:** `rg-lab-governanca`; **Parâmetro (nome da marca):** `Ambiente`;
3. Na aba **Correção**, marque **Criar uma tarefa de correção** e mantenha a **identidade gerenciada atribuída pelo sistema** (necessária para o efeito *Modify*);
4. **Revisar + criar** → **Criar**.

**Resultado esperado:** recursos novos recebem automaticamente a tag `Ambiente: Laboratorio`. A tarefa de correção aplica a tag aos recursos que **já existiam** sem ela.

> 💡 Alternativa mais rígida: a política **Exigir uma marca em recursos** (*Require a tag on resources*) usa o efeito *Deny* e bloqueia a criação de recursos sem a tag.

### Parte 4 — Verificar a conformidade
1. Em **Policy** → **Conformidade**, localize as atribuições criadas;
2. Observe o **estado de conformidade** e o percentual de recursos em conformidade;
3. Clique em uma atribuição para ver, na aba **Conformidade do recurso**, quais recursos estão **Sem conformidade** e por quê.

**Resultado esperado:** após alguns minutos da atribuição (tempo do ciclo de avaliação), o painel mostra os recursos avaliados. Recursos criados antes da política e fora do padrão aparecem como **Sem conformidade** até serem corrigidos.

### Parte 5 — RBAC: conceder acesso com menor privilégio
1. Abra `rg-lab-governanca` → **Controle de acesso (IAM)** → **Adicionar** → **Adicionar atribuição de função**;
2. Aba **Função:** selecione **Leitor**;
3. Aba **Membros:** **Usuário, grupo ou entidade de serviço** → **Selecionar membros** → escolha um usuário ou grupo de teste;
4. **Revisar + atribuir**.
5. Na mesma tela, use **Verificar acesso** para confirmar as funções efetivas do usuário.

**Resultado esperado:** o usuário consegue **visualizar** os recursos do grupo, mas qualquer tentativa de criar, alterar ou excluir é negada com erro de autorização (`AuthorizationFailed`).

### Parte 6 — Bloqueios de recursos
**6.1 Bloqueio *Excluir* (`CanNotDelete`)**
1. Abra `rg-lab-governanca` → **Configurações** → **Bloqueios** → **Adicionar**;
2. **Nome:** `lock-nao-excluir`; **Tipo:** **Excluir**; **Observações:** *"Protege o laboratório contra exclusão acidental"*;
3. **OK**.

**Teste:** tentar excluir a conta `stlabgovernanca01` (ou o próprio grupo de recursos).
**Resultado esperado:** a operação falha com o erro `ScopeLocked`. Alterar configurações da conta continua permitido.

**6.2 Bloqueio *Somente leitura* (`ReadOnly`)**
1. Edite o bloqueio e altere o tipo para **Somente leitura** (ou crie `lock-somente-leitura`);
2. **Teste:** tentar alterar a camada de acesso padrão da conta de armazenamento ou adicionar uma tag.

**Resultado esperado:** a alteração é bloqueada (`ScopeLocked`), mesmo para quem tem função **Proprietário**. Efeitos colaterais a observar: em uma conta de armazenamento, o bloqueio *Somente leitura* também impede **listar as chaves de acesso**, o que pode afetar aplicações que dependem delas.

**6.3 Remover os bloqueios**
- Em **Bloqueios**, clique em **Excluir** em cada bloqueio. Só depois disso é possível limpar o ambiente.

### Parte 7 — Portal de Confiança do Serviço
1. Acesse `https://servicetrust.microsoft.com` e entre com uma conta organizacional;
2. Navegue até **Relatórios de auditoria** e filtre por serviço (**Azure**) e padrão (ex.: **ISO/IEC 27001** ou **SOC 2**);
3. Explore a área de **recursos de privacidade/regulamentações** (ex.: LGPD/GDPR).

**Resultado esperado:** acesso aos relatórios de auditoria independentes que comprovam os controles da Microsoft, úteis para responder questionários de segurança e auditorias.

### Parte 8 — Microsoft Purview
1. Acesse o **portal do Microsoft Purview** (`https://purview.microsoft.com`);
2. Explore as áreas principais:
   - **Mapa de Dados** (*Data Map*): registrar fontes de dados (ex.: a conta de armazenamento) e executar uma verificação;
   - **Classificações:** ver tipos de dados confidenciais detectados;
   - **Linhagem:** visualizar o fluxo dos dados entre origens e destinos;
   - **Gerenciador de Conformidade:** consultar a pontuação de conformidade e as ações de melhoria.

**Resultado esperado:** visão unificada de onde estão os dados, quais são sensíveis e qual a situação de conformidade da organização.

### Parte 9 — Limpar o ambiente
1. Confirme que **não há bloqueios** ativos;
2. Em **Policy** → **Atribuições**, exclua as atribuições do laboratório;
3. Exclua o grupo de recursos `rg-lab-governanca`.

---

## ⚠️ Dicas Importantes

- Comece políticas novas com o efeito **Audit** para medir o impacto e só depois mude para **Deny**.
- Atribua políticas e funções **no escopo mais alto que faça sentido** (ex.: grupo de gerenciamento) para herdar a governança, e use **exclusões** com moderação.
- **Bloqueios não substituem o RBAC:** use RBAC para controlar quem acessa e bloqueios como proteção extra em recursos críticos.
- Bloqueios *Somente leitura* podem quebrar operações que parecem "leitura" mas são `POST` (ex.: listar chaves). Teste antes de aplicar em produção.
- Para recursos criados antes da política, lembre-se das **tarefas de correção**.
- Não use **Azure Blueprints** em projetos novos: prefira **Template Specs**, **Deployment Stacks** e **Azure Policy**.

---

## 📚 Recursos Úteis

- [Azure Policy — finalidade (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-of-azure-policy)
- [Bloqueios de recursos — finalidade (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-of-resource-locks)
- [Início rápido: criar uma atribuição de política no portal](https://learn.microsoft.com/azure/governance/policy/assign-policy-portal)
- [Efeitos do Azure Policy](https://learn.microsoft.com/azure/governance/policy/concepts/effects)
- [Corrigir recursos sem conformidade (tarefas de correção)](https://learn.microsoft.com/azure/governance/policy/how-to/remediate-resources)
- [Bloquear recursos para evitar alterações inesperadas](https://learn.microsoft.com/azure/azure-resource-manager/management/lock-resources)
- [Atribuir funções do Azure usando o portal](https://learn.microsoft.com/azure/role-based-access-control/role-assignments-portal)
- [Portal de Confiança do Serviço](https://servicetrust.microsoft.com)
- [Microsoft Purview](https://learn.microsoft.com/en-us/purview/purview)

[⬅ Voltar ao índice](../README.md)
