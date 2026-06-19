# 🧊 CORdoKU 3D — Cubo Cromático

A versão tridimensional do CORdoKU. As **mesmas regras de cor**, agora em um **cubo rotativo N×N×N** que precisa ser resolvido camada por camada.

> Arquivo: **`cordoku3d.html`** — single‑file (HTML + CSS + JavaScript puro), sem dependências, funciona offline. O cubo 3D é renderizado com CSS 3D (não precisa de WebGL nem bibliotecas).

---

## ▶️ Como rodar
Dê **duplo clique** em `cordoku3d.html`. Abre em qualquer navegador moderno, no computador ou celular. Sem instalação, sem internet.

---

## 🎯 Regra do jogo
É um **cubo Latino**: cada célula pertence a três linhas (uma por eixo). Preencha o cubo de forma que **nenhuma cor se repita** em nenhuma dessas linhas:

- eixo **↔ X**;
- eixo **↕ Y**;
- eixo **⤢ Z**.

Cada cor aparece exatamente N×N vezes no cubo completo. Você trabalha só com cores — nada de números.

---

## 🕹️ Como jogar
1. **Arraste** o cubo para girá‑lo livremente.
2. Use o controle **💥** para "explodir" as camadas e enxergar o interior.
3. No painel inferior, escolha o **eixo** (X / Y / Z) e navegue pelas **camadas** com ‹ ›.
4. Toque numa célula da camada e escolha uma cor na paleta. (Clicar num cubinho no 3D também seleciona a célula e leva o editor até ela.)
5. Preencha tudo corretamente para restaurar o cubo.

---

## 🎚️ Tamanhos e dificuldade
| Tamanho | Células | Cores |
|---------|---------|-------|
| 3×3×3 | 27 | 3 |
| 4×4×4 | 64 | 4 |

Dificuldades **Fácil / Médio / Difícil** ajustam o número de pistas iniciais.

---

## ✨ Recursos
- **Cubo 3D rotativo** com arraste, **auto‑rotação** e **explosão de camadas**.
- **Editor de camada 2D** sincronizado com o cubo, em qualquer um dos três eixos.
- **Foco de camada** 🎯: escurece o resto do cubo para você focar na fatia atual.
- **Dica inteligente**: orienta sem dar a resposta (aponta a célula com menos cores possíveis ou destaca um conflito).
- **Desfazer**, **Apagar**, **Verificar**.
- Destaque de conflitos no cubo e no editor.
- **Modo Símbolos** para acessibilidade (daltônicos / idosos).
- 💎 **Cristais** e vitórias **Perfeita** / **Mestre**.
- Progresso salvo no dispositivo (`localStorage`).

---

## 🧱 Por baixo dos panos
- Gerador de **cubo Latino** com variação por permutações de eixos e cores.
- *Solver* 3D que garante **solução única** (validado para 3³ e 4³).
- Renderização do cubo com transformações CSS 3D (`preserve-3d`), sem WebGL.
- 100% JavaScript puro.

---

## 🔗 Relação com o CORdoKU 2D
O CORdoKU 3D é independente do `cordoku.html`, mas compartilha o conceito e o estilo visual. A regra "sem cor repetida na linha" do jogo 2D vira, aqui, "sem cor repetida em cada uma das três linhas de eixo" — a generalização natural do Sudoku de cores para o espaço.

---

## 🔭 Próximos passos
Cubos 5×5×5; "sub‑regiões" 3D (blocos cúbicos); modo de rotação de fatias estilo cubo mágico; eixos diagonais opcionais.

---

## 👤 Autor
Luiz Celiberto • Projeto CORdoKU
