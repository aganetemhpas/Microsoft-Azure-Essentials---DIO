# 💻 Laboratório: Microsoft Azure - Configurando Recursos e Dimensionamentos em Máquinas Virtuais na Azure

Neste laboratório, foram abordados conceitos relacionados à **computação e redes no Microsoft Azure**, com destaque para as **Máquinas Virtuais (VMs)**, suas características, opções de dimensionamento e diferentes alternativas de computação disponíveis na plataforma.

## 📚 Principais conceitos estudados

A **Computação do Azure** disponibiliza recursos sob demanda, incluindo **processadores, memória, discos, armazenamento, rede e sistemas operacionais**. Esses recursos podem ser configurados de acordo com os requisitos das aplicações e das cargas de trabalho.

As **Máquinas Virtuais do Azure** são emulações de computadores físicos e possuem recursos como processador virtual, memória, armazenamento e rede. Elas representam uma solução de **Infraestrutura como Serviço (IaaS)**, oferecendo maior nível de personalização e controle sobre o ambiente computacional.

Outro conceito importante são os **Conjuntos de Dimensionamento de Máquinas Virtuais (Virtual Machine Scale Sets)**. Eles permitem aumentar ou reduzir a quantidade de recursos computacionais conforme a necessidade da aplicação, possibilitando o **dimensionamento horizontal**. Dessa forma, novos recursos podem ser adicionados quando a demanda aumenta e reduzidos quando a demanda diminui, contribuindo para uma utilização mais eficiente da infraestrutura.

Também foram apresentados os **Conjuntos de Disponibilidade de VMs (Availability Sets)**, relacionados à organização das máquinas virtuais para aumentar a disponibilidade das aplicações.

## 🖥️ Outras opções de computação

O material também apresenta diferentes modelos de computação disponíveis no Azure:

* **Máquinas Virtuais:** oferecem ambientes Windows ou Linux com maior controle sobre o sistema operacional e a infraestrutura. São especialmente úteis em cenários de migração *lift-and-shift*.
* **Área de Trabalho Virtual do Azure:** fornece uma experiência de desktop Windows baseada em nuvem, podendo ser acessada por aplicativos dedicados ou por navegadores modernos e permitindo logon de múltiplos usuários.
* **Contêineres:** oferecem um ambiente leve e adequado para aplicações e microsserviços, favorecendo escalabilidade e resiliência por meio de orquestração.
* **Instâncias de Contêiner do Azure:** permitem executar um contêiner ou um conjunto de contêineres no Azure como uma solução PaaS.
* **Aplicativos de Contêiner do Azure:** oferecem uma solução PaaS para aplicações em contêineres, com recursos de balanceamento de carga e escalabilidade.
* **Serviço de Kubernetes do Azure (AKS):** fornece recursos de orquestração para contêineres, sendo destinado a arquiteturas distribuídas e ambientes com grandes volumes de contêineres.
* **Azure Functions:** oferece computação sem servidor (*serverless*), permitindo executar código baseado em eventos sem a necessidade de manter uma infraestrutura de servidor durante os períodos de inatividade.
* **Serviços de Aplicativo do Azure:** fornecem uma plataforma totalmente gerenciada para criação, implantação e dimensionamento de aplicações Web e APIs. A plataforma oferece suporte a tecnologias como .NET, .NET Core, Node.js, Java, Python e PHP.

## 🌐 Redes no Azure

O laboratório também apresenta os principais conceitos de **rede virtual no Azure**. A **Rede Virtual do Azure (VNet)** permite que os recursos se comuniquem entre si, com a Internet e com redes locais (*on-premises*).

As redes podem utilizar **pontos de extremidade públicos**, acessíveis pela Internet, ou **pontos de extremidade privados**, acessíveis somente a partir da rede correspondente. Além disso, as **sub-redes virtuais** permitem segmentar uma rede de acordo com as necessidades da solução, enquanto o **emparelhamento de rede (VNet Peering)** possibilita conectar redes privadas diretamente.

Também foram apresentados:

* **Gateway de VPN:** permite enviar tráfego criptografado entre uma rede virtual do Azure e uma rede local utilizando a Internet pública.
* **Azure ExpressRoute:** permite estender uma rede local para o Azure por meio de uma conexão privada fornecida por um provedor de conectividade.
* **Azure DNS:** fornece serviços de resolução DNS utilizando uma rede global de servidores e recursos como controle de acesso baseado em função, monitoramento, registro em log e suporte a nomes de domínio privados.

## 🎯 Resumo de Aprendizado

O laboratório permitiu compreender que o Azure disponibiliza diferentes modelos de computação, desde **Máquinas Virtuais com maior controle sobre a infraestrutura**, até soluções gerenciadas como **App Services, contêineres e Azure Functions**.

Um dos principais aprendizados foi entender que a escolha do recurso deve estar relacionada às características da carga de trabalho. Enquanto as VMs oferecem maior controle e personalização, soluções como contêineres e computação *serverless* permitem trabalhar com níveis diferentes de abstração e gerenciamento da infraestrutura.

Também foi possível compreender a importância do **dimensionamento dos recursos**, especialmente por meio dos Conjuntos de Dimensionamento de VMs, que permitem aumentar ou reduzir a capacidade computacional conforme a demanda.

Por fim, o conteúdo reforçou a importância da **arquitetura de redes no Azure**, incluindo VNets, sub-redes, pontos de extremidade públicos e privados, VPN Gateway, ExpressRoute e DNS. Esses componentes permitem estruturar ambientes capazes de integrar recursos na nuvem e redes locais, considerando requisitos de comunicação, conectividade e segurança.

[⬅ Voltar ao índice](../README.md)
