# Windows Detection Rules

Coleção de regras Sigma desenvolvidas para identificar comportamentos suspeitos e possíveis atividades maliciosas em sistemas Windows.

O conteúdo reúne estudos, pesquisas e experimentações voltadas à segurança defensiva, análise de processos, monitoramento de eventos e identificação de técnicas utilizadas por invasores em ambientes Windows.

## Objetivos

- Detectar execução suspeita de processos e comandos.
- Identificar uso abusivo de PowerShell e ferramentas nativas do Windows.
- Monitorar atividades relacionadas à persistência.
- Identificar possíveis tentativas de evasão de defesa.
- Detectar comportamentos associados a movimentação lateral e execução remota.
- Mapear técnicas ao MITRE ATT&CK quando aplicável.

## Categorias

- **Process:** execução e comportamento de processos.
- **PowerShell:** comandos e scripts suspeitos.
- **Persistence:** mecanismos de persistência.
- **Authentication:** atividades suspeitas de autenticação.
- **Defense Evasion:** técnicas de evasão de mecanismos de segurança.
- **Execution:** execução de comandos e aplicações.

## Observação

As regras são desenvolvidas de forma independente, com finalidade educacional e sem fins comerciais. Cada detecção deve ser validada considerando a fonte de telemetria, os campos disponíveis e o ambiente de monitoramento.

---

**Autor:** Lucas Soeiro  
**Projeto:** Sigma Rules | Blue Team Operations
