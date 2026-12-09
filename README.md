# dashboard-nps-rating-cdd

Dashboard NPS e Rating por cidades (NPS CDD).

| Link | Para quem | O que faz |
|---|---|---|
| https://janstartup.github.io/dashboard-nps-rating-cdd/ | Gestores | Só visualiza os últimos dados salvos. Sem senha. Dá para filtrar cidades e exportar o NPS CDD em Excel. |
| https://janstartup.github.io/dashboard-nps-rating-cdd/admin.html | Administradores | Pede login. Carrega os arquivos NPS e RATING e salva para todos. |

## Atualizar o painel

1. Abra o link de administrador e entre com seu e-mail e senha.
2. Clique em **📁 Carregar Arquivos** e escolha o NPS e o RATING do dia.
3. Clique em **☁️ Salvar para todos**. O link dos gestores passa a mostrar essa base.

## Onde ficam os dados

Supabase, projeto `nps-cdd`: arquivos na pasta `bases` e o registro de cada carga na tabela `cargas`.
Qualquer pessoa pode ler. Só `estudajanison@gmail.com` e `jansambev@gmail.com` podem gravar (regra no banco).
Logins são criados no painel do Supabase (Authentication → Users); o cadastro pelo site está desligado.
