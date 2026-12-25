# 🎨 Editor de Pixel Art

Um editor de pixel art completo feito só com **HTML, CSS e JavaScript** — sem instalar nada, sem servidor e sem nenhuma biblioteca externa. É só abrir e desenhar, no computador ou no celular.

> Projeto feito para aprender programação desenhando: tudo roda num único arquivo `index.html`, com o código comentado em português explicando como cada parte funciona.

## ▶️ Usar agora pelo link público

Abra o link público do projeto (GitHub Pages) no navegador e comece a desenhar. Não precisa baixar nada nem criar conta.

## ✨ Recursos

- **Várias grades**: 6×6, 8×8, 9×9, 12×12, 16×16, 24×24, 32×32 e 48×48 — troque conforme o tamanho do desenho; ao trocar, dá para adaptar o desenho atual ou começar do zero.
- **Muitas cores**: 6 paletas prontas (Clássica com 57 cores, Pastel, Neon, Tons de pele, Game Boy e Oceano), seletor de cor livre com código hex e cores recentes.
- **Ferramentas completas**: lápis, borracha, balde de tinta, conta-gotas, linha, retângulo e círculo (contorno ou preenchido), espelhar horizontal/vertical, desfazer/refazer, limpar, grade visível liga/desliga e zoom.
- **Baixar o desenho em PNG** em escala 1×, 8×, 16× ou 32×, com fundo transparente ou branco.
- **Salvar vários desenhos** nomeados no navegador, baixar/abrir o projeto em arquivo `.json` e **importar uma imagem** convertendo para pixel art na grade atual.
- **Exemplos prontos** de coração, espada e personagem desenhados por código, para começar rápido.
- Funciona com **mouse e toque** no celular, com layout responsivo.

## ⬇️ Como baixar e usar sem internet

1. Clique no botão verde **`< > Code`** no topo desta página do GitHub.
2. Clique em **Download ZIP**.
3. Descompacte o arquivo baixado.
4. Abra o **`index.html`** no navegador. Pronto, é só desenhar!

Também dá para baixar só o arquivo `index.html` — ele funciona sozinho, sem depender de nenhum outro arquivo.

## 🧠 O que foi aprendido construindo

- **Grade como matriz**: o desenho é uma matriz de cores; cada célula guarda a cor de um pixel.
- **Canvas**: desenhar a grade, as formas e a prévia com código.
- **Balde de tinta (flood fill)**: preencher uma área inteira espalhando a cor pelos pixels vizinhos da mesma cor.
- **Desfazer/refazer**: guardar estados anteriores do desenho numa pilha.
- **Exportar PNG**: redesenhar a matriz num canvas maior e baixar como imagem.
- **Salvar no navegador**: guardar desenhos com `localStorage`, direto no aparelho.
- **Importar imagem**: ler uma foto, reduzir para o tamanho da grade e pegar a cor de cada célula.

## 💡 Quer mexer no código?

Abra o `index.html` num editor de texto e procure os comentários em português: eles explicam cada parte. Mude as cores das paletas, adicione um tamanho de grade novo ou invente uma ferramenta — salve e recarregue a página para ver o que acontece. É assim que se aprende!

---

Feito com HTML, CSS e JavaScript puro. Desenhe, baixe, compartilhe e modifique à vontade. 🎉
