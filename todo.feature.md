#language: pt

Funcionalidade: Todo
    Para que eu possa organizar minhas tarefas a fazer e que já foram feitas.
    Eu acesso o site todomvc e add as tarefas e seus status.

    Cenario: Add Tarefas

        Dado que eu escrevo a tarefa que eu quero add
        Quando eu aperto ENTER
        Então a tarefa aparece na lista.

    Cenario: Concluir Tarefa

        Dado que eu já conclui a tarefa
        Quando eu marco a caixa de seleção
        Então a tarefa é riscada
        E some da lista "Active"

    Cenario: Remover uma tarefa

        Dado que eu quero remover uma tarefa
        Quando eu clico no X no final da linha
        Então a tarefa é removida

    Cenario: Mostrar incompletas

        Dado que eu quero ver apenas as tarefas em aberto
        Quando eu clico em "Active"
        Então o site mostra apenas as tarefas que não foram marcadas como concluidas

    Cenario: Mostrar concluidas

        Dado que eu quero ver apenas as tarefas concluidas
        Quando eu clico em "Completed"
        Então o site mostra apenas as tarefas marcadas como concluidas.

    Cenario: Mostrar todas as tarefas

        Dado que eu quero ver todas as tarefas cadastradas
        Quando eu clico em "All"
        Então o site mostra todas as tarefas                     

    Cenario: Limpar Concluidas

        Dado que eu quero remover tarefas Concluidas
        Quando eu clico em "Clear completed"
        Então as tarefas marcadas como "Completed" deve ser deletadas.