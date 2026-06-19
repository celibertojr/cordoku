# 🎨 CORdoKU — Restaurador de Harmonia Cromática

Um **Sudoku jogado com cores, não números**. Você restaura padrões cromáticos usando lógica e dedução. O jogo é implementado em um único arquivo: `cordoku.html`.

---

## ▶️ Como rodar
Dê **duplo clique** em `cordoku.html`. Abre em qualquer navegador moderno (Chrome, Edge, Firefox, Safari), no computador ou celular. Não precisa instalar nada.

---

## 🎯 Regra do jogo
Complete o tabuleiro de forma que **nenhuma cor se repita**:

- na mesma **linha**;
- na mesma **coluna**;
- na mesma **região** (a partir do Mundo 2).

O jogo utiliza apenas cores e símbolos visuais, sem números.

### Como jogar
1. Toque numa célula vazia.
2. Escolha uma cor na paleta.
3. O jogo indica visualmente quando uma linha, coluna ou região completa está correta ou contém repetição.
4. Complete o tabuleiro para restaurar a harmonia.

---

## 🗺️ Mundos
| Mundo | Nome | Tamanho | Cores | Regiões |
|------|------|---------|-------|---------|
| 1 | Jardim das Cores | 3×3 | 3 | sem regiões |
| 2 | Floresta Cromática | 4×4 | 4 | 2×2 |
| 3 | Oceano Prismático | 6×6 | 6 | 2×3 |
| 4 | Montanha do Arco-Íris | 9×9 | 9 | 3×3 |

Os mundos são desbloqueados conforme o jogador conclui fases anteriores.

---

## 🕹️ Modos de jogo
- **Clássica** — sem pressa, sem derrota.
- **Tempo** — resolva antes do relógio zerar.
- **Sobrevivência** — máximo de 3 erros.
- **Névoa** — parte do tabuleiro começa oculta e é revelada ao toque.

## 📈 Dificuldades
- **Fácil**
- **Médio**
- **Difícil**

Cada dificuldade define quantas pistas são exibidas no início.

---

## ✨ Recursos do jogo
- **Dica**: aponta a melhor célula para explorar e informa quantas cores ainda cabem nela.
- **Desfazer** e **Apagar** para corrigir jogadas.
- **Verificar** mostra quantas cores estão no lugar errado.
- **Modo Símbolos** para acessibilidade daltônica.
- Realce de células relacionadas e conflitos.
- Recompensas em **cristais** e **estrelas** por desempenho.
- Progresso salvo automaticamente usando `localStorage`.

---

## 🧱 Como o jogo funciona
- Gera soluções válidas com um algoritmo de backtracking.
- Cria puzzles com solução única.
- Ajusta o número de pistas de acordo com a dificuldade.
- Implementado 100% em JavaScript puro, sem bibliotecas externas.

---

## 🚀 Distribuição
O jogo roda diretamente em qualquer navegador moderno.

- Envie `cordoku.html` por e-mail, WhatsApp, Drive ou pen drive.
- Abra localmente sem dependências.
- Publique facilmente como página estática.

---

## 👤 Autor
Luiz Celiberto • Projeto CORdoKU
