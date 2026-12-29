# Chuta Xuta 1.60.4 — jogo cancelado

- Em Mais > Gestão do jogo, cancelar exige confirmação. Reabrir repõe as inscrições anteriores; os sorteios locais são limpos.
- O estado é partilhado no servidor por game_key. Durante o cancelamento, as três contagens do jogo são 0, as inscrições ficam escondidas/bloqueadas e não são possíveis novos sorteios. O histórico de presenças e pagamentos não é alterado; o próximo ciclo não herda o cancelamento.
- A API antiga continua a responder, mas clientes antigos não mostram o aviso de cancelamento. O servidor rejeita as alterações ao jogo cancelado.
- O botão só fica ativo após receber cancel_api=1. Para ativar, atualizar Code.gs no projeto Apps Script existente, mantendo ChutaXuta_v160.gs e a mesma implementação Web App (/exec). Em Implementar > Gerir implementações, editar a implementação existente e selecionar Nova versão; não criar outro URL. Não reinstalar triggers nem alterar a folha.
- Sem controlo de administrador adicional: aplica-se a mesma política de acesso das definições de jogo existentes.
- Testes locais com dados simulados: node scripts/test_cancel_game.cjs. Não se deve cancelar um jogo real como teste.
