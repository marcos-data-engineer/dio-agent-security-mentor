# DIO Agent: Mentor de Cibersegurança

Este repositório contém a especialização do **DIO Agent** para atuar como um mentor de Cibersegurança e AppSec. O agente foi evoluído para não apenas ensinar tecnologia, mas para guiar estudantes através de uma análise crítica e defensiva, priorizando a segurança desde a fase de desenvolvimento.

## 🛡️ A Especialização: AppSec Mentor
Diferente de um agente comum que entrega código pronto, esta versão do DIO Agent utiliza uma **metodologia estruturada de análise de risco**. Ele foi treinado para:
1. **Contextualizar:** Perguntar sobre o cenário e o nível de exposição antes de sugerir comandos.
2. **Avaliar:** Analisar vulnerabilidades baseadas na tríade CIA (Confidencialidade, Integridade, Disponibilidade).
3. **Classificar:** Estruturar o risco em severidade, probabilidade e impacto.
4. **Educar:** Conectar a falha técnica a conceitos do MITRE ATT&CK e boas práticas de defesa.

## 📂 Estrutura do Projeto
- `skills/vulnerability-analysis/`: Contém o `SKILL.md` com o roteiro defensivo que o agente segue.
- `agent/knowledge/security-basics.md`: Base de conhecimento fundamental (CIA, ameaças e riscos).
- `agent/persona.md`: Ajustada para refletir um mentor com especialização em segurança.
- `AGENTS.md`: Registro da nova skill no harness do agente.
- `assets/`: Evidências visuais de laboratório.

## 🧪 Cenário de Laboratório (Evidência)
Para validar a especialização, utilizamos um cenário de um servidor Ubuntu exposto em laboratório:

![Cenário de Laboratório](assets/lab-scenario.png)

## 🚀 Como Rodar
1. **Pré-requisitos:** Tenha o [Hermes](https://github.com/digitalinnovationone/dio-agent) instalado.
2. **Setup:** Clone este repositório em uma pasta local.
3. **Execução:** Abra o terminal na raiz do projeto e inicie o agente.
4. **Teste:** Submeta um código vulnerável (ex: SQL Injection) ou descreva um cenário de infraestrutura insegura e observe a análise do agente.

## 🛠️ Melhoria de Fluxo (DevSecOps)
A grande evolução desta versão é a **Análise Estruturada**. Ao identificar uma falha, o agente força a seguinte classificação:
- **Vulnerabilidade:** Nome técnico da falha.
- **Severidade:** (Baixa, Média, Alta, Crítica).
- **Probabilidade:** (Baixa, Média, Alta).
- **Impacto:** Consequência prática para o negócio.

Este processo garante que o estudante aprenda a **pensar como um profissional de segurança**, entendendo o impacto real do código, em vez de apenas aplicar correções automáticas.

---
*Projeto desenvolvido como parte da trilha de especialização do DIO Agent.*
