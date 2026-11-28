# 02 | Requisitos e regras de negócio

RF descreve o que o sistema faz. RNF indica uma qualidade ou restrição. RN é uma regra que o domínio exige. Use IDs estáveis em toda a documentação.

## Requisitos funcionais

| ID | O sistema deve... | Ator | Critério de aceitação |
|---|---|---|---|
| RF01 | [Cadastro de alunos] | [Aluno] | [Cadastrar aluno corretamente.] |
| RF01 | [Criação de planos] | [Instrutor] | [Instrutor cria um plano.] |
| RF02 | [Adição de exercícios] | [Instrutor] | [resultado esperado.] |
| RF03 | [Consulta de planos] | [Instrutor] | [Aluno visualiza seu treino.] |
| RF04 | [ação] | [ator] | [resultado esperado] |

## Requisitos não funcionais

| ID | Qualidade / restrição | Como verificar (protótipo ou produção) |
|---|---|---|
| RNF01 | [Desempenho] | [Medir carregamento das telas.] |
| RNF02 | [Segurança] | [	Verificar autenticação e armazenamento das senhas.] |

## Regras de negócio

| ID | Regra | Exemplo de violação / resultado esperado |
|---|---|---|
| RN01 | [Permissão] | [Aluno tenta criar um plano e recebe acesso negado.] |
| RN02 | [Privacidade] | [Aluno tenta consultar o plano de outro aluno e recebe acesso negado.] |

Próximo: [03 - Casos de uso](03-casos-de-uso.md).
