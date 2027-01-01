# DIO Agent: Mentor de Cibersegurança

Este repositório contém a evolução do **DIO Agent** para atuar como um mentor de **Cibersegurança e AppSec**. O agente foi especializado para não apenas ensinar tecnologia, mas guiar estudantes através de uma análise crítica e defensiva, priorizando a segurança desde a fase de desenvolvimento (*Shift-Left / DevSecOps*).

## 🛡️ A Especialização: AppSec Mentor
Diferente de um agente comum que entrega código pronto, esta versão do DIO Agent utiliza uma **metodologia estruturada de análise de risco**. Ele foi configurado para:
1. **Contextualizar:** Perguntar sobre o cenário e o nível de exposição antes de sugerir comandos.
2. **Avaliar:** Analisar vulnerabilidades com base na **tríade CIA** (Confidencialidade, Integridade, Disponibilidade).
3. **Classificar:** Estruturar o risco em **Vulnerabilidade (CWE), Severidade, Probabilidade e Impacto**.
4. **Educar:** Conectar a falha técnica a conceitos do **MITRE ATT&CK** e propor remediação segura com boas práticas de defesa.

> **Nota sobre o MITRE ATT&CK:** É o acrônimo para *Adversarial Tactics, Techniques, and Common Knowledge* - a base de conhecimento global padrão da indústria para catalogar táticas e técnicas usadas por adversários.

## 📂 Estrutura do Repositório
```text
dio-agent-security-mentor/
├── README.md
├── .gitignore
├── agent/
│   ├── persona.md                    # Persona defensiva do GuardAI (AppSec Mentor)
│   └── knowledge/
│       └── security-basics.md        # Base conceitual (CIA, OWASP, MITRE ATT&CK)
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md                  # Instruções estruturadas da skill AppSec
│       └── README.md                 # Documentação e exemplo de uso da skill
└── assets/
    ├── lab-scenario.png              # Arquitetura do cenário de laboratório
    ├── lab-terminal-audit.png        # Simulação da auditoria no terminal Ubuntu
    └── lab-agent-analysis.png        # Saída estruturada do DIO Agent Mentor
```

## 🧩 Tabela de Skills
| Skill | Caminho | Descrição |
|---|---|---|
| `vulnerability-analysis` | [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | Análise estruturada de vulnerabilidades com Tríade CIA, Matriz de Risco (CWE, Severidade, Probabilidade, Impacto), MITRE ATT&CK e remediação segura. |

## 🧪 Evidências de Execução de Laboratório (Simulação)
Para validar a especialização, simulamos um ambiente de laboratório onde um servidor Ubuntu com uma API vulnerável é auditado e analisado pelo agente mentor.

### 1. Arquitetura do Cenário de Laboratório
Fluxo completo entre o servidor alvo Ubuntu, a auditoria automatizada e a análise orientada pela skill `vulnerability-analysis` + base `security-basics.md`:

![Arquitetura do Laboratório](assets/lab-scenario.png)

### 2. Auditoria de Vulnerabilidade (Terminal Ubuntu)
O log de execução abaixo ilustra a detecção de uma falha de **SQL Injection (`CWE-89`)** durante a auditoria automatizada:

![Auditoria de Vulnerabilidade](assets/lab-terminal-audit.png)

### 3. Análise Estruturada pelo Mentor
Após a detecção, o DIO Agent processa a evidência e entrega o relatório de risco estruturado com mapeamento **MITRE ATT&CK (`T1190`)** e recomendação de correção:

![Relatório do Mentor](assets/lab-agent-analysis.png)

## 🚀 Como Rodar
1. **Pré-requisitos:** Tenha o [DIO Agent (Hermes)](https://github.com/digitalinnovationone/dio-agent) instalado e configurado.
2. **Setup:** Clone este repositório em uma pasta local:
   ```bash
   git clone https://github.com/marcos-data-engineer/dio-agent-security-mentor.git
   cd dio-agent-security-mentor
   ```
3. **Execução:** Abra o terminal na raiz do projeto e inicie o agente carregando a skill em `skills/vulnerability-analysis/SKILL.md` e a base em `agent/knowledge/security-basics.md`.
4. **Teste sugerido:** Submeta um trecho vulnerável ou cenário de infraestrutura insegura, por exemplo:
   > *"Revise este endpoint em um servidor Ubuntu exposto: `cursor.execute(f'SELECT * FROM users WHERE id = {user_id}')`. Quais são os riscos e como corrigir?"*

## 🛠️ Melhoria de Fluxo (DevSecOps)
A análise agora segue obrigatoriamente a classificação: **Vulnerabilidade (CWE), Severidade, Probabilidade e Impacto**, conectada à **Tríade CIA** e ao **MITRE ATT&CK**. Isso incentiva o estudante a pensar como um profissional de AppSec, compreendendo o risco real antes de aplicar a correção.
