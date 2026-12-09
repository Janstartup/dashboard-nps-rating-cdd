# dashboard-nps-rating-cdd

Dashboard NPS e Rating por cidades (NPS CDD) para gestores.

**Link do painel:** https://janstartup.github.io/dashboard-nps-rating-cdd/

## Como funciona

- Quem abre o link vê o painel já preenchido com a última base salva. Não precisa de senha nem de arquivo.
- Para atualizar: clique em **🔐 Entrar**, carregue os arquivos **NPS** e **RATING** do dia em **📁 Carregar Arquivos** e clique em **☁️ Salvar para todos**.
- Qualquer pessoa pode carregar os próprios arquivos para ver outra base. Isso não muda os dados salvos.

Os dados ficam no Supabase (projeto `nps-cdd`): os arquivos na pasta `bases` e o registro de cada carga na tabela `cargas`. Só um usuário logado consegue gravar.
