# Modo Conformidade — código vs. RFC

Objetivo: dizer, com evidência, se o código faz o que a RFC especifica — e contribuir além disso: reconhecer o que foi bem implementado, sugerir melhorias e levar de volta para a RFC o que a implementação ensinou. O alvo pode ser um diff/PR (mudança incremental) ou uma implementação existente (diretório, módulo, branch inteira). O fluxo é o mesmo; muda o escopo.

## Passo 1 — Extrair os requisitos

Antes de olhar o código, transforme a RFC numa lista numerada de requisitos verificáveis. Isso evita que a leitura do código direcione o que você procura.

- Pegue requisitos explícitos (MUST/SHOULD/MAY, "deve", "precisa", tabelas de códigos de erro, limites, formatos) **e** implícitos que a RFC claramente assume (ex.: se diz "a chave expira em 24h", há um requisito de TTL).
- Cada requisito: ID (`R1`, `R2`…), referência à seção, nível (obrigatório / recomendado / opcional) e uma frase testável.
- Números, nomes de campos, headers, códigos de status e formatos são onde mais aparecem divergências — extraia-os literalmente.
- Se a RFC for ambígua num ponto, registre como requisito com a ambiguidade anotada; não escolha uma interpretação em silêncio.

## Passo 2 — Delimitar o escopo

- **Diff/PR**: descubra o que o PR se propõe a entregar (descrição, título, issue linkada, commits). Requisitos que claramente ficam para outro PR são `➖ Fora do escopo` — não os reporte como ausentes. Se não der para saber o escopo, diga a suposição que você adotou.
- **Implementação existente**: todos os requisitos estão em escopo, a não ser que o usuário delimite.

Em ambos, leia o código além das linhas alteradas: o arquivo inteiro, quem chama, configuração, migrações e testes. Um requisito pode estar satisfeito (ou violado) fora do diff.

## Passo 3 — Verificar requisito por requisito

Para cada requisito, procure a evidência no código e classifique:

- ✅ **Conforme** — implementado como especificado. Cite onde.
- ⚠️ **Divergente/parcial** — implementado, mas diferente (valor, comportamento, caso de borda faltando). Diga exatamente o que difere.
- ❌ **Ausente** — em escopo e não implementado.
- ➖ **Fora do escopo** — não cabe a este diff.
- ❓ **Não verificável** — depende de algo que você não consegue ver (infra, config externa, outro serviço). Diga o que precisaria para verificar.

Verifique o comportamento, não o nome. Uma função chamada `verify_signature` que compara com `==` não cumpre um requisito de comparação em tempo constante; um TTL configurado em segundos quando a RFC pede horas é divergente. Siga o fluxo de dados até o ponto onde o requisito é de fato garantido ou quebrado.

Olhe também os testes: o requisito está coberto por teste? Requisito obrigatório sem teste é um achado 🟡 por si só, porque a próxima mudança pode quebrá-lo sem ninguém perceber. Se rodar os testes for barato e seguro (suíte local, sem efeitos externos), rode-os e reporte o resultado; caso contrário, não rode.

## Passo 4 — Olhar no sentido inverso

Código que faz coisas que a RFC não prevê também importa:

- **Comportamento não especificado** (novo endpoint, campo extra, efeito colateral) — pode ser legítimo, mas ou a RFC precisa ser atualizada ou o código está extrapolando.
- **Decisões que a RFC deixou em aberto** e o código resolveu sozinho — vale tornar explícito para o time.
- **Ambiguidades da RFC reveladas pela implementação** — feedback para a spec, não culpa do código.

## Estrutura sugerida do relatório

Um ponto de partida, não um formulário: reordene, funda ou omita seções conforme o caso. O que não pode faltar é o veredito no topo, a matriz de requisitos, cada ponto ancorado e com o peso claro, e um caminho concreto para cada problema relevante.

```markdown
## Conformidade — <alvo> vs. <RFC>

**Veredito:** <✅ Conforme | 🟡 Conforme com ressalvas | 🔴 Não conforme> — <1 frase: quantos requisitos obrigatórios violados/ausentes e qual o mais grave>

**Contexto:** <RFC e o que especifica; alvo verificado (PR/diff/diretório); para diff, o que o PR se propõe a entregar e suposições adotadas>

### Requisitos

| ID | Requisito (§) | Nível | Status | Evidência |
|---|---|---|---|---|
| R1 | ... (§3.1) | obrigatório | ✅ | `src/x.py:42` |
| R2 | ... | obrigatório | ⚠️ | `src/y.py:10` — TTL 1h, RFC pede 24h |

### Divergências (só ⚠️ e ❌, por severidade)

🔴 **Bloqueantes**
1. **R<n> — <título curto>** — `arquivo:linha`
   - **RFC diz:** §<seção> "<trecho>"
   - **Código faz:** ...
   - **Impacto:** ...

🟡 **Importantes**
...

**↔️ Fora da RFC** — o que o código faz e a RFC não prevê, decisões que o código tomou sozinho (omita se não houver)

**🧪 Testes** — cobertura dos requisitos obrigatórios; resultado se rodou

### 👏 O que está bom
- <implementação que vai além do mínimo, boas decisões em pontos que a RFC deixou em aberto, testes bem feitos; omita se não houver nada notável>

### 💡 Sugestões e propostas
1. <correção concreta no código, teste a adicionar, atualização da RFC ou abordagem alternativa; priorizada e ligada ao requisito (ex.: "corrige R2")>

### ❓ Questionamentos
- <perguntas sobre cenários que nem a RFC nem o código tratam (concorrência, falha parcial, dado legado, escala), ambiguidades da RFC que a implementação expôs; 1 frase de por que importa>

### Conclusão
<veredito; se pode mergear/aprovar e o que é condição para isso; próximos passos>
```

Severidade: violação ou ausência de requisito obrigatório é 🔴 quando tem impacto real (segurança, dados, contrato público); requisito recomendado divergente costuma ser 🟡; detalhes de estilo não entram. Omita grupos vazios. Sugestões apontam para o requisito em vez de repetir o problema inteiro.
