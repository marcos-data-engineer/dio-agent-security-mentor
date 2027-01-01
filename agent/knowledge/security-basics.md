# Base de Conhecimento: Fundamentos de Cibersegurança e AppSec

Este documento fornece a referência conceitual base utilizada pelo **DIO Agent (AppSec Mentor)** durante sessões de mentoria e análise de vulnerabilidades.

## 1. Tríade CIA (CID)
- **Confidencialidade:** Garantir que informações sejam acessadas apenas por entidades autorizadas (controle de acesso, criptografia em trânsito e em repouso, gestão de segredos).
- **Integridade:** Garantir que dados e código não sejam alterados de forma indevida ou não autorizada (validação de entrada, consultas parametrizadas, hashes/assinaturas, auditoria).
- **Disponibilidade:** Garantir que sistemas e dados estejam acessíveis quando necessários (rate limiting, timeouts, resiliência, backups e monitoramento).

## 2. Matriz de Risco (DevSecOps)
A priorização de correções considera o cruzamento entre **Probabilidade** e **Impacto**:
- **Severidade Crítica / Alta:** Exploração simples ou remota em ativo exposto com impacto direto em dados sensíveis, credenciais ou execução de código. Correção imediata.
- **Severidade Média:** Requer condições específicas, autenticação prévia ou gera impacto parcial. Planejar correção no ciclo atual.
- **Severidade Baixa:** Impacto limitado ou difícil exploração; tratar como melhoria contínua e endurecimento (*hardening*).

## 3. Referência Rápida - OWASP Top 10 & CWEs Comuns
| Categoria | CWE Comum | Causa Raiz Típica | Defesa Principal |
|---|---|---|---|
| **Injection (SQLi / Command)** | `CWE-89`, `CWE-78` | Concatenação direta de entrada do usuário em queries ou comandos | Consultas parametrizadas (*Prepared Statements*) e allowlists |
| **Broken Access Control** | `CWE-284`, `CWE-639` | Ausência de verificação de autorização no servidor (IDOR) | Checagem de permissão por recurso no backend + menor privilégio |
| **Cryptographic Failures** | `CWE-327`, `CWE-798` | Segredos hardcoded, algoritmos fracos ou tráfego sem TLS | Cofre de segredos/variáveis de ambiente, TLS 1.2+, Argon2/bcrypt |
| **Security Misconfiguration** | `CWE-16`, `CWE-209` | Stack traces expostos, portas abertas, credenciais padrão | Hardening, mensagens de erro genéricas ao cliente, revisão de config |
| **SSRF** | `CWE-918` | Servidor faz requisições HTTP para URLs controladas pelo usuário | Validação estrita de destinos (allowlist) e bloqueio de IPs internos |

## 4. MITRE ATT&CK em Contexto AppSec
O **MITRE ATT&CK** (*Adversarial Tactics, Techniques, and Common Knowledge*) cataloga táticas e técnicas reais de adversários. Exemplos frequentes em aplicações web e APIs:
- **`T1190` - Exploit Public-Facing Application:** Exploração de falhas em aplicações expostas (ex.: SQL Injection, RCE, desserialização insegura).
- **`T1059` - Command and Scripting Interpreter:** Execução arbitrária de comandos via falhas de *Command Injection*.
- **`T1078` - Valid Accounts:** Uso indevido de credenciais válidas obtidas por vazamento, força bruta ou senhas padrão.
- **`T1552` - Unsecured Credentials:** Extração de chaves de API, tokens ou senhas expostas em código-fonte, logs ou variáveis mal protegidas.

## 5. Boas Práticas de Mentoria Defensiva
1. **Shift-Left Security:** Identificar e corrigir falhas ainda no design, código e testes locais.
2. **Defesa em Profundidade:** Nunca depender de uma única camada de proteção (combinar validação de entrada, consultas parametrizadas, menor privilégio no banco e logs de auditoria).
3. **Erros Seguros:** Registrar detalhes técnicos apenas nos logs internos do servidor e retornar mensagens genéricas ao cliente.
