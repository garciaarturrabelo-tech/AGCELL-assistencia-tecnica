# AGCELL-assistencia-tecnica
Loja e assistência técnica TechCell - catálogo, carrinho e pedidos via WhatsApp

## Publicação no GitHub Pages

1. Abra **Settings > Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`.
4. O site ficará disponível em `https://garciaarturrabelo-tech.github.io/AGCELL-assistencia-tecnica/`.

## Login da Área do Lojista

O painel usa Supabase Auth. No projeto Supabase:

1. Em **Authentication > Users**, crie o usuário do lojista com e-mail e senha.
2. Em **Authentication > Settings**, desative novos cadastros públicos para que somente usuários criados pelo administrador possam entrar.
3. Use o botão **Área do Lojista** e entre com o e-mail e a senha cadastrados.

A chave Publishable usada no site é destinada ao navegador. Não coloque uma chave `service_role` no código. Os produtos ainda são salvos no `localStorage` do navegador em que forem alterados.
