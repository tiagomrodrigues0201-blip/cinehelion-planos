Claro. Pense no **link da imagem** como o endereço de uma foto na internet. Você não precisa salvar a foto no computador.

1. Abra [TMDB](https://www.themoviedb.org/) e procure o filme, série ou anime.
2. Na página dele, clique com o botão direito em cima do pôster e escolha **Copiar endereço da imagem**. No celular, toque e segure o pôster e escolha **Copiar endereço da imagem**.
3. Abra o [arquivo de destaques](https://github.com/tiagomrodrigues0201-blip/cinehelion-planos/edit/main/destaques.json). No cartão que quer mudar, substitua o texto de `titulo` pelo nome novo e o endereço depois de `imagem` pelo link copiado. **Deixe as aspas no lugar.**
4. Clique em **Commit changes** para salvar. O site atualiza sozinho depois que a Vercel publicar a mudança.

Por exemplo:

```json
"titulo": "Minha série nova",
"imagem": "COLE O LINK DA IMAGEM AQUI"
```

O endereço copiado costuma começar com `https://media.themoviedb.org/`.
