# Disciplinas 2027/1: Departamento de Matemática, UFMT

Página com disciplinas, horários, docentes e salas do semestre 2027/1.

## Como atualizar

Tudo o que aparece na página vem de `dados/disciplinas.csv`. No GitHub, abra o arquivo, clique no lápis, edite e confirme em **Commit changes**. A página se atualiza em alguns minutos.

| Coluna | Como preencher |
|---|---|
| `curso` | Turma compartilhada: separe os cursos com ` + ` (com espaços) |
| `horario` | Código dia + hora + aulas. `21332` é segunda, 13:30, 2 horas. Separe os dias com `/` |
| `professor` | Vazio aparece como "A designar" |
| `sala` | Vazio aparece como "A definir". Uma sala vale para todos os dias. Se mudar conforme o dia, separe com `/` na mesma ordem do horário |

| `componente` | Nome do componente unificado, igual ao de `componentes.csv`. É o que define a compatibilidade |
| `base` | De onde veio essa classificação. `A confirmar` mostra um aviso na página |

## Filtro "Compatível com"

Uma turma serve para outra quando as duas condições valem:

1. as duas têm o mesmo `componente`, ou o componente da turma cursada traz o outro na coluna `cobre` de `dados/componentes.csv`;
2. as duas têm a mesma carga horária.

A Resolução Consepe 83/2017 (art. 8º) pede só 75% da carga horária e aceitaria 96 h no lugar de 64 h. A página não sugere esses casos, porque o estudante cursaria 32 h a mais.

Os componentes e as ementas vêm da Resolução Consepe 389/2023 (Anexos II e III) e do PPC da Matemática. A coluna `cobre` foi preenchida comparando as ementas e deve ser conferida pelo Departamento.

## Ver no computador antes de publicar

    python3 -m http.server 8000

Depois abra <http://localhost:8000>.
