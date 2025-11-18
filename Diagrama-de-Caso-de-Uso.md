
```mermaid
usecaseDiagram
actor Bibliotecario as B
actor Usuario as U

B --> (Cadastrar Livro)
B --> (Atualizar Livro)
B --> (Remover Livro)
B --> (Gerar Relatórios)

U --> (Consultar Acervo)
U --> (Solicitar Empréstimo)
U --> (Devolver Livro)
