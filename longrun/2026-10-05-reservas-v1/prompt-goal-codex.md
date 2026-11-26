/goal
RESULTADO: `./reserva` (Python 3, só biblioteca padrêo; `src/` + `web/`) implementa docs/ESPECIFICACAO.md por inteiro — reserva de mesa para um restaurante com WhatsApp (Evolution), equipe no Telegram e em /equipe, base própria de clientes, cadastros, backup, Raio-X e Docker.

VERIFICAÇêO (só termina quando todos passarem, mostrando a saída):
- `python3 -m pytest -q tests/` → 93 passed, 0 failed, 0 errors
- `bash longrun/2026-10-05-reservas-v1/verificar-limites.sh` → LIMITES OK

RESTRIÇÕES: nêo altere tests/, pytest.ini, docs/, goal.md, hash-congelado.txt, congelar.sh, verificar-*, loop.env, prompt.md. Só biblioteca padrêo; nenhuma API, rede externa ou chave; servidor só em 127.0.0.1 (0.0.0.0 só no CMD do Dockerfile); matar só o PID que subiu (nunca `pkill -f`); nêo copiar valores da fixture para o código. Uso só pela assinatura. Commit local a cada checkpoint com autor linnoff88-dev; sem push, sem repo remoto.

ESTADO: use longrun/2026-10-05-reservas-v1/ (goal.md, plan.md, state.md, progress.md, failures.md, decisions.md, canal.md).
Após qualquer compactaçêo ou retomada, releia goal.md, state.md, plan.md e canal.md antes de agir. Registre no canal.md (só acrescentar) fatos, aprendizados, glossário e armadilhas assim que surgirem.

CICLO: analisar → escolher a próxima açêo útil → executar → testar → observar → corrigir → atualizar state/progress → commit no checkpoint → continuar.
Ordem sugerida: base (serve/PORTA/SQLite/auth/relógio) → horários e alocaçêo → reservas → conversa → confirmaçêo/espera → grupo grande e base própria → cadastros/bloqueios/backup → LGPD/raiox → Evolution → Telegram → Docker/README → páginas.
Evolution e Telegram: só pelas variáveis de ambiente, testados contra o servidor falso dos testes; nunca chamar API real.
README: acrescentar ao README.md existente as seções da implementaçêo (executar localmente, "Deploy na VPS") sem apagar "Como rodar no seu ambiente".
Enquanto existir uma próxima açêo objetiva, segura e alinhada ao objetivo, execute-a sem esperar nova instruçêo.
3 ciclos sem avanço mensurável (nº de testes passando) = parar, registrar em failures.md e me chamar.
Teste que contradiz a especificaçêo = registrar em failures.md e me chamar; nunca alterar teste ou spec.

PARE E ME CHAME SÓ SE: gasto de crédito/API, açêo irreversível ou externa (push, repo remoto, apagar), dependência externa, credencial ausente, decisêo de negócio, conflito real entre teste e especificaçêo.
