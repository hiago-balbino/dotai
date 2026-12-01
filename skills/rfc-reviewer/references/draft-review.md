# Modo Draft — revisão do documento: completude, trade-offs e clareza

Objetivo: ajudar a RFC a chegar na melhor versão — dizer se está pronta para seguir (ser compartilhada, aprovada ou implementada), o que falta, o que pode ser melhor ou diferente, e o que já está bom. Avalie três eixos. Use as perguntas abaixo como lente, não como formulário — uma RFC pequena de refatoração não precisa de seção de métricas de negócio, e cobrar isso é ruído. Pergunte-se: "dado o tamanho e o risco dessa mudança, o que um revisor experiente sentiria falta?"

## Eixo 1 — Completude

Leia como alguém que vai implementar e como alguém que vai operar em produção.

- **Problema e motivação**: o problema está demonstrado (dados, incidentes, pedidos de usuários) ou só afirmado? Fica claro por que agora?
- **Objetivos e não-objetivos**: o escopo tem fronteira? Não-objetivos ausentes são a causa nº 1 de scope creep na discussão.
- **Proposta**: dá para implementar só com o que está escrito? Interfaces, contratos de API, formatos de dados, estados e transições, limites numéricos.
- **Casos de borda e falhas**: o que acontece quando a dependência cai, o input é inválido, há concorrência, retry, timeout, dado legado?
- **Compatibilidade e migração**: breaking changes, versionamento, migração de dados, convivência entre versão velha e nova durante o deploy.
- **Rollout e rollback**: feature flag, fases, critério para avançar, como desfazer — e se o rollback é possível depois que dados foram escritos no formato novo.
- **Segurança e privacidade**: autenticação/autorização, dados sensíveis, superfície nova de ataque, abuso.
- **Operação**: métricas, logs, alertas, runbook, custo, capacidade.
- **Testes**: como se prova que funciona.
- **Métricas de sucesso**: como saber, depois de entregue, que resolveu o problema.
- **Questões em aberto**: estão listadas? Têm dono e prazo? Alguma delas é na verdade bloqueante para a proposta fazer sentido?

## Eixo 2 — Trade-offs

Uma RFC sem trade-offs explícitos ou não considerou alternativas ou está escondendo o custo.

- **Alternativas**: existem alternativas reais, ou só espantalhos ("não fazer nada", "reescrever tudo")? Falta alguma óbvia que um revisor vai levantar (ex.: usar solução pronta, serviço gerenciado, abordagem mais simples)? Se for sugerir uma, pesquise antes para confirmar que existe e se encaixa (seção 4 do SKILL.md).
- **Critérios**: a escolha é justificada com critérios explícitos (latência, custo, complexidade operacional, tempo de entrega, reversibilidade)? Os critérios foram aplicados de forma consistente a todas as opções?
- **Custos assumidos**: a proposta diz o que fica pior? Toda escolha tem custo — complexidade, nova dependência, consistência eventual, lock-in, carga no time de plantão.
- **Reversibilidade**: é uma porta de mão única ou de mão dupla? Decisões difíceis de desfazer merecem mais rigor.
- **Premissas**: em que premissas a escolha se apoia (volume, padrão de acesso, tamanho do time)? O que acontece se estiverem erradas?

## Eixo 3 — Clareza

O teste: duas pessoas competentes lendo o mesmo trecho implementariam a mesma coisa?

- **Ambiguidade normativa**: "deve", "pode", "idealmente", "rápido", "em tempo real", "escalável", "seguro" sem número ou critério. Se a RFC usa MUST/SHOULD/MAY (RFC 2119), estão usados de forma consistente?
- **Termos indefinidos**: jargão ou nome interno usado sem definição; o mesmo conceito com dois nomes diferentes.
- **Contradições internas**: seção 3 diz uma coisa, seção 5 outra; diagrama não bate com o texto; número citado duas vezes com valores diferentes.
- **Exemplos**: há exemplos concretos (request/response, fluxo passo a passo) onde a prosa sozinha é ambígua?
- **Estrutura**: dá para achar a decisão principal rápido? Um leitor com 5 minutos entende o que está sendo proposto?

## Estrutura sugerida do relatório

Um ponto de partida, não um formulário: reordene, funda ou omita seções conforme o caso. O que não pode faltar é o veredito no topo, cada ponto ancorado e com o peso claro (bloqueia / sugere / pergunta / elogia), e um caminho concreto para cada problema relevante.

```markdown
## Revisão de RFC — <título>

**Veredito:** <✅ Pronta / aprovaria | 🟡 Precisa de ajustes | 🔴 Precisa de retrabalho> — <1 frase com o motivo principal>

**Contexto:** <1–3 linhas: o que a RFC propõe, para resolver o quê, sistemas afetados, relacionados relevantes>

### 👏 O que está bom
- <pontos específicos e ancorados que devem ser mantidos — decisões bem justificadas, seções exemplares, trade-offs assumidos com honestidade>

### Problemas
🔴 **Bloqueantes**
1. **<título curto>** `[Completude|Trade-offs|Clareza|Consistência]` — §<seção> / "<trecho curto>"
   - **Problema:** ... **Por que importa:** ... **Caminho:** ...

🟡 **Importantes**
...

🔵 **Menores**
...

### 💡 Propostas e sugestões
- <abordagens alternativas, simplificações, melhorias que valem a discussão mesmo sem problema associado; com o raciocínio, o trade-off e a fonte quando vier de pesquisa>

### ❓ Questionamentos
- <perguntas que tensionam premissas, alternativas e cenários extremos, ou que só pedem o porquê de uma decisão; 1 frase de por que importa>

### Conclusão
<o mínimo que precisa mudar para aprovar (se algo); próximos passos>
```

Omita seções vazias — uma RFC sólida pode ter só elogios, um ou dois questionamentos e nenhum problema. Ordene por impacto. Se houver mais de ~12 problemas, agrupe os menores — um relatório de 40 itens não é lido.
