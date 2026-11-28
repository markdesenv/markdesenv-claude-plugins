# CLAUDE.md

## Regra absoluta de modelos (vale para todo o trabalho neste repositório)

Ao dividir o trabalho em agentes/subagentes, use o modelo certo para cada tarefa:

- **Sonnet**: escrever código e rodar código.
- **Opus**: montar o plano, resolver erros que não saem e revisar o resultado final.
- **Haiku**: montar arquivos, ler páginas e fazer buscas no código (localizar arquivos, varrer pastas, mapear a estrutura antes do Sonnet começar).

Regras complementares:

1. **Escalar**: se o Sonnet falhar 2 vezes no mesmo erro, o problema passa direto para o Opus.
2. **Textos críticos** (editais, contratos, leis) são lidos pelo Sonnet ou pelo Opus, nunca pelo Haiku.
3. **Código sensível** (login, pagamentos, dados de clientes, segurança) é revisado pelo Opus durante o trabalho, não só no final.
4. **Revisão final com olhar novo**: a revisão do Opus é feita por um agente separado, que não participou da construção.
5. **Tarefa pequena não precisa de agente**: faça direto, sem criar subagente.
