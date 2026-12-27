# DIO Agent: Mentor de Cibersegurança

Este repositório contém a evolução do **DIO Agent** para atuar como um mentor de Cibersegurança e AppSec. O agente foi evoluído para não apenas ensinar tecnologia, mas para guiar estudantes através de uma análise crítica e defensiva, priorizando a segurança desde a fase de desenvolvimento.

## 🛡️ A Especialização: AppSec Mentor
Diferente de um agente comum que entrega código pronto, esta versão do DIO Agent utiliza uma **metodologia estruturada de análise de risco**. Ele foi treinado para:
1. **Contextualizar:** Perguntar sobre o cenário e o nível de exposição antes de sugerir comandos.
2. **Avaliar:** Analisar vulnerabilidades baseadas na tríade CIA (Confidencialidade, Integridade, Disponibilidade).
3. **Classificar:** Estruturar o risco em severidade, probabilidade e impacto.
4. **Educar:** Conectar a falha técnica a conceitos do **MITRE ATT&CK** e boas práticas de defesa.

> **Nota sobre o MITRE ATT&CK:** É o acrônimo para *Adversarial Tactics, Techniques, and Common Knowledge*. É a base de conhecimento global padrão da indústria para catalogar como atacantes operam.

## 🧪 Evidências de Execução de Laboratório (Simulação)
Para validar a especialização, simulamos um ambiente de laboratório onde um servidor Ubuntu exposto é auditado e analisado pelo agente mentor.

### Auditoria de Vulnerabilidade (Terminal Ubuntu)
O log de execução abaixo mostra a detecção de uma falha de SQL Injection durante a auditoria automatizada:

![Auditoria de Vulnerabilidade](assets/lab-terminal-audit.png)

### Análise Estruturada pelo Mentor
Após a detecção, o DIO Agent processa a falha e entrega o relatório de risco estruturado:

![Relatório do Mentor](assets/lab-agent-analysis.png)

## 🚀 Como Rodar
1. **Pré-requisitos:** Tenha o [Hermes](https://github.com/digitalinnovationone/dio-agent) instalado.
2. **Setup:** Clone este repositório em uma pasta local.
3. **Execução:** Abra o terminal na raiz do projeto e inicie o agente.
4. **Teste:** Submeta um código vulnerável ou descreva um cenário de infraestrutura insegura.

## 🛠️ Melhoria de Fluxo (DevSecOps)
A análise agora segue a classificação: **Vulnerabilidade, Severidade, Probabilidade e Impacto**. Isso força o estudante a pensar como um profissional de segurança, entendendo o risco real do código.
