# Mioora para Claude Code e Codex

Plugin e skill da Flowbix para usar o **Mioora** (reuniões gravadas, transcritas e resumidas)
direto do Claude Code, pelo servidor MCP `https://app.mioora.ai/api/mcp`.

Com ele, o agente consegue, entre outras coisas:

- encontrar e citar o que foi dito e decidido, com reunião, data e instante `[mm:ss]`;
- **ver a tela da gravação** num instante (slide, dashboard, planilha) e ampliar uma região;
- montar um **briefing** antes de uma reunião (histórico, combinados, tarefas abertas);
- **diagnosticar o bot** (lobby expirado, entrada negada, sem regra) e corrigir: tentar de
  novo, colocar, retirar ou trocar o bot de um evento, gravar uma série recorrente;
- explicar e ajustar as **regras de gravação automática** e o bot padrão;
- listar, criar, editar e apagar **tarefas**;
- ensinar o **vocabulário** da organização (nomes de produtos e clientes), corrigir trechos,
  editar e regerar resumos, notas, compartilhar e criar link público;
- responder números ("quantas reuniões tivemos esta semana?", taxa de falha do bot).

Tudo que altera dados pede a prévia (`previa=true`) e a confirmação da pessoa antes.

## Instalar no Claude Code (recomendado)

Dentro do Claude Code:

```
/plugin marketplace add Flowbix/mcp-mioora-skill
/plugin install mioora@flowbix-mioora
```

Depois faça o login no Mioora: `/mcp` → **mioora** → **Authenticate**. No navegador, confira a
conta e permita as permissões. Para a experiência completa, permita todas (consultar, tela da
gravação, agenda, ações e edição).

> O repositório é privado: quem instala precisa ter acesso a ele no GitHub. O Claude Code usa
> as credenciais do git da máquina.

Para atualizar depois: `/plugin marketplace update flowbix-mioora`.

## Sem o plugin (só o MCP)

```bash
claude mcp add --scope user --transport http mioora https://app.mioora.ai/api/mcp
```

E copie `plugins/mioora/skills/mioora` para `~/.claude/skills/mioora` para ter os roteiros.

## Codex

```bash
codex mcp add mioora --url https://app.mioora.ai/api/mcp
codex mcp login mioora
```

E cole o conteúdo de [`codex/AGENTS.md`](codex/AGENTS.md) em `~/.codex/AGENTS.md`.

## Claude Desktop / claude.ai

Settings → Connectors → **Add custom connector** → `https://app.mioora.ai/api/mcp`.

## Experimente

- "Consulte meu contexto no Mioora."
- "O que decidimos sobre o preço com o cliente X no mês passado? Cite os trechos."
- "Na última reunião com Y, o que estava na tela quando falaram do dashboard?"
- "Me prepara para a minha próxima reunião."
- "Por que o Mioora não gravou as reuniões de hoje? Como corrijo?"
- "Ensine ao Mioora que 'Center' é 'Sentrya' — me mostre a prévia."
- "Quantas reuniões tivemos esta semana e quantas falharam?"

## Estrutura

```
.claude-plugin/marketplace.json     # marketplace "flowbix-mioora"
plugins/mioora/
├── .claude-plugin/plugin.json
├── .mcp.json                       # servidor mioora (HTTP + OAuth)
└── skills/mioora/
    ├── SKILL.md                    # conexão, segurança, limites
    └── references/
        ├── roteiros.md             # roteiros por tipo de pedido
        └── conexao.md              # instalação e problemas comuns
codex/AGENTS.md                     # a mesma orientação para o Codex
```

Problemas de conexão: veja
[`plugins/mioora/skills/mioora/references/conexao.md`](plugins/mioora/skills/mioora/references/conexao.md).
