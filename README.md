# 🎨 Space Art — Museu de Arte em Pixels

Um museu de arte feito só com **HTML, CSS e JavaScript**, de **código aberto**, criado para **trazer a arte para o povo** — principalmente para os jovens conhecerem as obras clássicas e **demonstrarem a própria arte**. Direto no navegador, no computador ou no celular. Sem instalar nada, sem servidor e sem nenhuma biblioteca externa.

> Todas as obras clássicas do museu foram **redesenhadas em pixel art, pixel por pixel, direto no código** — nenhuma imagem foi copiada. É arte clássica reinterpretada com a linguagem dos jogos. E a **Sala da Comunidade** é a parede dos visitantes: qualquer pessoa pode criar uma arte no editor e propor para expor no museu.

## 🏛️ O museu

👉 **Entre agora: https://idsupercell636-hue.github.io/space-art/**

São **42 obras clássicas** em 7 salas por época e movimento — Renascimento, Barroco, Impressionismo, Pós-impressionismo, Arte moderna, Arte brasileira e Arte japonesa — **mais a Sala da Comunidade**, com as artes enviadas pelos visitantes. Cada obra vem com uma explicação curta e direta: quem fez, quando, por que é famosa e o que olhar nela.

- 🖼️ 42 obras clássicas em pixel art desenhadas por código
- 🏛️ Salas por época/movimento, como um museu de verdade
- 🎨 **Sala da Comunidade**: a sua arte pode entrar na parede
- 📖 História de cada obra em linguagem simples
- 🔍 Busca e filtro por sala (incluindo a Comunidade)
- 📱 Funciona no celular e no computador

## 🎨 Exponha a sua arte

1. **Desenhe** no [Editor de Pixel Art](https://idsupercell636-hue.github.io/space-art/editor.html);
2. **Baixe o PNG** do seu desenho;
3. **Envie** pelo formulário: https://github.com/idsupercell636-hue/space-art/issues/new?template=enviar-arte.yml — nome da obra, seu apelido e o PNG anexado;
4. O dono do museu avalia e, se estiver tudo certo, a sua arte aparece na **Sala da Comunidade** com o seu crédito.

> **Propor é livre. Entrar é avaliado.** Só entra arte feita por você: sem dado pessoal, sem ofensa, sem cópia de outra pessoa e sem marca/logo de empresa. Passo a passo completo (inclusive o jeito dev, por pull request) no [CONTRIBUTING.md](CONTRIBUTING.md).

## ✏️ Editor de Pixel Art integrado

👉 **Desenhe agora: https://idsupercell636-hue.github.io/space-art/editor.html**

- Grades de **6×6, 8×8, 9×9, 12×12, 16×16, 24×24, 32×32 e 48×48**
- Várias paletas de cores + cor livre
- Lápis, borracha, balde de tinta, conta-gotas, linha, retângulo, círculo, espelhar, desfazer/refazer e zoom
- **Baixar o desenho em PNG** em vários tamanhos, com fundo transparente ou branco
- Botão **Enviar para o museu**, direto para o formulário da Sala da Comunidade
- Salvar projetos no navegador e importar uma foto para virar pixel art

## ⬇️ Baixar e usar offline

1. Clique no botão verde **`< > Code`** no topo desta página do GitHub.
2. Clique em **Download ZIP**.
3. Descompacte o arquivo baixado.
4. Abra o **`index.html`** no navegador para visitar o museu, ou o **`editor.html`** para desenhar. Pronto!

## 📂 Estrutura do projeto

```
space-art/
├── index.html              → 🏛️ o museu, com as 42 obras + Sala da Comunidade
├── editor.html             → ✏️ o Editor de Pixel Art
├── artes-comunidade.js     → 🎨 lista das artes da comunidade (título, autor, imagem)
├── artes/                  → 🖼️ PNGs das artes aprovadas da comunidade
├── CONTRIBUTING.md         → como enviar arte e contribuir com código
├── CODE_OF_CONDUCT.md      → regras de convivência
├── LICENCA-DAS-ARTES.md    → licença das artes, explicada simples
├── LICENSE                 → licença MIT do código
└── .github/                → formulário de envio de arte e modelo de pull request
```

## 📜 Licenças

- **Código** (museu e editor): licença **MIT** — pode usar, copiar, modificar e compartilhar, mantendo o aviso de licença. Ver [LICENSE](LICENSE).
- **Artes da comunidade**: licença **CC BY 4.0** — a arte continua do autor; o museu mostra e qualquer pessoa pode compartilhar, **com crédito ao autor**. Ver [LICENCA-DAS-ARTES.md](LICENCA-DAS-ARTES.md).
- **Obras clássicas**: recriações próprias em pixel art, inspiradas nos originais antigos; nenhuma imagem de museu foi copiada.

## 🤝 Contribuir

Arte nova, melhoria no código ou correção de texto: veja o [CONTRIBUTING.md](CONTRIBUTING.md) e o [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Propor é livre, entrar é avaliado.

## 🧠 O que foi aprendido construindo

- **Canvas e pixels:** desenhar obras inteiras com código, grade por grade.
- **Dados e listas:** as obras vivem em listas de objetos e a página monta o museu a partir delas — inclusive a Sala da Comunidade, que lê `artes-comunidade.js`.
- **Busca e filtro:** filtrar obras por sala e por texto em tempo real.
- **Ferramentas de desenho:** balde de tinta, simetria, desfazer/refazer e exportar PNG.
- **Código aberto:** licenças, formulário de envio, regras de avaliação e crédito ao autor.

---

Feito com HTML, CSS e JavaScript puro. Visite, desenhe, envie a sua arte e compartilhe à vontade. 🎉
