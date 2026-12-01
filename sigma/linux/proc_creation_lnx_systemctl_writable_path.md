
# Linux Systemd Unit Registration From Writable Paths

## Visão geral

Esta regra Sigma identifica a utilização do `systemctl` para registrar unidades do systemd localizadas em diretórios temporários ou potencialmente graváveis por usuários, como `/tmp`, `/var/tmp`, `/dev/shm` e `/run/user`.

Esse comportamento pode indicar uma tentativa de estabelecer persistência ou preparar a execução de código malicioso por meio de serviços do systemd.

## Contexto da ameaça

Após comprometer um sistema Linux, um invasor pode utilizar mecanismos nativos do sistema operacional para manter acesso ao ambiente.

O systemd é um dos componentes que podem ser abusados nesse cenário. Por meio de unidades de serviço, um atacante pode configurar a execução de processos com determinadas condições de inicialização e privilégios.

A utilização de arquivos de serviço armazenados em diretórios temporários merece atenção, principalmente quando associada a executáveis fora dos caminhos convencionais do sistema.

## Exemplo de comportamento

O comando abaixo ilustra uma possível utilização suspeita:

```bash
systemctl link /dev/shm/agent.service
```

O parâmetro `link` permite que o systemd reconheça uma unidade localizada fora dos diretórios convencionais de unidades.

Isso, isoladamente, não confirma atividade maliciosa. É necessário investigar a origem do arquivo, seu conteúdo e os processos relacionados.

## Lógica de detecção

A regra procura a combinação de três condições:

1. Execução do binário `systemctl`.
2. Presença das operações `enable` ou `link`.
3. Referência a caminhos temporários ou potencialmente graváveis.

A combinação reduz o volume de alertas em comparação com uma detecção baseada exclusivamente na execução do `systemctl`.

## MITRE ATT&CK

- **T1543.002 — Systemd Service:** criação ou modificação de serviços para estabelecer persistência.
- **T1569.003 — Systemctl:** utilização do systemctl para executar comandos ou controlar serviços.

## Fontes de telemetria

A detecção depende de eventos de criação de processos Linux com os seguintes campos:

| Campo | Finalidade |
|---|---|
| Image | Identificação do executável |
| CommandLine | Análise dos argumentos executados |

Fontes possíveis:
- Sysmon for Linux
- Linux Audit Framework (auditd)

O mapeamento dos campos deve ser validado conforme a fonte de telemetria e o backend utilizado.

## Possíveis falsos positivos

- Scripts administrativos que registram serviços em diretórios temporários.
- Ambientes de desenvolvimento e testes.
- Processos automatizados de implantação que utilizam caminhos não convencionais.

## Recomendações para investigação

Diante de um alerta, recomenda-se:

1. Identificar o usuário responsável pela execução.
2. Recuperar o conteúdo do arquivo `.service`.
3. Analisar o parâmetro `ExecStart`.
4. Verificar a origem e a data de criação do arquivo.
5. Investigar processos iniciados pelo serviço.
6. Correlacionar com eventos de rede e outras atividades suspeitas no host.

## Limitações

Esta regra identifica um padrão específico de registro de unidades systemd. Não confirma comprometimento e não cobre todas as técnicas de persistência por serviços.

A detecção deve ser complementada por monitoramento de criação e modificação de arquivos `.service`, além da execução posterior das unidades.

## Arquivo Sigma

[Visualizar regra YAML](./proc_creation_lnx_systemctl_writable_path.yml)

---

**Autor:** Lucas Soeiro  
**Categoria:** Linux Detection Engineering  
**Projeto:** Coleção independente de regras Sigma para pesquisa e segurança defensiva.
