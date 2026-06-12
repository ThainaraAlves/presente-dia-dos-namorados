# Presente de Programador

Mini site romantico e interativo para Dia dos Namorados, feito com HTML, CSS e JavaScript puro.

## Como usar

Abra o arquivo `index.html` no navegador.

## Como personalizar

No arquivo `script.js`, altere a data de inicio do relacionamento:

```js
const relationshipStart = new Date(2021, 8, 17);
```

Observacao: no JavaScript, os meses comecam em `0`. Entao:

- janeiro = 0
- fevereiro = 1
- setembro = 8
- dezembro = 11

Tambem da para trocar o texto da carta:

```js
const loveLetter =
  "Eu nao tinha dinheiro para comprar flores...\nentao programei uma para voce.";
```

## Arquivos

- `index.html`: estrutura da pagina
- `style.css`: visual, responsividade e animacoes
- `script.js`: etapas da experiencia, maquina de escrever, flor e contador

## Publicar no GitHub Pages

1. Crie um repositorio no GitHub.
2. Envie estes arquivos.
3. Va em `Settings > Pages`.
4. Em `Branch`, escolha `main` e `/root`.
5. Salve e compartilhe o link gerado.
