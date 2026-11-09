# Roteiros da equipe — Mioora pelo MCP

Cada roteiro diz a ordem das ferramentas. Os parâmetros completos estão no esquema de cada
ferramenta; aqui só o que importa para acertar de primeira. Sempre comece por `obter_contexto`.

## Sumário
- Encontrar e citar
- Ver a tela
- Briefing
- Bot e regras
- Tarefas
- Vocabulário e correções
- Compartilhar
- Números

---

## Encontrar e citar
"O que decidimos sobre X?", "quem falou de Y?", "o que o João disse sobre preço?"

1. `buscar` com `consulta` e, se der, `periodo` (hoje, ontem, 7d, 30d, esta_semana,
   semana_passada, este_mes, mes_passado), `falante`, `equipe` ou `reuniao_id`.
   Filtre antes de paginar. Com `falante`, a `consulta` pode ficar vazia.
2. Para a reunião certa: `obter_reuniao` com `incluir: ["resumo","tarefas","capitulos"]`
   numa chamada só.
3. Para citar palavra por palavra: `obter_transcricao` com `de_s`/`ate_s` em volta do instante.
   Não peça a transcrição inteira de reunião longa.
4. Responda com: reunião (título e data), o que foi dito/decidido, quem, e `[mm:ss]`.

Se `buscar` voltar `truncado`/`tem_mais`, diga que há mais e refine (período, falante).

## Ver a tela
"O que estava no dashboard?", "qual número aparecia no slide?"

1. Ache o instante: `buscar` (falas com `momento_de_tela`, como "estão vendo aqui?",
   "vou compartilhar") ou `obter_transcricao` no trecho.
2. `ver_tela` com `id` e 2 a 4 `instantes` em volta (ex.: `["12:20","12:30","12:45"]`).
   Você recebe as imagens e lê você mesmo.
3. Texto pequeno → repita no mesmo instante com `regiao` (superior-esquerdo,
   superior-direito, inferior-esquerdo, inferior-direito, centro, topo, base, esquerda, direita).
4. Descreva o que viu citando o instante. "Sem imagem" = reunião só de áudio ou instante
   depois do fim; confira a duração em `obter_reuniao`.

Requer `midia:ler`.

## Briefing
"Me prepara para a reunião com o cliente Y", "o que tenho pendente com eles?"

1. Se for da agenda: `listar_eventos_calendario` (de/ate em RFC 3339 com -03:00) → pegue o id.
2. `briefing_da_reuniao` com `evento_id` (ou `reuniao_id`, ou `assunto` + `participantes`).
3. Entregue curto: com quem é, o histórico (últimas reuniões com essas pessoas e datas), o
   que ficou combinado, tarefas abertas e responsáveis, e 3 pontos para levar.

## Bot e regras
### "Por que o Mioora não gravou?" / "deu lobby, negado"
1. `diagnosticar_bot` (por `evento_id`, `reuniao_id` ou período `de`/`ate`; sem filtro vêm só
   os problemas).
2. Explique com as palavras da ferramenta (motivo + correção). Exemplos: `lobby_expirado` →
   o organizador precisa admitir o Mioora ou liberar a sala de espera para convidados
   externos; `bot_negado` → alguém recusou a entrada; `sem_regra` → nenhuma regra mandava
   gravar.
3. Corrija conforme o caso, com `previa=true` primeiro:
   - reunião ainda acontecendo → `tentar_bot_de_novo`;
   - reunião futura → `gravar_evento_calendario` ou `trocar_bot_do_evento`;
   - não era para gravar → `retirar_bot_do_evento`.

### "O Mioora vai entrar na minha reunião de amanhã?"
1. `listar_eventos_calendario` → id do evento.
2. `explicar_gravacao_do_evento` com `id`: diz se entra, com que bot, qual regra decidiu e o
   que mudar (já com a ferramenta e os argumentos).

### Mudar o bot ou a gravação
- Um evento: `gravar_evento_calendario` (colocar), `retirar_bot_do_evento` (tirar),
  `trocar_bot_do_evento` com `bot_id` de `consultar_bots` (trocar numa operação só).
- Série recorrente (ex.: toda daily): `definir_gravacao_do_evento` com `gravar` e
  `aplicar_a: "serie"`.
- Agora, por link (fora da agenda): `enviar_bot_agora` com `link`; acompanhe com
  `status_do_bot`.
- Tirar no meio da reunião: `remover_bot_da_reuniao` (destrutivo; sempre com prévia).
- Ao vivo: `transcricao_ao_vivo`; repita com `desde_s` para só as falas novas.

### Regras automáticas
- Ver a configuração: `listar_regras_de_gravacao`.
- Regra pessoal e bot padrão: `ajustar_minha_regra_de_gravacao` (`ligada`, `alcance`:
  organizados | agenda, `bot`: pessoal ou nome da equipe, ex. "Projetos").
- Regra da organização (só admin): `ajustar_regra_da_organizacao`.
- Não existe regra por tipo de participante, domínio ou palavra-chave. "Gravar toda reunião
  com cliente externo" → o mais perto é a regra pessoal com `alcance: "agenda"` e o bot da
  equipe. Diga isso à pessoa.

## Tarefas
- "Minhas tarefas": `listar_minhas_tarefas` (filtros: `situacao`, `atrasadas`,
  `prazo_periodo`, `q`). Tarefas de todos: `listar_tarefas` (aceita `responsavel`).
- Listas são paginadas (50 por padrão): se vier `tem_mais`, diga e use `proximo_cursor`.
- Criar: `criar_tarefa` (sem `meeting_id` = tarefa pessoal). Editar: `editar_tarefa` com o
  `task_id` da listagem.
- Apagar: `apagar_tarefa` com `tarefa_id`. Não há lixeira: sempre `previa=true` antes e
  confirmação da pessoa.

## Vocabulário e correções
- Nome de produto, cliente ou sigla que a transcrição erra sempre ("Center" → "Sentrya",
  "Pelagia" → "topologia"): `listar_vocabulario` para ver o que já existe →
  `ensinar_vocabulario` com `forma_errada` e `termo_certo` (prévia antes). Vale para a
  organização inteira e corrige na hora todas as transcrições.
- Resumos já prontos só mudam com `regerar_resumo` (assíncrono: confira depois com
  `obter_resumo`). Regerar muda o que todos veem: confirme antes.
- Erro pontual numa fala: `corrigir_trecho_da_transcricao` com `segment_id` de
  `obter_transcricao` e o texto inteiro corrigido. É pessoal (só a pessoa vê).
- Ajustar o resumo só para si: `editar_resumo` / `restaurar_resumo`.
- Título errado ou vazio: `renomear_reuniao`.
- Notas: `listar_notas`, `criar_nota` (com `instante` opcional), `editar_nota`, `apagar_nota`.

## Compartilhar
- Com quem usa o Mioora: `compartilhar_reuniao` com `email` ou `equipe_id` (vem de
  `obter_contexto`). Ver e desfazer: `listar_compartilhamentos`, `descompartilhar_reuniao`.
- Com quem não usa (cliente): `criar_link_publico` (`dias`: 1, 7 ou 30; `email` opcional faz
  o Mioora mandar o link). Qualquer pessoa com o link vê o resumo, e criar outro invalida o
  anterior: prévia e confirmação sempre. Revogar: `revogar_link_publico`.
- O Mioora não envia por Slack, WhatsApp ou CRM. Ofereça o link público ou um texto pronto
  para a pessoa colar.

## Números
"Quantas reuniões tivemos esta semana?", "o bot falhou muito?", "quanto tempo em reunião?"

- `estatisticas_de_reunioes` com `periodo` (ou `de`/`ate`), e `plataforma` ou `equipe` se
  pedido. Nunca some listagens à mão.
- Para entender as falhas, siga com `diagnosticar_bot` no mesmo período.
