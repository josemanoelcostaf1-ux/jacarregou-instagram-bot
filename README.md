# jacarregou-instagram-bot

Publica no Instagram do Já Carregou os itens de `queue.json` na data marcada, pelo GitHub Actions, com o computador ligado ou não. Mesmo código dos robôs da Focomob e da Foco Ener, em repositório separado.

**Situação em 30/12/2026:** repositório criado, fila vazia. Falta conectar a conta @jacarregou (passos abaixo). Sem os segredos, o robô roda e não publica nada.

## Regra de aprovação
Um item só sai com `"approved": true`. Esse campo só é gravado pelo `pdca.py enfileirar`, que exige a peça no estado `liberado`, ou seja, com o OK do José.

## O que só o José pode fazer
1. Deixar o @jacarregou como conta profissional.
2. No aplicativo da Meta (developers.facebook.com), adicionar o @jacarregou como testador do Instagram e aceitar o convite no Instagram, em Apps e sites.
3. Gerar o token da conta e anotar o ID.
4. Gravar os segredos nesta pasta (o terminal pede o valor; nunca colar no chat):
   - `gh secret set IG_USER_ID`
   - `gh secret set IG_ACCESS_TOKEN`
   - `gh secret set GH_PAT` (só deste repositório, permissão Secrets: Read and write, para renovar o acesso sozinho)
5. Rodar o workflow "Verificar conexão com o Instagram", que só lê.

O repositório precisa ser público, porque o Instagram baixa as mídias por link. Nada interno entra aqui.

## Horários
Feed às 12h e story às 18h de Fortaleza. O agendador do GitHub pode atrasar; por isso há gatilhos antes de cada horário. O story publicado pelo robô não aceita figurinha de link.

## Testar sem publicar
`DRY_RUN=1 python poster.py`
