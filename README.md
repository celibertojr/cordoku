# CORdoKU

CORdoKU e um projeto com duas versoes de um jogo de logica baseado em cores:

- `2D/cordoku.html`: versao 2D inspirada em Sudoku, jogada em tabuleiros planos.
- `3D/cordoku3d.html`: versao 3D jogada em um cubo colorido, com rotacao e edicao por camadas.

Os dois jogos sao arquivos HTML unicos, com CSS e JavaScript embutidos. Nao dependem de instalacao, servidor ou bibliotecas externas.

## Estrutura

- `2D/`
  - `cordoku.html`: jogo CORdoKU na versao 2D.
- `3D/`
  - `cordoku3d.html`: jogo CORdoKU na versao 3D.

## Como abrir

Basta abrir os arquivos HTML diretamente no navegador:

- `2D/cordoku.html`
- `3D/cordoku3d.html`

Funcionam offline em navegadores modernos.

## Jogo 2D

A versao 2D e um jogo de logica em que o jogador preenche o tabuleiro com cores.

### O que e

O CORdoKU 2D adapta a ideia do Sudoku para cores. Em vez de numeros, o jogador usa uma paleta colorida para completar o tabuleiro corretamente.

### Como se joga

O objetivo e completar o tabuleiro sem repetir cores:

- na mesma linha;
- na mesma coluna;
- na mesma regiao, nos mundos que possuem blocos internos.

Passos basicos:

1. Selecione uma celula vazia.
2. Escolha uma cor na paleta.
3. Observe os conflitos visuais e os destaques de linha, coluna e regiao.
4. Complete todo o tabuleiro respeitando as regras.

### O que o arquivo faz

O arquivo `2D/cordoku.html` contem toda a aplicacao do jogo 2D:

- interface visual;
- selecao de mundos, dificuldade e modos;
- geracao de tabuleiros;
- verificacao das regras;
- sistema de dicas, desfazer, apagar e checagem;
- salvamento local de progresso no navegador.

## Jogo 3D

A versao 3D leva a mesma ideia para um cubo tridimensional.

### O que e

O CORdoKU 3D e um puzzle de logica baseado em um cubo Latino colorido. Em vez de resolver um tabuleiro plano, o jogador resolve um cubo N x N x N.

### Como se joga

O objetivo e preencher o cubo sem repetir cores nas linhas de cada eixo:

- eixo X;
- eixo Y;
- eixo Z.

Passos basicos:

1. Arraste o cubo para girar a visualizacao.
2. Escolha o eixo e a camada que deseja editar.
3. Selecione uma celula da camada.
4. Escolha uma cor na paleta.
5. Complete o cubo respeitando as restricoes dos tres eixos.

### O que o arquivo faz

O arquivo `3D/cordoku3d.html` contem toda a aplicacao do jogo 3D:

- renderizacao do cubo em CSS 3D;
- controle de rotacao e foco por camada;
- editor 2D sincronizado com a camada ativa;
- geracao do puzzle 3D;
- verificacao de conflitos nos tres eixos;
- sistema de dicas, desfazer, apagar e checagem;
- salvamento local de progresso no navegador.

## Conteudo destinado ao GitHub

Este repositorio foi ajustado para manter no GitHub apenas:

- os diretorios `2D` e `3D`;
- os arquivos HTML dos jogos;
- este `README.md`;
- o `.gitignore`, que controla essa filtragem.
