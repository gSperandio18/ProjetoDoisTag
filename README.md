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
- Objetivo: um emparelhamento **estável e máximo** em que **todo projeto receba pelo menos 1 aluno**.

Os dados estão em [artefatos/entradaProj2.26TAG.txt](artefatos/entradaProj2.26TAG.txt).

## 2. Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| [BeneficiandoProjetos.ipynb](BeneficiandoProjetos.ipynb) | Versão **projeto-primeiro** (projetos propõem) — **proposta final** |
| [BeneficiandoEstudantes.ipynb](BeneficiandoEstudantes.ipynb) | Versão **estudante-primeiro** (alunos propõem) — simulação de comparação |
| `artefatos/*.gexf` | Grafos antes e depois dos caminhos aumentados, para abrir no [Gephi Lite](https://lite.gephi.org/) |
| `artefatos/tabelas_prioridade_em_latex/*.tex` | Matrizes finais de emparelhamento em LaTeX |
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

## 4. Lógica utilizada

### 4.1 Pré-processamento

1. **Leitura da entrada** com expressões regulares, gerando os dicionários `projetos` e `estudantes`.
2. **Filtro por nota:** remove da lista de cada aluno os projetos cuja nota mínima ele não atinge. Também são descartadas as preferências por projetos inexistentes (`P51`–`P54`, que aparecem na entrada para os alunos A2, A39, A51, A95 e A108).
3. **Lista de preferência dos projetos:** cada projeto ordena os candidatos elegíveis por **nota decrescente**. Empates mantêm a ordem do arquivo (número do aluno).

Após o filtro, **7 projetos não têm nenhum candidato elegível**: P11, P13, P19, P32, P33, P42 e P46.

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

Quando não há mais caminho aumentado, aplica-se a **flexibilização da nota mínima**: o primeiro projeto vazio (por número) recebe, entre os alunos livres que o indicaram como preferência, o de **maior nota** (em empate, o de menor número), mesmo sem atingir a nota mínima. Isso é necessário porque o enunciado exige ao menos 1 aluno por projeto e 7 projetos não têm nenhum candidato elegível. Por isso, são necessárias 14 iterações, e não as 10 sugeridas no enunciado: ao fim da 10ª, ainda há 4 projetos sem aluno.

### 4.4 Visualização

A cada iteração é desenhado o grafo bipartido (projetos à esquerda, alunos à direita):

| Cor | Significado |
|---|---|
| 🔵 Azul (tracejado) | proposta ativa nesta iteração |
| 🟢 Verde (contínuo) | emparelhamento temporário |
| 🔴 Vermelho (pontilhado) | rejeição |

### 4.5 Matriz final

Para cada aluno alocado, a matriz mostra:

- o projeto emparelhado;
- a **classificação do aluno na lista do projeto** (ex.: "Top 2 de 9 alunos na lista P3");
- a **classificação do projeto na lista do aluno** (ex.: "1ª escolha do aluno A33").

Assim fica visível o ganho ou a perda de cada lado. Para alunos alocados por flexibilização, que não estão na lista de elegíveis do projeto, a classificação aparece como `ESN`. A matriz é exportada em LaTeX.

## 5. Resultados

| | Projeto-primeiro | Estudante-primeiro |
|---|---|---|
| Alocados após Gale-Shapley | 57 | 57 |
| Alocados por caminho aumentado | +6 | +6 |
| Alocados por flexibilização | +7 | +7 |
| **Total final** | **70** | **70** |
| Projetos vazios no final | 0 | 0 |
| Iterações | 14 | 14 |

Respeitando a nota mínima, o máximo teórico é **63 alunos** (calculado por fluxo máximo), e as duas versões o atingem antes da flexibilização.


## Referência

Abraham, D. J.; Irving, R. W.; Manlove, D. F. (2007). *Two algorithms for the student-project allocation problem.* Journal of Discrete Algorithms 5(1), pp. 73–90.
