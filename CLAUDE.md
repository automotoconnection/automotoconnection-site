# Site do Mário Linhares · AutoMoto Connection

Instruções para o Claude (Claude Code) que for editar este site. Quem pede as mudanças é a Flávia (equipe do Mário). Responda sempre em português do Brasil, com linguagem simples.

## O que é
- Site estático (HTML + CSS + um pouco de JS, sem framework, sem build) publicado no **GitHub Pages** a partir da branch `main` deste repositório (`automotoconnection/automotoconnection-site`, conta da AutoMoto Connection).
- Domínio: **automotoconnection.com.br** (arquivo `CNAME`). DNS na Cloudflare.
- **Publicar = fazer commit e push na `main`.** O GitHub Pages atualiza o site em 1 a 2 minutos.

## Estrutura
- `index.html`: página principal (tudo numa página só). Seções, na ordem: hero (`#top`), credenciais, `#anatomia`, números do canal, `#metodo` (Método Serrinha), `#testes` (últimos vídeos), `#sobre`, `#role` (Rolê com o Mário: passeio e inscrição), `#marcas` (parcerias), final e rodapé.
- `testes/<modelo>/index.html`: uma página por teste de moto (vídeo, texto, ficha técnica).
- `img/`, `video/`: imagens e vídeos. Prefira `.webp` para fotos e mantenha os arquivos leves.
- `sitemap.xml`, `robots.txt`, `404.html`, `favicon.ico`.
- O `<head>` do `index.html` tem título, descrição e dados estruturados (JSON-LD) que o Google lê. Ao mudar o foco do site, atualize-os também e mantenha o JSON válido.

## Regras do conteúdo
- O site é sobre **o Mário, os vídeos do canal e parcerias com marcas**. **Não há mais serviço de consultoria de compra de moto**: não volte a colocar preços de consultoria nem "Compra Certa".
- Tom do Mário: "Olá, prezados", direto e sincero. Nunca invente números, datas, preços ou parcerias. Pergunte para a Flávia quando faltar dado.
- Números do canal (visualizações, seguidores) só com fonte e mês da consulta.
- Contatos: WhatsApp do Mário `5521964191980`; e-mail comercial `comercial@automotoconnection.com.br`.

## Rolê com o Mário (inscrição)
- Seção `#role` no `index.html`: sem preço no site por enquanto (pedido da Flávia, dez/2026; não recolocar valores sem ela pedir), com camiseta da Serrinha, guia (o Mário) e roteiro de 8 horas. Sem data fixa: o formulário é uma **lista de interesse para a próxima saída**.
- O formulário envia por **FormSubmit** para `inscricoes@automotoconnection.com.br` (apelido da caixa comercial@ no Zoho Mail). Na primeira inscrição, o FormSubmit manda um e-mail de ativação para esse endereço: alguém precisa clicar uma vez.
- Quando houver data de saída, atualize o texto da seção (data, horário, ponto de encontro, rota, número de vagas).

## Como trabalhar
1. Antes de mudar, leia a seção afetada do `index.html`.
2. Faça a mudança, abra o arquivo no navegador para conferir no computador e no celular (largura de 390 px), sem rolagem lateral.
3. Mostre para a Flávia o que mudou e só então faça commit e push na `main`, com uma mensagem curta em português (ex.: "Atualiza data do próximo rolê").
4. Depois de publicar, abra https://automotoconnection.com.br e confira.
