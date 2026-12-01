# Linux Detection Rules

Coleção de regras Sigma desenvolvidas para identificar comportamentos suspeitos e possíveis atividades maliciosas em sistemas Linux.

O conteúdo é resultado de estudos práticos, pesquisas e experimentações voltadas à segurança defensiva, análise de processos, monitoramento de comandos e identificação de técnicas utilizadas por invasores.

## Objetivos

- Detectar execução suspeita de comandos e ferramentas nativas do Linux.
- Identificar técnicas de Living off the Land (LOLBins).
- Monitorar atividades relacionadas à persistência e execução de código.
- Identificar possíveis comportamentos de Command and Control (C2).
- Mapear técnicas ao MITRE ATT&CK quando aplicável.

## Categorias

- **Process:** execução e comportamento de processos.
- **Network:** atividades e conexões de rede.
- **Persistence:** mecanismos de persistência.
- **Execution:** execução de comandos e scripts.

## Observação

As regras são desenvolvidas de forma independente, com finalidade educacional e sem fins comerciais. Cada detecção deve ser validada considerando a fonte de telemetria, os campos disponíveis e o ambiente de monitoramento.

---

**Autor:** Lucas Soeiro  
**Projeto:** Sigma Rules | Blue Team Operations
