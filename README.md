# Projeto 2 — Teoria e Aplicação de Grafos (UnB, 2026/2)

Alocação estável de alunos em projetos (*Student-Project Allocation*) com variações do algoritmo de Gale-Shapley e caminhos alternados de aumento.

**Integrantes**

| Nome | Matrícula |
|---|---|
| Tarsila Marques | 242012029 |
| Giovanna Sperandio | 252038646 |
| Henrique Gomes César | 261039240 |

---

## 1. O problema

- **50 projetos** (`P1`–`P50`), cada um com número de vagas (1 ou 2, total de **80 vagas**) e nota mínima exigida (3, 4 ou 5).
- **200 alunos** (`A1`–`A200`), cada um com nota agregada (3, 4 ou 5) e até **3 preferências** ordenadas de projetos.
- Objetivo: um emparelhamento **estável e máximo**, com o maior número possível de projetos realizados, **desde que haja alunos qualificados interessados** (nota mínima respeitada).

Os dados estão em [artefatos/entradaProj2.26TAG.txt](artefatos/entradaProj2.26TAG.txt).

## 2. Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| [BeneficiandoProjetos.ipynb](BeneficiandoProjetos.ipynb) | Versão **projeto-primeiro** (projetos propõem) — **proposta final** |
| [BeneficiandoEstudantes.ipynb](BeneficiandoEstudantes.ipynb) | Versão **estudante-primeiro** (alunos propõem) — simulação de comparação |
| `artefatos/*.gexf` | Grafos antes e depois dos caminhos aumentados, para abrir no [Gephi Lite](https://lite.gephi.org/) |
| `artefatos/tabelas_prioridade_em_latex/*.tex` | Matrizes finais de emparelhamento (`tabela_prioridade_*`) e índices de preferência por projeto (`indice_preferencia_*`) em LaTeX |
| [docs/descricaoProjeto2Professor.pdf](docs/descricaoProjeto2Professor.pdf) | Enunciado |
| [docs/dificuldadesEncontradasPeloCaminho.md](docs/dificuldadesEncontradasPeloCaminho.md) | Anotações sobre as decisões tomadas |

Os dois notebooks têm a mesma estrutura; só mudam o lado que propõe no Gale-Shapley e o ponto de partida dos caminhos alternados.

## 3. Como executar

```bash
python3 -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook
```

Execute os notebooks **a partir da raiz do repositório** (os caminhos para `artefatos/` são relativos) e rode todas as células em ordem.

No início de cada notebook há dois parâmetros:

| Parâmetro | Padrão | Efeito |
|---|---|---|
| `NUM_ITERACOES` | `10` | número de iterações do laço (a iteração 1 é o Gale-Shapley) |
| `FLEXIBILIZAR_NOTA` | `False` | se `True`, preenche os projetos sem candidato elegível ignorando a nota mínima (ver 4.4). Nesse caso use `NUM_ITERACOES = 14` |

## 4. Lógica utilizada

### 4.1 Pré-processamento

1. **Leitura da entrada** com expressões regulares, gerando os dicionários `projetos` e `estudantes`.
2. **Filtro por nota:** remove da lista de cada aluno os projetos cuja nota mínima ele não atinge. Também são descartadas as preferências por projetos inexistentes (`P51`–`P54`, que aparecem na entrada para os alunos A2, A39, A51, A95 e A108).
3. **Lista de preferência dos projetos:** cada projeto ordena os candidatos elegíveis por **nota decrescente**. Empates mantêm a ordem do arquivo (número do aluno).

Após o filtro, **7 projetos não têm nenhum candidato elegível**: P11, P13, P19, P32, P33, P42 e P46. Nenhum aluno que os indicou atinge a nota mínima exigida.

### 4.2 Variação de Gale-Shapley

Usamos a extensão de Gale-Shapley para capacidades (um-para-muitos), nas duas orientações descritas por Abraham, Irving & Manlove (2007):

**Projeto-primeiro (proposta final)** — [BeneficiandoProjetos.ipynb](BeneficiandoProjetos.ipynb), Parte 3

- Uma fila contém os projetos com vaga.
- O projeto da frente propõe aos candidatos da sua lista, na ordem, enquanto tiver vaga.
- O aluno aceita se estiver livre ou se preferir o novo projeto ao atual. No segundo caso, o projeto abandonado volta para a fila (se ainda tiver candidatos a quem propor).
- Resultado: o emparelhamento estável mais favorável aos projetos.

**Estudante-primeiro (comparação)** — [BeneficiandoEstudantes.ipynb](BeneficiandoEstudantes.ipynb), Parte 3

- Uma fila contém os alunos livres.
- Cada aluno propõe ao próximo projeto da sua lista filtrada.
- O projeto aceita provisoriamente e, se exceder a capacidade, dispensa o aluno de menor nota (em empate, quem chegou por último), que volta para a fila.
- Resultado: o emparelhamento estável mais favorável aos alunos.

Nas duas versões o Gale-Shapley aloca **57 alunos** e deixa **12 projetos vazios**. Verificamos que esse resultado é estável (nenhum par bloqueante, considerando empates de nota como indiferença).

### 4.3 Iterações com caminhos alternados

A **iteração 1** é o resultado do Gale-Shapley. Cada iteração seguinte tenta **aumentar** o emparelhamento com **um** caminho alternado, encontrado por busca em largura (BFS) e aplicado invertendo as arestas do caminho. A busca percorre alunos e projetos em ordem fixa, então as iterações são **determinísticas**.

| | Projeto-primeiro | Estudante-primeiro |
|---|---|---|
| Início do caminho | projeto **vazio** e, depois, projeto **com vaga** | aluno **livre** |
| Forma do caminho | `P → A → P' → A' → … → A_livre` | `A_livre → P → A' → P' → … → P_com_vaga` |
| Arestas usadas | apenas aluno–projeto elegíveis (nota mínima respeitada) | idem |

São **10 iterações**: a 1ª é o Gale-Shapley, as iterações 2 a 7 aplicam um caminho aumentado cada (+6 alunos) e as iterações 8 a 10 não encontram mais caminho, o que mostra que o emparelhamento já é máximo respeitando as notas.

### 4.4 Com ou sem flexibilização da nota mínima

#### O conflito

O enunciado traz duas exigências que, com estes dados, não podem ser cumpridas ao mesmo tempo:

1. "Cada projeto deve obrigatoriamente selecionar pelo menos 1 aluno."
2. "O ideal é que o máximo de projetos sejam realizados, **mas somente se** o máximo de alunos qualificados tenham tido o interesse para tal."

Mesmo depois dos caminhos aumentados, 7 projetos continuam vazios, e nenhum algoritmo consegue preenchê-los respeitando a nota mínima:

| Projeto | Vagas | Nota mínima | Alunos que o indicaram | Maior nota entre eles |
|---|---|---|---|---|
| P11 | 2 | 5 | 5 | 4 |
| P13 | 2 | 5 | 5 | 4 |
| P19 | 2 | 5 | 19 | 4 |
| P32 | 2 | 5 | 5 | 4 |
| P33 | 2 | 5 | 5 | 4 |
| P42 | 2 | 5 | 4 | 4 |
| P46 | 2 | 5 | 3 | 4 |

Todos exigem nota 5, e nenhum aluno com nota 5 os indicou. A única forma de preenchê-los é aceitar alunos abaixo da nota mínima.

#### As duas possibilidades

**Sem flexibilização (`FLEXIBILIZAR_NOTA = False`)**: a nota mínima é sempre respeitada.
- 63 alunos alocados, que é o máximo teórico respeitando as notas (fluxo máximo).
- 7 projetos vazios, todos sem nenhum candidato qualificado.
- 10 iterações, como pede o enunciado: Gale-Shapley, 6 caminhos aumentados e 3 iterações sem novo caminho, que mostram que o emparelhamento já é máximo.
- Cumpre a exigência 2 e não cumpre a exigência 1.

**Com flexibilização (`FLEXIBILIZAR_NOTA = True`)**: quando não há mais caminho aumentado, o primeiro projeto vazio (por número) recebe, entre os alunos livres que o indicaram, o de **maior nota** (em empate, o de menor número), mesmo sem atingir a nota mínima.
- 70 alunos alocados e nenhum projeto vazio.
- 7 alunos com nota 4 alocados em projetos que exigem nota 5. Na matriz final eles aparecem como "abaixo da nota mínima", porque não estão na lista de elegíveis do projeto.
- 14 iterações (uma por projeto flexibilizado). Com só 10, ainda sobrariam 4 projetos vazios.
- Cumpre a exigência 1, mas fere a nota mínima definida pelos professores.

| | Sem flexibilização | Com flexibilização |
|---|---|---|
| Alunos alocados | 63 | 70 |
| Projetos vazios | 7 | 0 |
| Alunos abaixo da nota mínima | 0 | 7 |
| Iterações | 10 | 14 |

#### Decisão

A **proposta final é sem flexibilização**. A nota mínima é um requisito definido pelos orientadores de cada projeto, e o enunciado condiciona a realização dos projetos ao interesse de alunos qualificados. Preencher um projeto com quem não atinge o requisito resolveria a contagem, mas não a seleção "impessoal e competitiva" pedida. Os 7 projetos ficam vazios por falta de candidatos qualificados, não por limitação do algoritmo.

A flexibilização foi mantida nos notebooks como alternativa. Se a exigência de ao menos 1 aluno por projeto tiver de prevalecer, basta usar `FLEXIBILIZAR_NOTA = True` e `NUM_ITERACOES = 14`. O critério de escolha (maior nota entre os interessados) coloca em cada projeto o aluno mais próximo do requisito.

### 4.5 Visualização

A cada iteração é desenhado o grafo bipartido (projetos à esquerda, alunos à direita):

| Cor | Significado |
|---|---|
| 🔵 Azul (tracejado) | proposta ativa nesta iteração |
| 🟢 Verde (contínuo) | emparelhamento temporário |
| 🔴 Vermelho (pontilhado) | rejeição |

### 4.6 Matriz final

Para cada aluno alocado, a matriz mostra:

- o projeto emparelhado;
- a **classificação do aluno na lista do projeto** (ex.: "Top 2 de 9 alunos na lista P3");
- a **classificação do projeto na lista do aluno** (ex.: "1ª escolha do aluno A33").

Assim fica visível o ganho ou a perda de cada lado. Se a flexibilização estiver ligada, os alunos alocados por ela não estão na lista de elegíveis do projeto, e a classificação aparece como "abaixo da nota mínima". A matriz é exportada em LaTeX.

### 4.7 Índice de preferência por projeto

Além da matriz por aluno, cada notebook calcula um índice **por projeto** (Parte 11), que resume o "ganho" ou a "perda" de cada lado:

| Coluna | Significado |
|---|---|
| Escolha média dos alunos | em média, em que posição (1ª, 2ª ou 3ª) os alunos alocados colocaram o projeto. Quanto mais perto de 1, melhor para os alunos |
| Classificação média na lista do projeto | em média, em que posição da lista do projeto (ordenada por nota) estão os alunos alocados. Quanto mais perto de 1, melhor para o projeto |

A tabela também mostra vagas, nota mínima, candidatos elegíveis e alocados. Projetos vazios aparecem com "–", e alunos alocados pela flexibilização (se ligada) ficam fora da classificação média. O índice é exportado em LaTeX.

### 4.8 Verificação de estabilidade e do máximo

A última parte de cada notebook verifica o resultado:

- **Pares bloqueantes:** um par (aluno, projeto) é bloqueante quando o aluno atinge a nota mínima, está livre ou prefere esse projeto ao que recebeu, e o projeto tem vaga ou tem alocado alguém com nota estritamente menor (empates de nota contam como indiferença). A contagem é feita logo após o Gale-Shapley e no emparelhamento final.
- **Máximo teórico:** calculado por fluxo máximo (origem → aluno → projeto elegível → destino, com a capacidade de cada projeto).

## 5. Resultados

Proposta final (`FLEXIBILIZAR_NOTA = False`, 10 iterações):

| | Projeto-primeiro | Estudante-primeiro |
|---|---|---|
| Alocados após Gale-Shapley | 57 | 57 |
| Alocados por caminho aumentado | +6 | +6 |
| **Total final** | **63** | **63** |
| Projetos vazios no final | 7 | 7 |
| Pares bloqueantes após Gale-Shapley | 0 | 0 |
| Pares bloqueantes no final | 6 | 8 |
| Alunos na 1ª / 2ª / 3ª escolha | 33 / 15 / 15 | 37 / 13 / 13 |
| Escolha média dos alunos | 1,71 | 1,62 |

Respeitando a nota mínima, o máximo teórico é **63 alunos**, e as duas versões o atingem. Os 7 projetos vazios são exatamente os que não têm nenhum candidato elegível.

O Gale-Shapley produz um emparelhamento estável, mas com 57 alunos. Os caminhos aumentados chegam ao máximo (63), porém movem alunos sem considerar suas preferências, o que cria pares bloqueantes. Por exemplo, A197 (nota 5) tem P41 como 1ª opção e é movido para P23, enquanto P41 fica com A7 (nota 4). Ou seja, há uma troca entre **tamanho máximo** e **estabilidade**: priorizamos o tamanho, como pede o enunciado ao exigir que cada iteração tente aumentar o emparelhamento, e os pares bloqueantes restantes são listados pelo notebook.

Com a flexibilização ligada (`FLEXIBILIZAR_NOTA = True`, 14 iterações), as duas versões alocam 70 alunos e nenhum projeto fica vazio, mas 7 alunos ficam em projetos cuja nota mínima não atingem (ver 4.4).


## Referência

Abraham, D. J.; Irving, R. W.; Manlove, D. F. (2007). *Two algorithms for the student-project allocation problem.* Journal of Discrete Algorithms 5(1), pp. 73–90.
