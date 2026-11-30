# agency-dev

87 agentes do [The Agency](https://github.com/msitarzewski/agency-agents) (licença MIT, ver `LICENSE-agency-agents`),
só das divisões **engineering**, **security** e **testing**.

- Origem: `msitarzewski/agency-agents`, commit `8ae6164602c95ca78828b148b9052460ee426885` (08/11/2026).
- Mudanças em relação ao original: `name` virou o nome do arquivo (ex.: `engineering-code-reviewer`), campos `emoji` e
  `vibe` removidos e **`model` adicionado** conforme a regra absoluta de modelos:
  - **opus** (26): arquitetos, revisores, auditores, toda a divisão security, incidentes, pagamentos, privacidade,
    identidade e o `testing-reality-checker`;
  - **haiku** (2): `engineering-codebase-onboarding-engineer` (mapear o código) e `testing-evidence-collector`;
  - **sonnet** (59): o resto (escrever e rodar código).
- Os textos foram varridos atrás de injeção de prompt antes da importação; as ocorrências eram só contexto defensivo.

## Instalar
```
/plugin marketplace add markdesenv/markdesenv-claude-plugins
/plugin install agency-dev@markdesenv-plugins
```
Os agentes dos próprios projetos (`.claude/agents/`) continuam valendo e têm prioridade de uso quando cobrem a tarefa.

## Atualizar a partir do original
Clonar o upstream e refazer a conversão das três pastas (mesmas regras de `name`/`model` acima), revisando o diff.
