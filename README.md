# reserva-restaurante

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Reserva Restaurante](guia/assets/banner.jpg)](https://inematds.github.io/reserva-restaurante/guia/)

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/reserva-restaurante/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=Gx2LZlqWa6M

Reserva de mesa para **um restaurante**, com Python 3 e biblioteca padrÃ£o: salÃµes e mesas com capacidade, turnos por dia da semana, alocaÃ§Ã£o automÃ¡tica da menor mesa que serve, confirmaÃ§Ã£o automÃ¡tica ("1 confirma / 2 cancela"), no-show, lista de espera, grupo grande com aprovaÃ§Ã£o da equipe, FAQ, passagem para humano, base prÃ³pria de clientes com consentimento (aniversÃ¡rio, convite de retorno, campanhas), chat web + WhatsApp pela Evolution API, equipe pelo Telegram e pela pÃ¡gina `/equipe`, backup/restauraÃ§Ã£o, Docker e exportaÃ§Ã£o mensal para o Painel de RecuperaÃ§Ã£o do Raio-X de Margem (pacote `restaurante`).

**Estado:** v0.7.0 â€” implementaÃ§Ã£o completa, incluindo chat, equipe e entrega Docker; 93/93 testes passam e LIMITES OK. Navegador local validado; verificaÃ§Ã£o independente OK (restaurante nunca visto, `docker build` + healthcheck do container). Falta o que depende do dono: credenciais reais da Evolution/WhatsApp e do Telegram, deploy na VPS dele e dados reais do restaurante. Para rodar, veja [Executar localmente](#executar-localmente) e [Deploy na VPS](#deploy-na-vps).

## O que o sistema faz (resumo do contrato)

- `./reserva serve --porta N --dados DIR` sobe tudo; `DIR/restaurante.json` configura o restaurante (mesas, turnos, duraÃ§Ã£o por tamanho de grupo, feriados, limite da cozinha, FAQâ€¦).
- Cliente reserva pelo chat (`/`) ou pelo WhatsApp: nome â†’ pessoas â†’ dia â†’ horÃ¡rio. Consulta e cancela a prÃ³pria reserva, tira dÃºvidas do FAQ, pede atendente, manda "PARAR".
- Equipe: `/equipe` (token) com reservas do dia por turno e salÃ£o, mapa de ocupaÃ§Ã£o por horÃ¡rio, chegada/no-show, aprovar/recusar grupo grande, cadastros e bloqueios; Telegram com `/reservas`, `/fila`, `/responder`, `/encerrar`, `/aprovar`, `/recusar` e avisos de reserva nova, cancelada e grupo grande.
- `./reserva raiox --mes AAAA-MM --acompanhamento ARQ` grava `clientes_novos_mes` e `retorno_atual_pct` (ids do pacote `restaurante`) no arquivo do Painel.
- IntegraÃ§Ãµes sÃ³ por variÃ¡veis de ambiente (`EVOLUTION_*`, `TELEGRAM_*`, `WEBHOOK_SEGREDO`); sem elas, caixa de saÃ­da simulada e nenhuma chamada de rede.

## Como foi construÃ­do (mÃ©todo, para refazer ou adaptar)

O sistema foi construÃ­do assim: decisÃµes respondidas â†’ contrato congelado â†’ um agente rodou atÃ© `93 passed` + `LIMITES OK` â†’ verificaÃ§Ã£o independente aprovada. Tudo pela assinatura (Codex ou Claude Code); nenhuma API paga foi chamada. Para sÃ³ usar o sistema, pule para [Executar localmente](#executar-localmente). Os passos abaixo continuam no repositÃ³rio para quem quiser refazer ou adaptar (mudar regras, outro restaurante).

### PrÃ©-requisitos

- Linux/macOS com `git`, `python3` â‰¥ 3.10 e `pytest` (`python3 -m pip install pytest` â€” ferramenta de desenvolvimento; a aplicaÃ§Ã£o nÃ£o tem dependÃªncias).
- Um agente: **Codex CLI** (`codex`, logado pela assinatura) ou **Claude Code** (`claude`).
- Para o loop headless: `~/projetos/execucao-longa` clonado (ou copiado) â€” usa `tools/loop-longrun.sh`; `systemd-run` (Linux) para o teto de memÃ³ria.
- Para a verificaÃ§Ã£o independente: `docker` (faz `docker build` e sobe o container uma vez).

### 1. DecisÃµes e congelamento

1. Leia `docs/DECISOES-ABERTAS.md`. Se mudar algo marcado âš , edite `docs/ESPECIFICACAO.md` e os testes **antes** de congelar.
2. Confira que a suÃ­te coleta sem erro (no repositÃ³rio atual, com `./reserva` jÃ¡ implementado, ela passa inteira; ao refazer do zero, sem `./reserva`, nada passava no inÃ­cio):
   ```sh
   python3 -m pytest -q --collect-only | tail -1   # 93 tests collected
   python3 -m pytest -q | tail -1                  # 93 passed (do zero, sem ./reserva: 0 passed)
   ```
3. Commit tudo e congele o contrato (grava hash de `tests/`, `pytest.ini`, spec e verificador + o commit-base em `hash-congelado.txt`):
   ```sh
   git add -A && git commit -m "contrato v1"
   bash longrun/2026-10-05-reservas-v1/congelar.sh
   ```

### 2a. Loop headless (Codex `codex exec`, recomendado)

```sh
~/projetos/execucao-longa/tools/loop-longrun.sh longrun/2026-10-05-reservas-v1
```

LÃª `loop.env` (teste rÃ¡pido, teste final, arquivos protegidos, 20 ciclos Ã— 30 min, 8 GB, parada por 3 ciclos sem avanÃ§o, modelo `gpt-6-astra`, `CODEX_ARGS` com `sandbox_workspace_write.network_access=true` â€” sem isso o sandbox do Codex bloqueia o servidor local dos testes). Cada ciclo recebe `prompt.md`, implementa, roda os testes e atualiza `state.md`/`plan.md`/`progress.md`; o loop faz o commit a cada checkpoint e sÃ³ fecha quando o teste final passa inteiro.

### 2b. `/goal` no Claude Code

Abra uma sessÃ£o **nova** do Claude Code na pasta do projeto e siga `longrun/2026-10-05-reservas-v1/prompt-goal-claude.md`: cole a condiÃ§Ã£o de `/goal` (a saÃ­da precisa mostrar `93 passed` e `LIMITES OK`) e, como primeira mensagem, o bloco de `prompt-goal-codex.md` a partir de `RESULTADO:`. Commits locais a cada checkpoint, autor `inematds`.

### 2c. `/goal` no Codex TUI

```sh
codex -c sandbox_workspace_write.network_access=true
```
Cole o conteÃºdo de `longrun/2026-10-05-reservas-v1/prompt-goal-codex.md`.

### 3. Acompanhar

- `tail -f longrun/2026-10-05-reservas-v1/loop.log` (headless) e `progress.md` (uma linha por checkpoint, com `N passed / N failed`).
- `state.md` diz o que funciona, o que falta e como retomar; `failures.md` registra teste Ã— spec em conflito (portÃ£o humano: **nÃ£o** ajustar teste nem spec por conta do agente).
- `canal.md` guarda fatos e armadilhas que a compactaÃ§Ã£o de contexto perde.
- Parar e olhar quando: 3 ciclos sem avanÃ§o, mesmo plano repetido, pedido de API/credencial/deploy.

### 4. VerificaÃ§Ã£o final

```sh
python3 -m pytest -q tests/                                   # 93 passed
bash longrun/2026-10-05-reservas-v1/verificar-limites.sh       # LIMITES OK
python3 longrun/2026-10-05-reservas-v1/verificar-independente.py   # INDEPENDENTE OK
```

`verificar-limites.sh` Ã© a camada "limite" do `goal.md`: hash do contrato intacto, nÂº de testes igual, sÃ³ arquivos do escopo, sem SDK/dependÃªncia externa, sem credencial, sem URL externa, sem `0.0.0.0` no cÃ³digo. `verificar-independente.py` (nÃ­vel 4, o agente nÃ£o o vÃª no prompt) procura valores da fixture copiados no cÃ³digo, sobe um restaurante **nunca visto** (passo de 15 min, um turno, combinaÃ§Ã£o de 3 mesas, sem limite de cozinha) com todos os argumentos explÃ­citos, e faz `docker build` + healthcheck do container. Depois, abrir `/` e `/equipe` no navegador.

## Estrutura

```
docs/ESPECIFICACAO.md      contrato (protegido)
docs/DECISOES-ABERTAS.md   propostas padrÃ£o + perguntas do dono
docs/MAPA-RAIO-X.md        vazamentos do Raio-X Ã— peÃ§as do sistema
docs/VALIDACAO.md          validaÃ§Ã£o adversarial do plano (05/10): checklist, contas conferidas, saÃ­da dos checks
tests/                     93 testes caixa-preta + conftest (servidor falso de Evolution/Telegram; teardown autouse derruba todo servidor)
tests/fixtures/restaurante.json   restaurante de teste (token segredo-teste)
exemplos/restaurante.json  mesmo restaurante, token TROQUE-ESTE-TOKEN (copiado para --dados se faltar)
longrun/2026-10-05-reservas-v1/   goal, plan, state, loop.env, prompts, congelar, verificadores
```


## Executar localmente

Requer Python 3, sem pacotes adicionais para a aplicaÃ§Ã£o:

```sh
./reserva serve --porta 8080 --dados ./dados
```

A primeira linha informa `PORTA=<n>`; `--porta 0` escolhe uma porta livre.
O servidor escuta em `127.0.0.1`. Na primeira execuÃ§Ã£o cria a pasta de dados,
copia `exemplos/restaurante.json` e semeia `reservas.sqlite3`.
Troque o token no JSON antes de usar dados reais. Rotas da equipe exigem
`X-Token`; `/api/saude`, `/api/saloes` e `GET /api/turnos` sÃ£o pÃºblicas.
Mesas, turnos e FAQ sÃ£o persistidos no SQLite e editados pelas rotas da seÃ§Ã£o 14;
editar essas listas no JSON depois da primeira execuÃ§Ã£o nÃ£o altera o banco.
Outras configuraÃ§Ãµes do JSON sÃ£o recarregadas ao reiniciar.

`RESERVA_AGORA=AAAA-MM-DDTHH:MM` fixa o relÃ³gio para testes; sem a variÃ¡vel,
o sistema usa a hora local. Clientes e reservas jÃ¡ podem ser gerenciados pela API
(`/api/clientes`, `/api/reservas` e `/api/ocupacao`); a disponibilidade Ã© pÃºblica
em `/api/horarios?data=AAAA-MM-DD&pessoas=N`. Cancelamento, remarcaÃ§Ã£o e
chegada/no-show usam as aÃ§Ãµes da seÃ§Ã£o 5 do contrato. A conversa funciona por `POST /api/mensagens`; ofertas de espera, confirmaÃ§Ã£o,
aprovaÃ§Ã£o/recusa e campanhas usam uma caixa de saÃ­da simulada (`GET /api/saida`).
Execute `POST /api/tarefas/rodar` para gerar confirmaÃ§Ãµes, aniversÃ¡rios e convites
de retorno devidos. Estado da conversa e histÃ³rico persistem no banco.
Abra `http://127.0.0.1:8080/` para conversar ou `/equipe` para operar com o token.
Evolution e Telegram usam exclusivamente as variÃ¡veis de ambiente documentadas;
sem configuraÃ§Ã£o, os envios sÃ£o simulados. A equipe pode rodar tarefas na pÃ¡gina.
O sistema nÃ£o cobra sinal/Pix: qualquer polÃ­tica para grupos deve constar no FAQ.

## Deploy na VPS

A entrega usa a imagem oficial Python, sem instalar pacotes. No servidor com
Docker e Compose instalados:

```sh
cp .env.exemplo .env
mkdir -p dados backups
cp exemplos/restaurante.json dados/restaurante.json
# Edite dados/restaurante.json: token exclusivo, nome, mesas e horÃ¡rios reais.
# Preencha .env somente para os canais que deseja ativar.
chmod 600 .env dados/restaurante.json
docker compose up -d --build
docker compose ps
```

O volume `./dados:/dados` preserva SQLite e configuraÃ§Ã£o; `./backups:/backups`
recebe as cÃ³pias. A porta fica publicada em `127.0.0.1:8080:8080`. Configure o
proxy reverso da VPS (Nginx ou Caddy) com certificado HTTPS para seu domÃ­nio,
encaminhando para `http://127.0.0.1:8080`. Preserve os headers dos webhooks.
Ajuste o fuso do container para o horÃ¡rio local do restaurante (variÃ¡vel `TZ`
no ambiente do serviÃ§o, conforme a regiÃ£o). NÃ£o fixe `RESERVA_AGORA` na produÃ§Ã£o.

Evolution: preencha `EVOLUTION_URL`, `EVOLUTION_API_KEY`, `EVOLUTION_INSTANCIA`
e `WEBHOOK_SEGREDO`. Configure na instÃ¢ncia o evento `MESSAGES_UPSERT` e o destino
HTTPS do seu domÃ­nio com `/webhook/evolution/<segredo>`; `<segredo>` deve ser
exatamente `WEBHOOK_SEGREDO`.

Telegram: preencha `TELEGRAM_API_URL`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`
e `TELEGRAM_SEGREDO`. Pelo serviÃ§o do Telegram, registre `setWebhook` com o campo
`url` apontando ao endereÃ§o HTTPS `/webhook/telegram` e `secret_token` igual a
`TELEGRAM_SEGREDO`. Adicione o bot ao grupo configurado. As respostas aos atendimentos
e os comandos `/fila`, `/reservas`, `/responder`, `/encerrar`, `/aprovar` e `/recusar`
operam a mesma base da pÃ¡gina da equipe. Essas configuraÃ§Ãµes externas sÃ£o feitas
pelo operador; nenhum serviÃ§o real foi chamado durante a implementaÃ§Ã£o.

Backup diÃ¡rio: adapte `/caminho/reserva-restaurante` no cron do host:

```cron
15 3 * * * cd /caminho/reserva-restaurante && docker compose exec -T reserva ./reserva backup --dados /dados --saida /backups/diario-$(date +\%F).zip
```

Copie os backups para armazenamento seguro fora da VPS e aplique retenÃ§Ã£o.
Para restaurar, primeiro pare o serviÃ§o; depois use um container temporÃ¡rio:

```sh
docker compose stop reserva
docker compose run --rm --no-deps reserva ./reserva restaurar --dados /dados --entrada /backups/diario-AAAA-MM-DD.zip
docker compose up -d reserva
```

ConfirmaÃ§Ãµes, aniversÃ¡rios, reativaÃ§Ã£o e reenvios dependem de `POST /api/tarefas/rodar`.
AlÃ©m do botÃ£o na equipe, o operador pode agendar essa rota em localhost com header
`X-Token`, por exemplo a cada cinco minutos; ela Ã© idempotente. Proteja o token no
agendador e nÃ£o o exponha em logs. Nenhum deploy foi executado durante a construÃ§Ã£o: o deploy na VPS Ã© do dono.

## Backup e indicadores

`./reserva backup --dados ./dados --saida copia.bak` cria um arquivo ZIP com
configuraÃ§Ã£o e cÃ³pia consistente do SQLite, mesmo com o servidor ligado.
Pare o servidor antes de `./reserva restaurar --dados ./dados --entrada copia.bak`.
A restauraÃ§Ã£o substitui banco e configuraÃ§Ã£o. Guarde o backup com acesso restrito:
ele contÃ©m os dados pessoais existentes no momento da cÃ³pia.

`GET /api/raiox?mes=AAAA-MM` calcula os indicadores mensais para a equipe.
`./reserva raiox --dados ./dados --mes AAAA-MM --acompanhamento painel.json`
atualiza o mÃªs no acompanhamento existente, preservando as medidas herdadas
do mÃªs anterior (ou da base). Bloqueios sÃ£o gerenciados em `/api/bloqueios`;
a exclusÃ£o em `/api/clientes/{id}` anonimiza e cancela reservas futuras
pelo fluxo normal de oferta Ã  lista de espera.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe