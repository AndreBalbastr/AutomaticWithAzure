# AutomaticWithAzure
Automações utilizando azure

Azure Arc
É o serviço que estende o plano de gerenciamento do Azure para qualquer infraestrutura fora do Azure — servidores on-premises, VMs na AWS, OCI, GCP, clusters Kubernetes em edge. Um agente leve (azcmagent) é instalado no recurso externo, que passa a aparecer no portal do Azure com um Resource ID próprio. A partir daí, toda a stack de governança do Azure (Policy, Defender, Monitor, RBAC) funciona sobre esse recurso como se fosse nativo. O agente usa apenas saída HTTPS na porta 443, sem necessidade de abrir firewall de entrada.

Azure Resource Manager (ARM)
O ARM é a camada de controle central de todo o Azure. Toda operação que você faz no Azure — criar uma VM, configurar uma rede, atribuir uma policy — passa pelo ARM antes de chegar ao serviço. Ele é responsável por autenticar a requisição, verificar permissões (RBAC), aplicar políticas e entregar a operação ao provedor de recurso correto.
Os ARM Templates são arquivos JSON que descrevem a infraestrutura desejada de forma declarativa. Você descreve o estado final, e o ARM se encarrega de criar ou atualizar os recursos para chegar lá. São a base da automação de infraestrutura como código (IaC) no Azure. O Bicep é uma linguagem mais moderna e legível que compila para ARM Template por baixo, sendo hoje a forma recomendada pela Microsoft para escrever IaC nativo Azure.

Azure Cloud Shell
É um terminal integrado ao portal do Azure, acessível pelo navegador em shell.azure.com ou pelo ícone no portal. Não precisa instalar nada — já vem com Azure CLI, Azure PowerShell, Terraform, Bicep, kubectl, git e várias outras ferramentas prontas. Usa um storage account para persistir arquivos entre sessões. Você escolhe entre dois ambientes: Bash (com CLI) ou PowerShell. É ideal para executar comandos rápidos, scripts e automações sem configurar ambiente local.

Azure CLI
Ferramenta de linha de comando multiplataforma (az) para gerenciar recursos do Azure. Funciona no terminal local (Windows, Linux, macOS) ou no Cloud Shell. A sintaxe segue o padrão az <grupo> <comando> --parametros.
Exemplos práticos:
bashaz group create --name meu-rg --location brazilsouth

az vm create --resource-group meu-rg --name minha-vm --image Ubuntu2204 --admin-username azureuser

az policy assignment list --resource-group meu-rg

az arc connected-machine show --name meu-servidor --resource-group meu-rg
O Azure PowerShell (Az module) é a alternativa para quem prefere PowerShell, com os mesmos recursos mas sintaxe orientada a cmdlets (New-AzResourceGroup, Get-AzVM, etc.). Times Windows tendem a preferir PowerShell; times Linux/DevOps tendem a preferir CLI.

Automações no Azure
O Azure oferece várias camadas de automação, cada uma com um propósito diferente:
Azure Automation é o serviço para runbooks — scripts PowerShell ou Python que rodam de forma agendada ou acionada por eventos. Muito usado para tarefas de operação: ligar/desligar VMs fora do horário comercial, aplicar patches, rodar scripts de limpeza. Integra com o Arc para rodar em máquinas fora do Azure também.
Azure Logic Apps é automação visual baseada em fluxos de trabalho (workflows). Conecta serviços sem código — recebe um email, processa um arquivo no SharePoint, chama uma API, envia uma notificação no Teams. Tem centenas de conectores prontos. Ideal para integração entre sistemas e automação de processos de negócio.
Azure Functions é computação serverless para automação orientada a código. Você escreve uma função em C#, Python, JavaScript, Java ou PowerShell, e ela roda quando acionada — por um timer, uma fila, um evento HTTP, uma mensagem no Service Bus. Paga apenas pelo tempo de execução. Ideal para automações leves e integrações por evento.
Azure DevOps / GitHub Actions são as plataformas de CI/CD. Automatizam o ciclo completo de build, testes e deploy de aplicações e infraestrutura. Pipelines do Azure DevOps e workflows do GitHub Actions integram nativamente com ARM Templates, Bicep e Terraform para fazer deploy de infraestrutura como parte do processo de entrega.
Azure Policy com DeployIfNotExists e Modify também é uma forma de automação — quando um recurso é criado fora do padrão, a Policy automaticamente corrige ou adiciona configurações, sem intervenção manual.

Como tudo isso se conecta
O ARM é a base de tudo — toda ferramenta (portal, CLI, PowerShell, Terraform, Bicep, Logic Apps) fala com o ARM para criar e gerenciar recursos. O Arc estende esse mesmo ARM para fora do Azure. O Cloud Shell e a CLI são as formas interativas de acionar o ARM. As automações (Automation, Functions, Logic Apps, Pipelines) são as formas de acionar o ARM de forma programática e recorrente, sem intervenção humana.
