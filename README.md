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
3. Em **Authentication > URL Configuration > Redirect URLs**, adicione `https://garciaarturrabelo-tech.github.io/AGCELL-assistencia-tecnica/`.
4. Use o botão **Área do Lojista** e entre com o e-mail e a senha cadastrados.

No login, **Esqueci minha senha** envia um link de recuperação para o e-mail. Depois de entrar no painel, use o formulário **Alterar senha** para trocar a senha diretamente.

## Produtos compartilhados no site

Os produtos são armazenados no banco Supabase, então inclusões, edições e exclusões feitas pelo lojista aparecem para todos os visitantes. No **SQL Editor** do Supabase, execute este SQL uma vez para criar a tabela, habilitar leitura pública e permitir alterações apenas para usuários autenticados:

```sql
create table if not exists public.products (
  id text primary key,
  name text not null,
  category text not null,
  price numeric(10, 2) not null check (price >= 0),
  description text not null default '',
  image text not null default '',
  status text not null default 'Em estoque',
  stock_quantity integer not null default 0 check (stock_quantity >= 0),
  colors text[] not null default '{}',
  models text[] not null default '{}'
);

alter table public.products enable row level security;
grant select on public.products to anon, authenticated;
grant insert, update, delete on public.products to authenticated;

drop policy if exists products_public_read on public.products;
create policy products_public_read on public.products
  for select to anon, authenticated using (true);

drop policy if exists products_authenticated_manage on public.products;
create policy products_authenticated_manage on public.products
  for all to authenticated using (true) with check (true);

insert into public.products (id, name, category, price, description, image, status)
values
  ('1', 'Carregador Turbo 25W USB-C', 'Carregadores', 59.90, 'Carregamento rápido e seguro.', '', 'Em estoque'),
  ('2', 'Câmera de Segurança Smart Wi-Fi', 'Smart/Segurança', 189.90, 'Visão noturna e controle pelo celular.', '', 'Em estoque'),
  ('3', 'Película 3D Vidro Temperado', 'Capas/Películas', 25.00, 'Proteção contra riscos e quedas.', '', 'Em estoque'),
  ('4', 'Cabo USB-C Reforçado 1.5m', 'Acessórios', 29.90, 'Cabo trançado de alta durabilidade.', '', 'Em estoque'),
  ('5', 'Fone de Ouvido Bluetooth TWS', 'Áudio', 89.90, 'Som limpo e estojo carregador portátil.', '', 'Em estoque'),
  ('6', 'Troca de Tela / Manutenção', 'Serviços de Manutenção', 150.00, 'Substituição de display com garantia.', '', 'Em estoque')
on conflict (id) do nothing;
```

Os produtos que já estavam no `localStorage` de um navegador não são transferidos automaticamente; após configurar a tabela, confira o catálogo e ajuste os dados pelo painel. A chave Publishable usada no site é destinada ao navegador. Não coloque uma chave `service_role` no código.

### Atualizar uma tabela de produtos existente

Se a tabela `products` já foi criada anteriormente, execute este SQL uma vez no **SQL Editor** do Supabase para adicionar quantidade, cores e modelos sem apagar os produtos:

```sql
alter table public.products
  add column if not exists stock_quantity integer not null default 0 check (stock_quantity >= 0),
  add column if not exists colors text[] not null default '{}',
  add column if not exists models text[] not null default '{}';
```

Depois, edite cada produto pelo painel para preencher a quantidade e as opções disponíveis. Separe cores e modelos por vírgula. Os clientes abrem a página de detalhes clicando no produto; a cor e o modelo escolhidos seguem no pedido do WhatsApp.

## Upload de imagens pelo painel

No Supabase:

1. Em **Storage**, crie um bucket público chamado `product-images`.
2. Na área de políticas do bucket, permita leitura pública dos arquivos.
3. Permita upload, atualização e exclusão no bucket apenas para usuários autenticados.

Depois disso, use o botão **Escolher arquivo** no formulário de produto. JPG, PNG e WebP são aceitos, com tamanho máximo de 5 MB. Não é necessário informar uma URL da imagem.
