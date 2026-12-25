# Como contribuir com o Space Art

O Space Art é um museu de arte em pixels, de **código aberto**, feito para
trazer a arte para o povo — principalmente para os jovens conhecerem os
clássicos e **demonstrarem a própria arte**.

A regra de ouro do museu:

> **Propor é livre. Entrar é avaliado.**
> Qualquer pessoa pode propor uma arte ou uma melhoria. Quem decide o que
> entra na parede é o dono do museu, seguindo as regras abaixo.

---

## 🎨 Enviar a sua arte para a Sala da Comunidade

### Jeito fácil (sem programar) — recomendado

1. **Desenhe** no Editor de Pixel Art:
   https://idsupercell636-hue.github.io/space-art/editor.html
2. **Baixe o PNG** do seu desenho (botão *Baixar PNG* no editor).
3. **Abra o envio** no GitHub:
   https://github.com/idsupercell636-hue/space-art/issues/new?template=enviar-arte.yml
4. Preencha o formulário: nome da obra, seu **apelido** de autor e uma frase
   sobre a arte. **Anexe o arquivo PNG** (arraste a imagem para a caixa de
   texto ou toque no clipe de anexo).
5. Envie. O dono do museu avalia e, se estiver tudo certo, a sua arte entra
   na **Sala da Comunidade** com o seu crédito. 🎉

Você precisa de uma conta gratuita no GitHub para enviar. Use um apelido —
**nunca** o seu nome completo nem dados pessoais.

### Jeito dev (pull request)

Quem já programa pode mandar a arte direto no código:

1. Faça um **fork** deste repositório.
2. Coloque o PNG da sua arte na pasta **`artes/`**, com nome simples, sem
   espaços nem acentos: `artes/minha-obra.png`
   (ex.: `artes/foguete-roxo.png`).
3. Adicione a sua arte na lista do arquivo **`artes-comunidade.js`**:

   ```js
   {
     titulo: "Foguete Roxo",
     autor: "SeuApelido",
     ano: 2026,
     descricao: "Um foguete roxo voando entre as estrelas.",
     imagem: "artes/foguete-roxo.png"
   }
   ```

4. Abra um **pull request** preenchendo o checklist.

### Regras da arte (avaliação)

Para entrar na parede, a arte precisa:

- ✅ Ser **feita por você** (pixel art original sua);
- ✅ Ser um **PNG** baixado do editor (ou pixel art equivalente), de
  preferência quadrado e com até **1 MB**;
- ✅ Ter **nome da obra** e **apelido do autor** para o crédito;
- ✅ Aceitar a licença **CC BY 4.0** (a arte é sua; o museu mostra e as
  pessoas podem compartilhar com o seu crédito — ver `LICENCA-DAS-ARTES.md`).

Não entra:

- ❌ **Dado pessoal**: nome completo, escola, cidade/endereço, telefone,
  e-mail, foto de rosto — seu ou de outra pessoa;
- ❌ Arte **ofensiva**, com palavrão, violência pesada ou desrespeito;
- ❌ **Cópia** da arte de outra pessoa, ou desenho traçado de imagem alheia;
- ❌ **Marca, logo ou personagem de empresa** (nada de logo de time, jogo ou
  desenho famoso copiado);
- ❌ Arquivo que não seja a arte (nada de programa, link estranho etc.).

Arte recusada não é bronca: ajuste o que foi apontado e proponha de novo.

---

## 💻 Contribuir com código

Melhorias no museu (`index.html`), no editor (`editor.html`) e nos textos
também são bem-vindas, por pull request:

- Mantenha tudo em **HTML, CSS e JavaScript puro**, sem biblioteca externa —
  o museu precisa abrir em qualquer celular, até offline depois de baixado;
- **Comentários em português**, explicando a lógica (muita gente aprende
  lendo este código);
- **Nenhum dado pessoal** no código;
- Teste no celular e no computador antes de propor;
- Preencha o checklist do pull request.

O código é licenciado sob a **MIT** (ver `LICENSE`). Ao contribuir, você
aceita que a sua contribuição entre sob a mesma licença.

## 🤝 Convivência

Seja respeitoso com todo mundo — tem jovem aprendendo aqui. Veja o
`CODE_OF_CONDUCT.md`.
