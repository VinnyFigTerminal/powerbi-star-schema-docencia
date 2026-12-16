# Esquema estrela para análise da docência

Projeto de modelagem dimensional no Power BI para analisar ofertas de disciplinas por professor, curso, departamento e período.

## Entendendo o desafio

O diagrama relacional do desafio liga Professor a Departamento e Disciplina a Professor. A associação Disciplina & Curso identifica os cursos em que a disciplina pode ser oferecida. O projeto usa essas entidades para analisar a docência e deixa alunos, matrículas e pré-requisitos fora do escopo.

## Modelo dimensional

A FatoOfertaDocente tem uma linha por oferta de uma disciplina para um curso, com o professor responsável, o departamento de vínculo do professor e a data de início. OfertaID identifica cada registro. Quando uma disciplina aparece em dois cursos, cada oferta por curso é contada separadamente. Os registros e as datas são fictícios.

| Dimensão | Chave na dimensão e na fato | Uso |
| --- | --- | --- |
| DimProfessor | ProfessorID | Professor responsável |
| DimCurso | CursoID | Curso da oferta |
| DimDisciplina | DisciplinaID | Disciplina oferecida |
| DimDepartamento | DepartamentoID | Departamento e campus de vínculo do professor |
| DimData | DataOferta | Data de início, mês, semestre e ano |

~~~mermaid
erDiagram
    DimProfessor ||--o{ FatoOfertaDocente : professor
    DimCurso ||--o{ FatoOfertaDocente : curso
    DimDisciplina ||--o{ FatoOfertaDocente : disciplina
    DimDepartamento ||--o{ FatoOfertaDocente : departamento
    DimData ||--o{ FatoOfertaDocente : data
~~~

## Montagem no Power BI Desktop

1. Importe os seis arquivos de `dados/` em **Obter dados > Texto/CSV**. Use a vírgula como delimitador e nomeie cada tabela com o nome do arquivo, sem a extensão.
2. Em **Transformar dados**, defina os IDs, Ano, Mes e Semestre como **Número inteiro** e DataOferta como **Data** nas duas tabelas. Confirme as datas no formato ISO (ano-mês-dia) e aplique.
3. Na exibição **Modelo**, use a tabela acima para conferir ou criar cinco relações ativas **1 para muitos**, com filtro em direção única da dimensão para a fato. Remova eventuais relações automáticas entre dimensões. Marque DimData como tabela de datas usando DataOferta.
4. Crie as medidas abaixo na FatoOfertaDocente.

~~~dax
Total de Ofertas = COUNTROWS(FatoOfertaDocente)
Professores com Oferta = DISTINCTCOUNT(FatoOfertaDocente[ProfessorID])
Cursos com Oferta = DISTINCTCOUNT(FatoOfertaDocente[CursoID])
~~~

5. Monte uma página com um cartão para cada medida, um gráfico de barras com Total de Ofertas por Professor e segmentações por Departamento e Semestre. Salve o relatório como `AnaliseDocencia.pbix`.

## Conferência

Sem filtros, os cartões devem mostrar 6 ofertas, 3 professores e 3 cursos. No segundo semestre, devem mostrar 2 ofertas, 2 professores e 2 cursos. Ana Lima tem 3 ofertas no total.

[Esquema em estrela no Power BI](https://learn.microsoft.com/pt-br/power-bi/guidance/star-schema) · [Criação de relações no Power BI Desktop](https://learn.microsoft.com/pt-br/power-bi/transform-model/desktop-create-and-manage-relationships)
