# copilot-agentes-kit

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

Kit prático de **Copilot + Agentes para Empresas**: os modelos que a pessoa copia e usa no
trabalho (canvas, prompts, instruções de agente, fluxos, checklists de integração e governança,
fichas de indicador, plano de três fases) e duas **ferramentas de verificação** para cursos ARCKHÉ AI
no formato v5 (verificador por aula e teste headless do motor).

Nasceu do curso [Copilot + Agentes para Empresas](https://linnoff88-dev.github.io/arckhe-copilot-agentes-kit/copilot-agentic/)
(ARCKHÉ AI, 9 aulas, formato v5). O curso ensina; este repo entrega o que se leva para a
segunda-feira.

- Guia de uso (página): https://linnoff88-dev.github.io/arckhe-copilot-agentes-kit/guia/
- Curso de origem: https://linnoff88-dev.github.io/arckhe-copilot-agentes-kit/copilot-agentic/

---

## 1. O kit (`kit/`) — modelos para o trabalho

Todos em markdown, em português, sem código. Copie o bloco, troque o que está entre `< >`.

| Arquivo | O que é | Quando usar |
|---|---|---|
| [10-os-cinco-degraus.md](kit/10-os-cinco-degraus.md) | os cinco degraus (usuário → automatizador), o modelo mental Pessoa → Agente → Sistemas, a cadeia que se automatiza, o filtro das três primeiras tarefas | no começo, para situar o próprio trabalho |
| [02-prompts-copilot-dia-a-dia.md](kit/02-prompts-copilot-dia-a-dia.md) | prompts para o Microsoft 365 Copilot: busca que cruza fontes, e-mail longo → decidido/pendente/quem não respondeu, reunião → decisões/responsáveis/prazos, documento e apresentação com público e tempo; checklist do pós-reunião | todo dia, no Teams/Outlook/Word/PowerPoint |
| [03-prompts-dados-que-explicam.md](kit/03-prompts-dados-que-explicam.md) | prompts para Excel, Analyst e Researcher: variação e fatores, hipótese testável entre arquivos, pesquisa que junta dentro e fora; as três conferências de 2 minutos | antes de levar um número para a reunião |
| [01-canvas-automacao-com-agentes.md](kit/01-canvas-automacao-com-agentes.md) | o canvas de nove campos (processo, objetivo, entradas, conhecimento, decisões ✱, ações, integração, validação, indicadores) com exemplo preenchido e a distribuição agente/fluxo/tela/indicador | antes de construir qualquer automação |
| [04-instrucoes-de-agente-copilot-studio.md](kit/04-instrucoes-de-agente-copilot-studio.md) | modelo de instruções (papel, escopo, regras, tom), checklist de criação em 6 passos, manutenção semanal | ao criar um agente no Copilot Studio |
| [05-fluxos-power-automate.md](kit/05-fluxos-power-automate.md) | anatomia de três fluxos: aprovação, documento vencendo, ocorrência chamada pelo agente; divisão de trabalho agente/fluxo/dados/indicador | ao montar a camada que executa |
| [06-quatro-escolhas-e-checklist-de-tela.md](kit/06-quatro-escolhas-e-checklist-de-tela.md) | a regra das quatro escolhas (conector → fluxo → automação de tela → Computer Use), o cadastro de fornecedor de ponta a ponta, checklist antes de automatizar uma tela, caso com gabarito | quando o sistema não tem porta de serviço |
| [07-governanca-e-lista-de-riscos.md](kit/07-governanca-e-lista-de-riscos.md) | as sete conferências antes de publicar, a lista de riscos onde a pessoa é obrigatória, o argumento para a diretoria, mini-caso do compartilhamento excessivo | antes de tirar qualquer agente do rascunho |
| [08-indicadores-meta-desvio-acao.md](kit/08-indicadores-meta-desvio-acao.md) | ficha de indicador (o que mede, fonte, meta, dono), pedido ao Copilot para explicar um desvio, painel mínimo em 5 passos, banco de indicadores por área, perguntas que um gestor deve poder fazer | ao montar ou enxugar um painel |
| [09-plano-de-tres-fases-e-roadmap.md](kit/09-plano-de-tres-fases-e-roadmap.md) | plano protótipo → execução → escala com critério de pronto, exemplo de 14 semanas, os quatro laboratórios, casos por departamento, roadmap de nove fases da empresa | para apresentar o primeiro projeto a quem decide |

**Ordem sugerida para um primeiro projeto:** 10 → 01 → 04 → 05 → 06 → 08 → 07 → 09. Os prompts
(02 e 03) entram no dia a dia desde o primeiro dia.

### Ferramentas Microsoft cobertas

Microsoft 365 Copilot (Chat, Outlook, Teams, Word, Excel, PowerPoint) · Analyst · Researcher ·
Copilot Studio · Power Automate (fluxos de nuvem e de agente) · Power Automate Desktop ·
Computer Use · SharePoint · Dataverse · Power BI com Copilot. Carimbo: set/2026 — nomes de botão e
disponibilidade variam por licença e por empresa; a lógica não.

---

## 2. As ferramentas (`tools/`) — verificação de cursos ARCKHÉ AI v5

Duas ferramentas que nasceram na produção do curso e servem para qualquer curso no formato v5
(e o teste do motor, também para v4).

### `tools/check-v5.py` — verificador por aula

Lê um `curso.html` (ou, melhor, uma parte por aula) e imprime o que o portão do formato v5 exige:

- **tempo estimado** (palavras/200 + minutos da prática + 30 s por quiz, arredondado para cima) contra o `data-tempo` declarado;
- **jargão-sentinela** (JSON, terminal, Git, commit, pipeline, instalar, script, servidor, API, deploy, CLI, diretório, plugin, encoding…) com o contexto ao redor, para conferir se há definição com analogia;
- **cobertura de figuras**: `data-fig` dos steps ↔ `.fig` da rail;
- **contagens**: promise, why, practice, psafe, recap-autor, next-action, cards, gterm, qerr, qbefore-after, qsteps, qapply, qanchor, data-kind, manifesto de completude, `[AUSENTE]`;
- **cartões**: JSON válido, **anti-duplicação recap ↔ cartão** (sequência de 6 palavras em comum), cartão cuja frente não é pergunta;
- **regra de clímax**: emoji e exclamação dupla;
- frases muito longas na prosa.

```bash
python3 tools/check-v5.py curso.html
python3 tools/check-v5.py parts/01-aula.html parts/02-aula.html   # uma parte por aula (recomendado)
```

Só Python 3 padrão. Não altera nada; só imprime.

Dica de fluxo: escreva cada aula num arquivo (`parts/NN-aula.html`), rode o verificador em cada
um ao fechar, e só então concatene (`cat parts/*.html > curso.html`). Assim o grep de jargão e o
teste de duplicação recap↔cartão rodam em 300 linhas, não em 2.500.

### `tools/browser-test.cjs` — teste headless do motor

Abre `curso.html` e `landing.html` em `file://` num Chromium sem janela e prova que o motor
(`curso.js`) está vivo:

fecha o onboarding · roteador por hash (`#trilha`, `#aula-N`) · statcards com tempo total ·
`tempo-badge` após a promessa · clone das figuras para o celular (`.mobfig`) · figura ativa e legenda
da rail · badge fundamento/ferramenta · quiz com feedback · checkbox da prática · "marcar como lido"
→ progresso · recap e reflexão injetados · prática em modo análise com `<details>` · painel jornada ·
painel exercícios · troca de tema · persistência após recarregar · celular sem scroll horizontal ·
landing com os cards. Tira screenshots e lista erros de console.

```bash
npm i -D playwright && npx playwright install chromium
node tools/browser-test.cjs /caminho/do/curso [pasta-de-screenshots]
# ou apontando um playwright já instalado em outro lugar:
PLAYWRIGHT_DIR=/caminho/node_modules/playwright node tools/browser-test.cjs /caminho/do/curso
```

Saída esperada termina em `ERROS: nenhum`. Se algum item vier `AUSENTE`, `false` ou `0`, o
markup da aula não está no contrato (ver `formato-curso-v5/SKILL.md`).

---

## 3. Como usar num curso novo (resumo do fluxo que gerou o curso de origem)

1. Escreva `parts/00-head.html` (cabeçalho + view da trilha) e uma `parts/NN-aula.html` por aula.
2. Ao fechar cada aula: `python3 tools/check-v5.py parts/NN-aula.html` → corrija até zerar avisos, ajuste o `data-tempo` para o estimado (ou acima) e sincronize o card da trilha.
3. Concatene em `curso.html`, escreva `landing.html`, `index.html` (redirect) e `.nojekyll`.
4. `node tools/browser-test.cjs .` → `ERROS: nenhum`.
5. Capa via `capa-arckhe`, `git push`, GitHub Pages, catálogo via `atualiza-portal`.

---

## 4. Estrutura

```
copilot-agentes-kit/
├── README.md
├── kit/                 modelos em markdown (01–10)
├── tools/
│   ├── check-v5.py      verificador por aula (Python 3, sem dependências)
│   └── browser-test.cjs teste headless do motor (Playwright)
├── guia/                página landing + guia de uso (GitHub Pages)
└── capa/capa.png        capa oficial 1280×720
```

## 5. Origem e licença

Conteúdo derivado da formação "Copilot + Agentes para Empresas — Do trabalho com IA à automação
dos processos corporativos" (ARCKHÉ AI, set/2026). Material de pesquisa e ensino; os casos (técnica de
segurança do trabalho, analista de compras, gestora de RH, coordenador financeiro) são fictícios.
Referências oficiais: [Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-365-copilot/) ·
[Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/) ·
[Power Automate](https://learn.microsoft.com/power-automate/) ·
[Power Automate Desktop](https://learn.microsoft.com/power-automate/desktop-flows/) ·
[Power BI Copilot](https://learn.microsoft.com/power-bi/create-reports/copilot-introduction).
