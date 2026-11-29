a priori, tentei filtrar os estudantes por nota mínima em seus projetos.

muitos dos projetos tinham nota mínima que os estudantes não conseguiam
atender, e assim eles ficavam vazios.

dessa forma, foi necessário flexibilizar as notas para que nenhum projeto
ficasse sem estudante (segundo a especificação do trabalho, todo projeto
deve ter obrigatoriamente 1 aluno)

depois disso, foi necessário aplicar o algoritmo do caminho alternado para
ter certeza de que nenhum projeto iria ficar sem aluno.

atualização: mudamos de ideia sobre a flexibilização.

olhando os dados com mais cuidado, os 7 projetos que ficavam vazios (P11, P13,
P19, P32, P33, P42 e P46) exigem nota 5, e nenhum aluno com nota 5 indicou
esses projetos. então não é o algoritmo que falha: não existe nenhum candidato
qualificado para eles.

o enunciado também diz que os projetos devem ser realizados "somente se o
máximo de alunos qualificados tenham tido o interesse". com isso, decidimos
que a proposta final respeita sempre a nota mínima e deixa esses 7 projetos
vazios, explicando o motivo no README e no relatório.

a flexibilização não foi apagada: ficou como opção (FLEXIBILIZAR_NOTA = True),
para comparar os dois cenários:
- sem flexibilização: 63 alunos (o máximo respeitando as notas), 7 projetos
  vazios, 10 iterações
- com flexibilização: 70 alunos, nenhum projeto vazio, mas 7 alunos com nota 4
  em projetos que exigem 5, e 14 iterações

outra coisa que percebemos: o caminho alternado aumenta o emparelhamento
(de 57 para 63), mas move alunos sem olhar as preferências deles, e o
resultado final deixa de ser estável (6 pares bloqueantes no projeto-primeiro
e 8 no estudante-primeiro). priorizamos o tamanho máximo e deixamos a
verificação de estabilidade no notebook para mostrar isso.

também apareceram detalhes na entrada: alguns alunos indicaram projetos que
não existem (P51 a P54), e essas preferências são descartadas com um aviso.
