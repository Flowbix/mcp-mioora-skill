# Conectar o Mioora — instalação e problemas comuns

Endereço único: `https://app.mioora.ai/api/mcp` (transporte HTTP, login OAuth).
Guia público: https://app.mioora.ai/api/primeiros-passos

## Claude Code — pelo plugin (recomendado)
Dentro do Claude Code:
```
/plugin marketplace add Flowbix/mcp-mioora-skill
/plugin install mioora@flowbix-mioora
```
O plugin já configura o servidor e traz esta skill. Depois: `/mcp` → **mioora** →
**Authenticate**. Repositório privado: é preciso ter acesso a ele no GitHub (o Claude Code usa
as credenciais do git da máquina).

## Claude Code — manual
```bash
claude mcp add --scope user --transport http mioora https://app.mioora.ai/api/mcp
```
Depois, dentro do Claude Code: `/mcp` → **mioora** → **Authenticate**.

- `--scope user` vale para todas as pastas. Sem ele, o servidor fica preso à pasta onde o
  comando rodou (erro comum: instalar dentro de `~/.ssh` ou de um projeto).
- Já instalado em outra pasta? `claude mcp remove mioora` e adicione de novo com
  `--scope user`.

## Claude Desktop / claude.ai
Settings → Connectors → **Add custom connector** → URL `https://app.mioora.ai/api/mcp` →
conectar e autorizar.

## Codex
```bash
codex mcp add mioora --url https://app.mioora.ai/api/mcp
codex mcp login mioora
```
Ou, em `~/.codex/config.toml`:
```toml
[mcp_servers.mioora]
url = "https://app.mioora.ai/api/mcp"
```
e depois `codex mcp login mioora`. Exige uma versão recente do Codex CLI com servidores
HTTP e login OAuth; se o comando não existir, atualize o Codex.

## Na tela de autorização do Mioora
Confira a conta (nome, e-mail, organização) e as permissões. Para a experiência completa,
permita todas:

| Permissão | Libera |
|---|---|
| reunioes:ler, transcricoes:ler, resumos:ler, tarefas:ler | Consultar reuniões, falas, resumos e tarefas |
| midia:ler | Ver a tela da gravação (`ver_tela`) e baixar mídia |
| agenda:ler | Agenda, disponibilidade, bots, regras e diagnóstico do bot |
| acoes:executar | Colocar/tirar/trocar o bot, regras, criar reunião, criar/editar/apagar tarefa |
| reunioes:editar | Vocabulário, correções, resumo, notas, compartilhamento e link público |

A tela avisa em destaque quando o aplicativo poderá agir ou editar em seu nome.

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Ferramentas `mioora` não aparecem | Servidor em outra pasta, ou sessão aberta antes do login | `claude mcp get mioora`; reinstalar com `--scope user`; reconectar em `/mcp` ou abrir sessão nova |
| "needs authentication" | Login nunca feito ou expirado | `/mcp` → mioora → Authenticate |
| "não tem o escopo …" / 403 de escopo | Autorização antiga, de antes da permissão nova | `/mcp` → mioora → Authenticate de novo e permitir a permissão pedida |
| "esta ferramenta age como uma pessoa" | Conectado com chave da organização | Usar login pessoal (OAuth) ou chave pessoal |
| Erro de plano / funcionalidade indisponível | Plano da organização sem Integrações | Falar com quem administra o Mioora |
| "não encontramos essa reunião" | Quase sempre: reunião de outra pessoa ou id errado | Achar o id com `buscar` ou `listar_reunioes` |
| Ferramentas novas não aparecem após atualização do Mioora | Catálogo carregado no início da sessão | Reconectar em `/mcp` |

Nunca coloque a chave de API na URL nem a cole no chat. Se usar chave pessoal em vez de
OAuth, ela vai no cabeçalho `Authorization: Bearer …` da configuração do cliente.
