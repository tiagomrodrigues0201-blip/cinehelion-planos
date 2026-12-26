# Como trocar as imagens da capa

## Troca rápida

1. Abra o arquivo `destaques.json` neste link: https://github.com/tiagomrodrigues0201-blip/cinehelion-planos/edit/main/destaques.json
2. Se o GitHub pedir, entre na sua conta.
3. Em cada cartão, troque `titulo` pelo nome novo e `imagem` pelo endereço direto do pôster.
4. Para copiar o endereço, abra a página da obra no TMDB, clique com o botão direito no pôster e escolha **Copiar endereço da imagem**.
5. Clique em **Commit changes** e confirme. A Vercel publica a mudança automaticamente; depois atualize o site.

## Regras para o arquivo

- Mantenha as aspas e as vírgulas.
- Não altere os nomes `categoria`, `itens`, `titulo` e `imagem`.
- Para trocar um cartão, edite só o título e o endereço da imagem daquele cartão.
- Para adicionar um cartão, copie um bloco `{ "titulo": "...", "imagem": "..." }` e cole dentro de `itens`, separando os blocos com vírgula.
- Para mudar o nome da faixa, edite `categoria`.

O site lê esse arquivo e monta os cartões. Não precisa editar o HTML nem usar o ChatGPT.
