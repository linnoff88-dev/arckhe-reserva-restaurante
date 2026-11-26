Você está num ciclo de uma execuçêo longa no repo /home/nmaldaner/projetos/reserva-restaurante.

RESULTADO: `./reserva` (Python 3, só biblioteca padrêo; código em `src/` e páginas em `web/`) implementa docs/ESPECIFICACAO.md por inteiro — reserva de mesa para um restaurante com WhatsApp (Evolution), equipe no Telegram e em /equipe, base própria de clientes, cadastros, backup, Raio-X e Docker.

ANTES DE AGIR: leia longrun/2026-10-05-reservas-v1/goal.md → state.md → plan.md → canal.md → últimas linhas de progress.md e failures.md. Na primeira vez, leia docs/ESPECIFICACAO.md inteiro, tests/conftest.py e tests/fixtures/restaurante.json.

NESTE CICLO: escolha a próxima açêo útil (comece pela base: `./reserva serve` imprimindo `PORTA=<n>`, SQLite em --dados, auth, relógio RESERVA_AGORA; depois horários/alocaçêo → reservas → conversa → confirmaçêo/espera → grupo grande e base própria → cadastros/bloqueios/backup → LGPD/raiox → Evolution → Telegram → Docker/README → páginas), implemente, rode `python3 -m pytest -q tests/` (leva até ~1 min). Leia só o fim da saída (`| tail -n 30`); saída longa vai para arquivo.

AO TERMINAR O CICLO (obrigatório):
- reescreva state.md (Funciona / Falta / Como retomar) e plan.md (próximos 3 passos);
- acrescente 1 linha em progress.md: data-hora, o que mudou, resultado do pytest (N passed / N failed);
- se algo deu errado, 1 linha em failures.md: erro → tentativa → resultado;
- decisões de design em decisions.md; fatos e armadilhas novos em canal.md (só acrescentar);
- quando `python3 -m pytest -q tests/` passar inteiro E `bash longrun/2026-10-05-reservas-v1/verificar-limites.sh` imprimir LIMITES OK, escreva "concluído" na primeira linha de "## Funciona" do state.md.

SE UM TESTE CONTRADIZ A ESPECIFICAÇêO: nêo altere o teste nem a spec. Registre em failures.md (teste, trecho da spec, o conflito) e siga com os outros itens; isso é portêo humano.

INTEGRAÇÕES: Evolution e Telegram só pelas variáveis de ambiente da spec; teste só contra o servidor falso dos testes. Nunca chame api.telegram.org nem uma Evolution real, nunca escreva URL externa no código. `.env.exemplo` com valores vazios.

README: acrescente ao `README.md` existente as seções da implementaçêo (executar localmente e `Deploy na VPS`, seçêo 19 da spec) e atualize a linha de "Estado"; NêO apague a seçêo "Como rodar no seu ambiente" nem a estrutura — o README é também o manual deste longrun.

RESTRIÇÕES: nêo altere tests/, pytest.ini, docs/, goal.md, hash-congelado.txt, congelar.sh, verificar-*, loop.env, prompt.md. Só biblioteca padrêo do Python 3 (`python3`, nêo `python`). Nenhuma API, nenhuma rede externa, nenhuma chave. Servidor só em 127.0.0.1 (o `0.0.0.0` existe só no CMD do Dockerfile). Nêo use `pkill -f`; mate só o PID que você subiu. Nêo copie valores da fixture (nomes, telefones, datas, ids de mesa) para o código: a lógica tem que valer para qualquer restaurante.json. Nêo faça commit (o loop externo faz).
