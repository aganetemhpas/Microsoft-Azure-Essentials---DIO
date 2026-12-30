# 📘 Laboratório: Microsoft Azure - Monitoramento Inteligente com o Azure

## Descrição do Desafio

Este laboratório tem como objetivo explorar e documentar as **ferramentas de monitoramento, diagnóstico e otimização do Microsoft Azure**, cobrindo o **Assistente do Azure (*Azure Advisor*)**, a **Integridade do Serviço do Azure (*Azure Service Health*)** e o **Azure Monitor** (incluindo **Log Analytics / KQL**, **Alertas e Grupos de Ações** e **Application Insights**).

> ℹ️ **Sobre esta documentação:** o roteiro prático abaixo foi estruturado como guia de execução e simulação com base no material do curso e na documentação oficial da Microsoft (Microsoft Learn).

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Descrever a finalidade e os **5 pilares** do **Assistente do Azure (*Azure Advisor*)**;
- Diferenciar os três componentes da **Integridade do Serviço do Azure**: **Status do Azure**, **Integridade do Serviço** e **Resource Health**;
- Explicar como o **Azure Monitor** coleta, analisa e age sobre telemetria (métricas e logs) em ambientes de nuvem e locais;
- Descrever o papel do **Log Analytics** (consultas **KQL**), dos **Alertas do Azure Monitor** (com **Grupos de Ações**) e do **Application Insights**;
- Aplicar um roteiro de verificação e criação de alertas proativos no Portal do Azure.

---

## 🧠 Conceitos Aprendidos

### 1. Assistente do Azure (*Azure Advisor*)

O **Assistente do Azure** é um consultor digital gratuito e personalizado que **analisa os recursos implantados** e faz recomendações baseadas em práticas recomendadas para otimizar o ambiente em **5 pilares**:

| Pilar | O que avalia / recomenda |
|---|---|
| **Confiabilidade** | Alta disponibilidade, continuidade de negócios e resiliência contra falhas |
| **Segurança** | Ameaças, vulnerabilidades e melhorias de postura (integrado ao Defender para Nuvem) |
| **Desempenho** | Velocidade, capacidade e gargalos de aplicações e recursos |
| **Custo** | Redução de gastos (VMs subutilizadas, instâncias reservadas, recursos órfãos) |
| **Excelência operacional** | Eficiência de processos, implantação e gerenciamento de recursos |

---

### 2. Integridade do Serviço do Azure (*Azure Service Health*)

Conjunto de serviços que mantêm você informado sobre a **saúde da infraestrutura do Azure**, em três níveis de visualização:

| Componente | Escopo | O que mostra |
|---|---|---|
| **Status do Azure** | **Global** | Visão pública da integridade de todos os serviços em todas as regiões (`status.azure.com`) |
| **Integridade do Serviço** (*Service Health*) | **Personalizado (serviços e regiões em uso)** | Incidentes ativos, manutenções planejadas, avisos de integridade/segurança e análises de causa raiz (RCA) **apenas** do que você utiliza |
| **Integridade de Recursos** (*Resource Health*) | **Recurso individual** | Disponibilidade minuto a minuto de um recurso específico (ex.: uma VM parada ou indisponível) |

---

### 3. Azure Monitor

O **Azure Monitor** maximiza a disponibilidade e o desempenho de aplicativos e serviços **coletando, analisando e tomando decisões** com base na **telemetria** de ambientes na **nuvem** e **locais (*on-premises*)**.

#### Principais recursos do Azure Monitor

- **Métricas:** valores numéricos em tempo quase real (ex.: % de CPU, memória, latência), leves e ideais para gráficos e alertas rápidos;
- **Logs (*Azure Log Analytics*):** coleta logs de eventos, diagnósticos e traces em um *workspace* e permite consultas avançadas com **KQL (*Kusto Query Language*)** para investigar causas raiz;
- **Alertas do Azure Monitor:** avaliam condições continuamente e notificam ou acionam automações por meio de **Grupos de Ações (*Action Groups*)** (e-mail, SMS, push, webhook, ITSM, Azure Functions). Principais tipos:
  - *Alertas de métrica* (limites fixos ou dinâmicos);
  - *Alertas de busca de log* (consultas KQL agendadas);
  - *Alertas de log de atividades / Integridade do Serviço*;
  - *Detecção inteligente* (anomalias no Application Insights).
- **Application Insights:** serviço de gerenciamento de desempenho de aplicativos (**APM**) voltado para desenvolvedores e DevOps. Monitora aplicações web/APIs em tempo real (tempo de resposta, taxa de falhas, exceções, dependências e uso), com **Detecção Inteligente** de anomalias.

---

## 🔧 Passo a Passo (Roteiro no Portal Azure)

### Parte 1 — Explorar o Assistente do Azure (*Azure Advisor*)
1. No [Portal do Azure](https://portal.azure.com), pesquise por **Assistente** (*Advisor*);
2. Na **Visão geral**, observe a pontuação (*Advisor Score*) e a distribuição de recomendações nos **5 pilares**: *Confiabilidade*, *Segurança*, *Desempenho*, *Custo* e *Excelência operacional*;
3. Clique em uma categoria (ex.: **Custo** ou **Segurança**) para inspecionar as ações recomendadas e o impacto estimado;
4. *(Opcional)* Configure **Alertas do Assistente** para ser notificado quando surgirem novas recomendações de alto impacto.

### Parte 2 — Verificar a Integridade do Serviço do Azure
1. Pesquise por **Integridade do Serviço** (*Service Health*) no portal;
2. Verifique os painéis disponíveis:
   - **Problemas de serviço** (incidentes ativos nos serviços/regiões que você usa);
   - **Manutenção planejada** (janelas programadas que podem exigir ação);
   - **Avisos de integridade** (mudanças futuras, descontinuações e avisos);
   - **Integridade de recursos** (*Resource Health* — status de cada recurso individual, como VMs e bancos).
3. Clique em **Alertas de integridade** → **+ Adicionar alerta de integridade do serviço** para configurar notificações por e-mail/grupo de ações em caso de incidentes na sua região (ex.: `Brazil South`).

### Parte 3 — Configurar monitoramento com o Azure Monitor
1. Pesquise por **Monitor** no portal;
2. **Métricas:** clique em **Métricas** → selecione um recurso (ex.: uma VM ou Conta de Armazenamento) → escolha uma métrica (ex.: *Percentage CPU* ou *Used capacity*) e visualize o gráfico ao longo do tempo;
3. **Alertas + Grupo de Ações:**
   - Acesse **Alertas** → **+ Criar** → **Regra de alerta**;
   - Defina o **Escopo** (o recurso monitorado), a **Condição** (ex.: `Percentage CPU > 80%`) e o **Grupo de ações** (ex.: envio de e-mail para a equipe);
   - Informe o nome, a gravidade (*Severity 0–4*) e conclua a criação;
4. **Log Analytics (consultas KQL):**
   - Em **Logs**, selecione um *Log Analytics workspace* e teste uma consulta simples em **KQL**:

```kusto
// Exemplo: últimos 10 eventos administrativos com erro ou aviso
AzureActivity
| where Level in ("Error", "Warning")
| project TimeGenerated, OperationNameValue, ActivityStatusValue, ResourceGroup
| order by TimeGenerated desc
| take 10
```

5. **Application Insights:**
   - Pesquise por **Application Insights** → **Criar** (ou abra um já vinculado a um App Service);
   - Explore as visões de **Falhas**, **Desempenho**, **Mapa do aplicativo** e **Métricas em tempo real (*Live Metrics*)**.

---

## ⚠️ Dicas Importantes

- **Status do Azure ≠ Integridade do Serviço:** o *Status do Azure* mostra tudo no mundo inteiro; a *Integridade do Serviço* filtra **apenas** os serviços e regiões da sua assinatura.
- Configure **alertas de Integridade do Serviço** antes de incidentes acontecerem — assim a equipe recebe aviso proativo de falhas e manutenções.
- Use **Métricas** para detecção rápida e **Log Analytics (KQL)** para investigação profunda de causa raiz.
- Reutilize o mesmo **Grupo de Ações** em várias regras de alerta para padronizar quem recebe e-mail, SMS ou webhooks.
- Para acompanhar desempenho real de aplicações web e APIs, habilite o **Application Insights** com detecção inteligente.

---

## 📚 Recursos Úteis

- [Ferramentas de monitoramento no Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-monitoring-tools-azure/1-introduction)
- [Finalidade do Assistente do Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-monitoring-tools-azure/2-describe-purpose-of-azure-advisor)
- [Visão geral do Azure Advisor](https://learn.microsoft.com/azure/advisor/advisor-overview)
- [Integridade do Serviço do Azure (Microsoft Learn)](https://learn.microsoft.com/training/modules/describe-monitoring-tools-azure/3-describe-azure-service-health)
- [Visão geral do Azure Monitor](https://learn.microsoft.com/pt-br/azure/azure-monitor/overview)
- [Log Analytics e consultas KQL](https://learn.microsoft.com/pt-br/azure/azure-monitor/logs/log-analytics-tutorial)
- [Visão geral do Application Insights](https://learn.microsoft.com/pt-br/azure/azure-monitor/app/app-insights-overview)

[⬅ Voltar ao índice](../README.md)
