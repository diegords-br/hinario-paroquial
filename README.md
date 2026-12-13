# Hinário · Paróquia Nossa Senhora da Soledade (Itajubá, MG)

Site do hinário da Paróquia Nossa Senhora da Soledade, com os cantos organizados pelos tempos do ano litúrgico
(Advento, Natal, Quaresma, Páscoa e Tempo Comum). Cada canto tem a cifra/partitura em PDF
e, quando houver, o áudio em MP3.

## Estrutura

```
hinario-paroquial/
├── index.html   ← o site (uma única página)
├── pdfs/        ← cifras e partituras
└── audios/      ← gravações em MP3
```

## Como adicionar um canto

1. Coloque o PDF em `pdfs/` e o MP3 em `audios/`, com nomes simples, sem acentos nem espaços
   (ex.: `advento-entrada-vem-o-luz.pdf`).
2. No `index.html`, encontre a lista `cantos` e acrescente uma linha com o tempo, a parte da missa,
   o título e o autor.
3. Salve (faça o commit). Com o GitHub Pages ativado, o site atualiza em cerca de um minuto.

## Modo de exemplo

No início do script do `index.html` existe a linha `const DEMO = true;`.
Enquanto estiver `true`, os botões usam um som de exemplo e não abrem arquivos.
Quando os PDFs e MP3 reais estiverem nas pastas, troque para `false`.

## Publicar com GitHub Pages

Em **Settings → Pages**, escolha **Deploy from a branch**, branch `master`, pasta `/ (root)`, e salve.
O endereço será `https://diegords-br.github.io/hinario-paroquial/`.

> Atenção: o repositório é público. Publique apenas músicas em domínio público, de autoria própria
> ou com autorização dos autores/editoras.
