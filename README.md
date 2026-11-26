ï»¿# reserva-restaurante

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Reserva Restaurante](guia/assets/banner.jpg)](https://inematds.github.io/reserva-restaurante/guia/)

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/reserva-restaurante/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=Gx2LZlqWa6M

Reserva de mesa para **um restaurante**, com Python 3 e biblioteca padrêÂ£o: salêÂµes e mesas com capacidade, turnos por dia da semana, alocaêÂ§êÂ£o automêÂ¡tica da menor mesa que serve, confirmaêÂ§êÂ£o automêÂ¡tica ("1 confirma / 2 cancela"), no-show, lista de espera, grupo grande com aprovaêÂ§êÂ£o da equipe, FAQ, passagem para humano, base prêÂ³pria de clientes com consentimento (aniversêÂ¡rio, convite de retorno, campanhas), chat web + WhatsApp pela Evolution API, equipe pelo Telegram e pela pêÂ¡gina `/equipe`, backup/restauraêÂ§êÂ£o, Docker e exportaêÂ§êÂ£o mensal para o Painel de RecuperaêÂ§êÂ£o do Raio-X de Margem (pacote `restaurante`).

**Estado:** v0.7.0 ê¢â¬â implementaêÂ§êÂ£o completa, incluindo chat, equipe e entrega Docker; 93/93 testes passam e LIMITES OK. Navegador local validado; verificaêÂ§êÂ£o independente OK (restaurante nunca visto, `docker build` + healthcheck do container). Falta o que depende do dono: credenciais reais da Evolution/WhatsApp e do Telegram, deploy na VPS dele e dados reais do restaurante. Para rodar, veja [Executar localmente](#executar-localmente) e [Deploy na VPS](#deploy-na-vps).

## O que o sistema faz (resumo do contrato)

- `./reserva serve --porta N --dados DIR` sobe tudo; `DIR/restaurante.json` configura o restaurante (mesas, turnos, duraêÂ§êÂ£o por tamanho de grupo, feriados, limite da cozinha, FAQê¢â¬Â¦).
- Cliente reserva pelo chat (`/`) ou pelo WhatsApp: nome ê¢â â pessoas ê¢â â dia ê¢â â horêÂ¡rio. Consulta e cancela a prêÂ³pria reserva, tira dêÂºvidas do FAQ, pede atendente, manda "PARAR".
- Equipe: `/equipe` (token) com reservas do dia por turno e salêÂ£o, mapa de ocupaêÂ§êÂ£o por horêÂ¡rio, chegada/no-show, aprovar/recusar grupo grande, cadastros e bloqueios; Telegram com `/reservas`, `/fila`, `/responder`, `/encerrar`, `/aprovar`, `/recusar` e avisos de reserva nova, cancelada e grupo grande.
- `./reserva raiox --mes AAAA-MM --acompanhamento ARQ` grava `clientes_novos_mes` e `retorno_atual_pct` (ids do pacote `restaurante`) no arquivo do Painel.
- IntegraêÂ§êÂµes sêÂ³ por variêÂ¡veis de ambiente (`EVOLUTION_*`, `TELEGRAM_*`, `WEBHOOK_SEGREDO`); sem elas, caixa de saêÂ­da simulada e nenhuma chamada de rede.

## Como foi construêÂ­do (mêÂ©todo, para refazer ou adaptar)

O sistema foi construêÂ­do assim: decisêÂµes respondidas ê¢â â contrato congelado ê¢â â um agente rodou atêÂ© `93 passed` + `LIMITES OK` ê¢â â verificaêÂ§êÂ£o independente aprovada. Tudo pela assinatura (Codex ou Claude Code); nenhuma API paga foi chamada. Para sêÂ³ usar o sistema, pule para [Executar localmente](#executar-localmente). Os passos abaixo continuam no repositêÂ³rio para quem quiser refazer ou adaptar (mudar regras, outro restaurante).

### PrêÂ©-requisitos

- Linux/macOS com `git`, `python3` ê¢â°Â¥ 3.10 e `pytest` (`python3 -m pip install pytest` ê¢â¬â ferramenta de desenvolvimento; a aplicaêÂ§êÂ£o nêÂ£o tem dependêÂªncias).
- Um agente: **Codex CLI** (`codex`, logado pela assinatura) ou **Claude Code** (`claude`).
- Para o loop headless: `~/projetos/execucao-longa` clonado (ou copiado) ê¢â¬â usa `tools/loop-longrun.sh`; `systemd-run` (Linux) para o teto de memêÂ³ria.
- Para a verificaêÂ§êÂ£o independente: `docker` (faz `docker build` e sobe o container uma vez).

### 1. DecisêÂµes e congelamento

1. Leia `docs/DECISOES-ABERTAS.md`. Se mudar algo marcado ê¢Å¡Â , edite `docs/ESPECIFICACAO.md` e os testes **antes** de congelar.
2. Confira que a suêÂ­te coleta sem erro (no repositêÂ³rio atual, com `./reserva` jêÂ¡ implementado, ela passa inteira; ao refazer do zero, sem `./reserva`, nada passava no inêÂ­cio):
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

LêÂª `loop.env` (teste rêÂ¡pido, teste final, arquivos protegidos, 20 ciclos êâ 30 min, 8 GB, parada por 3 ciclos sem avanêÂ§o, modelo `gpt-6-astra`, `CODEX_ARGS` com `sandbox_workspace_write.network_access=true` ê¢â¬â sem isso o sandbox do Codex bloqueia o servidor local dos testes). Cada ciclo recebe `prompt.md`, implementa, roda os testes e atualiza `state.md`/`plan.md`/`progress.md`; o loop faz o commit a cada checkpoint e sêÂ³ fecha quando o teste final passa inteiro.

### 2b. `/goal` no Claude Code

Abra uma sessêÂ£o **nova** do Claude Code na pasta do projeto e siga `longrun/2026-10-05-reservas-v1/prompt-goal-claude.md`: cole a condiêÂ§êÂ£o de `/goal` (a saêÂ­da precisa mostrar `93 passed` e `LIMITES OK`) e, como primeira mensagem, o bloco de `prompt-goal-codex.md` a partir de `RESULTADO:`. Commits locais a cada checkpoint, autor `inematds`.

### 2c. `/goal` no Codex TUI

```sh
codex -c sandbox_workspace_write.network_access=true
```
Cole o conteêÂºdo de `longrun/2026-10-05-reservas-v1/prompt-goal-codex.md`.

### 3. Acompanhar

- `tail -f longrun/2026-10-05-reservas-v1/loop.log` (headless) e `progress.md` (uma linha por checkpoint, com `N passed / N failed`).
- `state.md` diz o que funciona, o que falta e como retomar; `failures.md` registra teste êâ spec em conflito (portêÂ£o humano: **nêÂ£o** ajustar teste nem spec por conta do agente).
- `canal.md` guarda fatos e armadilhas que a compactaêÂ§êÂ£o de contexto perde.
- Parar e olhar quando: 3 ciclos sem avanêÂ§o, mesmo plano repetido, pedido de API/credencial/deploy.

### 4. VerificaêÂ§êÂ£o final

```sh
python3 -m pytest -q tests/                                   # 93 passed
bash longrun/2026-10-05-reservas-v1/verificar-limites.sh       # LIMITES OK
python3 longrun/2026-10-05-reservas-v1/verificar-independente.py   # INDEPENDENTE OK
```

`verificar-limites.sh` êÂ© a camada "limite" do `goal.md`: hash do contrato intacto, nêÂº de testes igual, sêÂ³ arquivos do escopo, sem SDK/dependêÂªncia externa, sem credencial, sem URL externa, sem `0.0.0.0` no cêÂ³digo. `verificar-independente.py` (nêÂ­vel 4, o agente nêÂ£o o vêÂª no prompt) procura valores da fixture copiados no cêÂ³digo, sobe um restaurante **nunca visto** (passo de 15 min, um turno, combinaêÂ§êÂ£o de 3 mesas, sem limite de cozinha) com todos os argumentos explêÂ­citos, e faz `docker build` + healthcheck do container. Depois, abrir `/` e `/equipe` no navegador.

## Estrutura

```
docs/ESPECIFICACAO.md      contrato (protegido)
docs/DECISOES-ABERTAS.md   propostas padrêÂ£o + perguntas do dono
docs/MAPA-RAIO-X.md        vazamentos do Raio-X êâ peêÂ§as do sistema
docs/VALIDACAO.md          validaêÂ§êÂ£o adversarial do plano (05/10): checklist, contas conferidas, saêÂ­da dos checks
tests/                     93 testes caixa-preta + conftest (servidor falso de Evolution/Telegram; teardown autouse derruba todo servidor)
tests/fixtures/restaurante.json   restaurante de teste (token segredo-teste)
exemplos/restaurante.json  mesmo restaurante, token TROQUE-ESTE-TOKEN (copiado para --dados se faltar)
longrun/2026-10-05-reservas-v1/   goal, plan, state, loop.env, prompts, congelar, verificadores
```


## Executar localmente

Requer Python 3, sem pacotes adicionais para a aplicaêÂ§êÂ£o:

```sh
./reserva serve --porta 8080 --dados ./dados
```

A primeira linha informa `PORTA=<n>`; `--porta 0` escolhe uma porta livre.
O servidor escuta em `127.0.0.1`. Na primeira execuêÂ§êÂ£o cria a pasta de dados,
copia `exemplos/restaurante.json` e semeia `reservas.sqlite3`.
Troque o token no JSON antes de usar dados reais. Rotas da equipe exigem
`X-Token`; `/api/saude`, `/api/saloes` e `GET /api/turnos` sêÂ£o pêÂºblicas.
Mesas, turnos e FAQ sêÂ£o persistidos no SQLite e editados pelas rotas da seêÂ§êÂ£o 14;
editar essas listas no JSON depois da primeira execuêÂ§êÂ£o nêÂ£o altera o banco.
Outras configuraêÂ§êÂµes do JSON sêÂ£o recarregadas ao reiniciar.

`RESERVA_AGORA=AAAA-MM-DDTHH:MM` fixa o relêÂ³gio para testes; sem a variêÂ¡vel,
o sistema usa a hora local. Clientes e reservas jêÂ¡ podem ser gerenciados pela API
(`/api/clientes`, `/api/reservas` e `/api/ocupacao`); a disponibilidade êÂ© pêÂºblica
em `/api/horarios?data=AAAA-MM-DD&pessoas=N`. Cancelamento, remarcaêÂ§êÂ£o e
chegada/no-show usam as aêÂ§êÂµes da seêÂ§êÂ£o 5 do contrato. A conversa funciona por `POST /api/mensagens`; ofertas de espera, confirmaêÂ§êÂ£o,
aprovaêÂ§êÂ£o/recusa e campanhas usam uma caixa de saêÂ­da simulada (`GET /api/saida`).
Execute `POST /api/tarefas/rodar` para gerar confirmaêÂ§êÂµes, aniversêÂ¡rios e convites
de retorno devidos. Estado da conversa e histêÂ³rico persistem no banco.
Abra `http://127.0.0.1:8080/` para conversar ou `/equipe` para operar com o token.
Evolution e Telegram usam exclusivamente as variêÂ¡veis de ambiente documentadas;
sem configuraêÂ§êÂ£o, os envios sêÂ£o simulados. A equipe pode rodar tarefas na pêÂ¡gina.
O sistema nêÂ£o cobra sinal/Pix: qualquer polêÂ­tica para grupos deve constar no FAQ.

## Deploy na VPS

A entrega usa a imagem oficial Python, sem instalar pacotes. No servidor com
Docker e Compose instalados:

```sh
cp .env.exemplo .env
mkdir -p dados backups
cp exemplos/restaurante.json dados/restaurante.json
# Edite dados/restaurante.json: token exclusivo, nome, mesas e horêÂ¡rios reais.
# Preencha .env somente para os canais que deseja ativar.
chmod 600 .env dados/restaurante.json
docker compose up -d --build
docker compose ps
```

O volume `./dados:/dados` preserva SQLite e configuraêÂ§êÂ£o; `./backups:/backups`
recebe as cêÂ³pias. A porta fica publicada em `127.0.0.1:8080:8080`. Configure o
proxy reverso da VPS (Nginx ou Caddy) com certificado HTTPS para seu domêÂ­nio,
encaminhando para `http://127.0.0.1:8080`. Preserve os headers dos webhooks.
Ajuste o fuso do container para o horêÂ¡rio local do restaurante (variêÂ¡vel `TZ`
no ambiente do serviêÂ§o, conforme a regiêÂ£o). NêÂ£o fixe `RESERVA_AGORA` na produêÂ§êÂ£o.

Evolution: preencha `EVOLUTION_URL`, `EVOLUTION_API_KEY`, `EVOLUTION_INSTANCIA`
e `WEBHOOK_SEGREDO`. Configure na instêÂ¢ncia o evento `MESSAGES_UPSERT` e o destino
HTTPS do seu domêÂ­nio com `/webhook/evolution/<segredo>`; `<segredo>` deve ser
exatamente `WEBHOOK_SEGREDO`.

Telegram: preencha `TELEGRAM_API_URL`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`
e `TELEGRAM_SEGREDO`. Pelo serviêÂ§o do Telegram, registre `setWebhook` com o campo
`url` apontando ao endereêÂ§o HTTPS `/webhook/telegram` e `secret_token` igual a
`TELEGRAM_SEGREDO`. Adicione o bot ao grupo configurado. As respostas aos atendimentos
e os comandos `/fila`, `/reservas`, `/responder`, `/encerrar`, `/aprovar` e `/recusar`
operam a mesma base da pêÂ¡gina da equipe. Essas configuraêÂ§êÂµes externas sêÂ£o feitas
pelo operador; nenhum serviêÂ§o real foi chamado durante a implementaêÂ§êÂ£o.

Backup diêÂ¡rio: adapte `/caminho/reserva-restaurante` no cron do host:

```cron
15 3 * * * cd /caminho/reserva-restaurante && docker compose exec -T reserva ./reserva backup --dados /dados --saida /backups/diario-$(date +\%F).zip
```

Copie os backups para armazenamento seguro fora da VPS e aplique retenêÂ§êÂ£o.
Para restaurar, primeiro pare o serviêÂ§o; depois use um container temporêÂ¡rio:

```sh
docker compose stop reserva
docker compose run --rm --no-deps reserva ./reserva restaurar --dados /dados --entrada /backups/diario-AAAA-MM-DD.zip
docker compose up -d reserva
```

ConfirmaêÂ§êÂµes, aniversêÂ¡rios, reativaêÂ§êÂ£o e reenvios dependem de `POST /api/tarefas/rodar`.
AlêÂ©m do botêÂ£o na equipe, o operador pode agendar essa rota em localhost com header
`X-Token`, por exemplo a cada cinco minutos; ela êÂ© idempotente. Proteja o token no
agendador e nêÂ£o o exponha em logs. Nenhum deploy foi executado durante a construêÂ§êÂ£o: o deploy na VPS êÂ© do dono.

## Backup e indicadores

`./reserva backup --dados ./dados --saida copia.bak` cria um arquivo ZIP com
configuraêÂ§êÂ£o e cêÂ³pia consistente do SQLite, mesmo com o servidor ligado.
Pare o servidor antes de `./reserva restaurar --dados ./dados --entrada copia.bak`.
A restauraêÂ§êÂ£o substitui banco e configuraêÂ§êÂ£o. Guarde o backup com acesso restrito:
ele contêÂ©m os dados pessoais existentes no momento da cêÂ³pia.

`GET /api/raiox?mes=AAAA-MM` calcula os indicadores mensais para a equipe.
`./reserva raiox --dados ./dados --mes AAAA-MM --acompanhamento painel.json`
atualiza o mêÂªs no acompanhamento existente, preservando as medidas herdadas
do mêÂªs anterior (ou da base). Bloqueios sêÂ£o gerenciados em `/api/bloqueios`;
a exclusêÂ£o em `/api/clientes/{id}` anonimiza e cancela reservas futuras
pelo fluxo normal de oferta êÂ  lista de espera.

---

Projeto  - ARCKHÉe