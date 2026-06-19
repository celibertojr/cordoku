# 🎨 CORdoKU — Status do Projeto

**Restaurador de Harmonia Cromática** — um Sudoku jogado com cores, não números.

| | |
|---|---|
| **Versão** | 0.2 (protótipo jogável) |
| **Última atualização** | 18/06/2026 |
| **Arquivo principal** | `cordoku.html` (single-file: HTML + CSS + JS, sem dependências) |
| **Como rodar** | Duplo clique no arquivo — abre em qualquer navegador, funciona offline |
| **Estado geral** | ✅ Jogável de ponta a ponta (4 mundos, 3 dificuldades, 4 modos) |

---

## ✅ Pronto / Funcionando

### Núcleo lógico (engine)
- Gerador de solução completa por *backtracking* aleatório.
- *Solver* que conta soluções e **garante puzzle de solução única**.
- Remoção de células calibrada por dificuldade (nº de pistas).
- Suporte a tabuleiros **3×3, 4×4, 6×6 e 9×9** com regiões corretas (2×2, 2×3, 3×3).
- Validado via testes em Node: soluções válidas, unicidade e desempenho OK (~150 ms no 9×9).

### Mundos
- **Mundo 1 — Jardim das Cores** (3×3, 3 cores, sem regiões).
- **Mundo 2 — Floresta Cromática** (4×4, regiões 2×2, 4 cores).
- **Mundo 3 — Oceano Prismático** (6×6, regiões 2×3, 6 cores).
- **Mundo 4 — Montanha do Arco-Íris** (9×9, regiões 3×3, 9 cores).
- Desbloqueio progressivo de mundos.

### Modos de jogo
- **Clássica** — sem pressa, sem derrota.
- **Tempo** — contagem regressiva (limite por tamanho de tabuleiro).
- **Sobrevivência** — máximo de 3 erros.
- **Névoa** — parte do tabuleiro começa oculta e é revelada ao toque.

### Dificuldades
- Fácil / Médio / Difícil, ajustando a quantidade de pistas reveladas.

### Mecânicas de jogo
- Seleção de célula + paleta de cores (com contador de cores restantes).
- **Dica inteligente** que orienta sem entregar a resposta: aponta a melhor célula e diz quantas cores ainda cabem, ou destaca conflito existente.
- **Aviso de sequência completa**: linha/coluna/região piscam verde (correta) ou vermelho (cor repetida).
- Desfazer, Apagar, Verificar.
- Realce de pares, conflitos e células relacionadas.
- **Modo Símbolos** (acessibilidade para daltônicos/idosos): cada cor ganha um ícone único.

### Progressão e meta
- 💎 **Cristais Cromáticos** com bônus por vitória Perfeita / Mestre / Lendária.
- Condições de vitória: Completa, Perfeita (sem erros), Mestre (sem dicas/desfazer), Lendária (no tempo + perfeita).
- Estrelas por fase (mundo + dificuldade).
- **Ranking**: Bronze → Prata → Ouro → Diamante → Prisma → Mestre da Cor.
- Persistência local automática (`localStorage`).

### Interface
- Tema visual escuro com gradientes (inspiração Monument Valley / The Witness).
- Telas: Início, Mundos, Configuração da fase, Jogo, Modais (vitória/derrota/ajuda).
- Layout responsivo (desktop e celular).

---

## 🚧 Pendente / Próximos passos

### Mundos adicionais (do design original)
- **Mundo 5 — Laboratório RGB**: misturas e combinações obrigatórias de cor.
- **Mundo 6 — Universo Quântico**: regras dinâmicas, cores que mudam de comportamento.

### Regras especiais (ainda não implementadas)
- **Afinidade** — certas cores devem ficar adjacentes.
- **Rivalidade** — certas cores não podem se tocar.
- **Simetria** — metade do tabuleiro reflete a outra.
- **Espelho** — mesma sequência se repete em outra região.
- **Gradiente** — cores seguem um fluxo (🔵→🟢→🟡→🟠→🔴).
- **Temperatura** — equilíbrio entre cores quentes e frias por região.
- **Peso** — peso oculto por cor, a descobrir.
> ⚠️ Implementar essas regras exige adaptar o gerador/solver para manter a solução única sob restrições extras.

### Tipos de fase ainda não feitos
- Invertida (pistas falsas), Memória (pistas somem), Boss Puzzle (tabuleiro gigante misturando regras).

### Conteúdo e social
- 500+ fases manuais, fases diárias, desafios semanais.
- Modo infinito procedural (a base já existe — falta a "casca" de menu).
- Modo cooperativo, torneios online, editor de fases, compartilhamento de puzzles.
- Eventos sazonais (Natal, Halloween, Páscoa, Ano Novo).

### Polimento
- Sons e música.
- Animações de transição entre telas.
- Tutorial interativo no Mundo 1.
- Temas/avatares desbloqueáveis com cristais (loja).

---

## 🗺️ Distribuição (avaliado, não executado)
- **Simples**: enviar o `cordoku.html` direto (offline).
- **Web grátis**: itch.io, Netlify, GitHub Pages ou Cloudflare Pages (gera link).
- **Instalável (PWA)**: adicionar manifest + ícone + service worker.
- **Lojas**: empacotar com Capacitor/TWA (Google Play US$ 25 único; Apple US$ 99/ano).

---

## 🧱 Notas técnicas
- Sem frameworks nem bibliotecas externas — JavaScript puro.
- Funções-chave: `generateSolution`, `countSolutions`, `makePuzzle`, `valid`, `regionId`, `candidates`, `checkSequences`, `hint`.
- Estado da partida no objeto `S`; progresso persistente no objeto `DB`.
- Diferencial vs. Sudoku tradicional: percepção visual e relações cromáticas no lugar de números.
