# 📘 Laboratório: Microsoft Azure - Entendendo sobre Segurança e Identidade na Azure

## Descrição do Desafio

Este laboratório tem como objetivo explorar e documentar as **práticas recomendadas para proteger recursos na nuvem Microsoft Azure**, cobrindo **gestão e controle de usuários**, **Microsoft Entra ID**, **métodos de autenticação e Acesso Condicional**, **modelos de segurança (Zero Trust e Defesa em Profundidade)** e o **monitoramento de segurança dos recursos com o Microsoft Defender para Nuvem**.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Descrever os serviços de diretório no Azure, incluindo **Microsoft Entra ID** e **Microsoft Entra Domain Services**;
- Diferenciar **autenticação** de **autorização** e descrever métodos de autenticação (**SSO**, **MFA** e sem senha);
- Explicar como funciona a **gestão e controle de usuários** (internos, externos B2B/B2C, convidados e grupos);
- Descrever o **Acesso Condicional do Entra** e o **Controle de Acesso Baseado em Função (RBAC)**;
- Compreender os conceitos de **Confiança Zero (Zero Trust)** e **Defesa em Profundidade (Proteção Completa)**;
- Descrever o papel do **Microsoft Defender para Nuvem** no monitoramento e na proteção dos recursos Azure.

---

## 🧠 Conceitos Aprendidos

### 1. Microsoft Entra ID (antigo Azure AD)

O **Microsoft Entra ID** é o serviço de gerenciamento de identidades e acesso (IAM) baseado em nuvem do Microsoft Azure. Ele centraliza o controle de quem pode entrar e o que pode acessar.

**Principais recursos:**
- **Autenticação:** valida a identidade de funcionários, serviços e aplicações que acessam os recursos;
- **Logon único (SSO):** permite acessar vários aplicativos e serviços com uma única credencial;
- **Gerenciamento de aplicativos:** controla o acesso a apps SaaS, corporativos e próprios;
- **Gerenciamento de dispositivos:** integra e aplica políticas em dispositivos corporativos ou pessoais;
- **Negócios para Negócios (B2B):** colaboração segura com parceiros e usuários externos.

#### Microsoft Entra Domain Services

Serviço gerenciado que oferece **domínio na nuvem** (ingresso em domínio, política de grupo, LDAP e autenticação Kerberos/NTLM) **sem precisar gerenciar controladores de domínio**.
- Útil para executar **aplicativos herdados (legados)** que não suportam padrões modernos de autenticação;
- **Sincroniza automaticamente** a partir do Microsoft Entra ID.

---

### 2. Autenticação vs. Autorização e Métodos de Autenticação

| Conceito | Pergunta que responde | O que faz |
|---|---|---|
| **Autenticação** | *Quem é você?* | Identifica a pessoa ou serviço solicitando credenciais legítimas. É a base do controle de acesso |
| **Autorização** | *O que você pode fazer?* | Determina o nível de acesso do usuário/serviço autenticado: quais dados pode acessar e quais ações pode executar |

#### Métodos de autenticação no Azure
- **SSO (Logon Único):** o usuário faz login uma vez e acessa diversos aplicativos autorizados, reduzindo fadiga de senhas;
- **MFA (Autenticação Multifator):** exige **dois ou mais elementos** para validar o login, combinando:
  - **Algo que você sabe** (ex.: senha, PIN);
  - **Algo que você possui** (ex.: celular com app autenticador, token físico);
  - **Algo que você é** (ex.: biometria facial ou impressão digital).
- **Sem senha (Passwordless):** substitui a senha por fatores mais fortes, como Windows Hello para Empresas, aplicativo Microsoft Authenticator ou chaves FIDO2.

---

### 3. Gestão e Controle de Usuários

Uma boa gestão de usuários evita privilégios excessivos, contas órfãs e acessos indevidos.

#### Tipos de identidades
- **Usuários internos:** contas de colaboradores criadas diretamente no Microsoft Entra ID ou sincronizadas de um Active Directory local;
- **Identidades externas e acesso de convidado (Microsoft Entra External ID):**
  - **B2B (Business-to-Business):** parceiros e fornecedores externos acessam recursos compartilhados usando suas próprias credenciais (conta de convidado), sem precisar criar senhas adicionais;
  - **B2C (Business-to-Customer):** voltado para aplicativos voltados ao consumidor final, permitindo cadastro e login com contas sociais ou e-mail pessoal.

#### Controle de Acesso Baseado em Função (RBAC)
O **Azure RBAC** oferece gerenciamento de acesso de **granularidade fina** sobre os recursos do Azure:
- Permite dividir responsabilidades entre equipes;
- Aplica o **princípio do menor privilégio** (conceder apenas o acesso estritamente necessário para o trabalho);
- Controla quem pode acessar o portal do Azure e executar ações em cada escopo:
  - **Grupo de gerenciamento** → **Assinatura** → **Grupo de recursos** → **Recurso individual**.

**Boas práticas de gestão:**
- Atribuir funções a **grupos**, e não diretamente a usuários individuais;
- Usar funções internas (*Leitor*, *Colaborador*, *Proprietário*) com cautela — evitar *Proprietário* no dia a dia;
- Revisar periodicamente acessos ativos e remover contas de ex-colaboradores ou convidados inativos.

---

### 4. Acesso Condicional do Microsoft Entra

O **Acesso Condicional** funciona como um motor de decisão (**se → então**) que **reúne sinais, toma decisões e impõe políticas organizacionais** antes de liberar o acesso.

**Principais sinais analisados:**
- **Associação de usuário ou grupo** (ex.: equipe de TI, administradores, convidados);
- **Local do IP** (ex.: rede corporativa vs. país/IP desconhecido);
- **Dispositivo** (ex.: gerenciado/em conformidade vs. pessoal);
- **Aplicativo** acessado (ex.: portal do Azure, e-mail, sistema crítico);
- **Detecção de risco** em tempo real (login suspeito ou comportamento anômalo).

Com base nesses sinais, a política pode **permitir acesso**, **exigir MFA**, **exigir dispositivo em conformidade** ou **bloquear o acesso**.

---

### 5. Modelos de Segurança: Confiança Zero e Defesa em Profundidade

#### Confiança Zero (Zero Trust)
Modelo que abandona a ideia de "confiar automaticamente em quem está dentro da rede". Baseia-se em três princípios:
1. **Verificar explicitamente** (sempre autenticar e autorizar com base em todos os sinais disponíveis);
2. **Usar acesso com privilégio mínimo** (limitar acessos com Just-in-Time / RBAC);
3. **Assumir violação** (segmentar, criptografar ponta a ponta e monitorar continuamente para reduzir o impacto).

#### Defesa em Profundidade (Proteção Completa)
Abordagem **em camadas** para proteger sistemas. Se uma camada for comprometida, as demais contêm o ataque:

| Camada | Foco principal |
|---|---|
| **1. Segurança física** | Controle de acesso aos datacenters (câmeras, biometria, equipe) |
| **2. Identidade e acesso** | Entra ID, MFA, SSO, Acesso Condicional e RBAC |
| **3. Perímetro** | Proteção contra ataques DDoS e firewall de borda |
| **4. Rede** | Segmentação com VNets, sub-redes, NSGs e isolamento |
| **5. Computação** | Proteção de VMs, atualizações, antimalware e acesso restrito |
| **6. Aplicativo** | Desenvolvimento seguro, gestão de segredos e validação de entrada |
| **7. Dados** | Criptografia em trânsito e em repouso, backups e controle de acesso |

---

### 6. Monitoramento de Segurança: Microsoft Defender para Nuvem

O **Microsoft Defender para Nuvem** (*Microsoft Defender for Cloud*) é o serviço centralizado de monitoramento e postura de segurança do Azure, estendendo a proteção também para ambientes locais (*on-premises*) e multinuvem.

**Visão geral dos recursos para monitoramento e proteção:**
- **Recomendações de segurança:** avalia continuamente os recursos (VMs, contas de armazenamento, bancos de dados, redes) e aponta falhas de configuração com passos claros de correção (visão consolidada de postura / *Secure Score*);
- **Detecção e bloqueio de malware:** identifica ameaças em cargas de trabalho antes que causem impacto;
- **Análise e identificação de ataques potenciais:** gera alertas de segurança quando detecta comportamentos anômalos, tentativas de força bruta ou acessos suspeitos;
- **Controle de acesso Just-in-Time (JIT) para portas:** fecha portas sensíveis de gerenciamento (como `22`/SSH e `3389`/RDP) por padrão e as libera apenas sob demanda, por tempo limitado e para IPs autorizados;
- **Visibilidade contínua dos recursos:** centraliza a visão de segurança por assinatura e grupo de recursos, permitindo priorizar o que exige ação imediata.

---

## 🔧 Práticas Recomendadas (Roteiro de Verificação no Portal Azure)

> _Roteiro prático baseado no conteúdo do módulo para aplicar e validar no portal do Azure durante o laboratório._

### 1. Revisar usuários e grupos no Microsoft Entra ID
- Acesse **Microsoft Entra ID** → **Usuários** e **Grupos**;
- Organize permissões por **grupos** (evitando atribuir acessos avulsos diretamente a contas);
- Caso haja parceiros externos, utilize **convidados (B2B)** com prazo e escopo definidos.

### 2. Fortalecer a autenticação
- Habilite **MFA (Autenticação Multifator)** para todos os usuários, começando pelas contas administrativas;
- Sempre que possível, adote **SSO** e métodos **sem senha**;
- Planeje políticas de **Acesso Condicional** (ex.: exigir MFA ao acessar fora da rede corporativa ou em logins de risco).

### 3. Aplicar RBAC com privilégio mínimo
- Acesse o recurso ou **Grupo de recursos** → **Controle de acesso (IAM)**;
- Atribua apenas a função necessária no **menor escopo possível**;
- Evite conceder a função **Proprietário** para atividades rotineiras.

### 4. Monitorar recursos com o Microsoft Defender para Nuvem
- Acesse **Microsoft Defender para Nuvem** no portal;
- Verifique a **visão geral** e as **recomendações de segurança** dos recursos provisionados;
- Corrija primeiro os itens de maior impacto (ex.: acesso público desnecessário, portas abertas, ausência de MFA ou criptografia);
- Avalie alertas ativos e ative o acesso **Just-in-Time (JIT)** para VMs expostas a gerenciamento remoto.

### 5. Proteger dados e credenciais em camadas
- Mantenha a criptografia habilitada em repouso e em trânsito;
- Nunca armazene senhas ou chaves no código — utilize serviços dedicados (como **Azure Key Vault**);
- Revise periodicamente logs de entrada e permissões concedidas.

---

## ⚠️ Dicas Importantes

- **MFA é a defesa de maior retorno** contra comprometimento de contas — priorize sempre em contas com privilégio elevado.
- Em **Defesa em Profundidade**, nenhuma camada sozinha é suficiente: combine identidade forte, rede segmentada, computação atualizada e dados criptografados.
- **Não confunda autenticação com autorização:** autenticar comprova quem é o usuário; autorizar define exatamente o que ele pode fazer.
- Use **acesso Just-in-Time (JIT)** e evite deixar as portas `22` (SSH) e `3389` (RDP) abertas continuamente para a Internet.
- Revise sempre as recomendações do **Defender para Nuvem** após criar novos recursos (como VMs, bancos e contas de armazenamento).

---

## 📚 Recursos Úteis

- [Introdução a identidade, acesso e segurança no Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/1-introduction)
- [Métodos de autenticação no Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/3-authentication-methods)
- [Identidades externas no Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/4-external-identities)
- [Modelo de Confiança Zero / Zero Trust (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model)

[⬅ Voltar ao índice](../README.md)
