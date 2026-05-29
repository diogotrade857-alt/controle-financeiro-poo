# Sistema de Controle Financeiro Acadêmico

Este projeto foi desenvolvido individualmente como avaliação da segunda unidade da disciplina de Programação Orientada a Objetos (POO).

## Sobre o Projeto e Minha Trajetória
O objetivo deste sistema é gerenciar movimentações financeiras diárias, separando o que é ganho (receitas) do que é gasto (despesas).

No semestre passado, eu tinha desenvolvido uma versão inicial deste mesmo sistema usando a lógica de programação estruturada (procedural), baseada em funções comuns e listas simples. Funcionava, mas confesso que conforme o código ia crescendo, ficava muito confuso lembrar o que cada índice de lista fazia (como saber se `t[2]` era o valor ou a categoria) e qualquer erro de digitação quebrava o saldo.

O desafio desta segunda unidade foi pegar esse meu código antigo e transformá-lo completamente usando Programação Orientada a Objetos. Foi um processo difícil no começo, pois entender conceitos tão abstratos exige uma mudança na forma de pensar, mas com bastante dedicação e estudo consegui aplicar os pilares da disciplina para deixar o sistema muito mais seguro e organizado.

## Conceitos de POO Aplicados (E minhas maiores dificuldades)

* **Classes e Objetos:** Essa foi a primeira grande mudança. Parar de jogar os dados soltos em listas e passar a criar "moldes" estruturados. Agora, cada movimentação financeira vira um objeto real na memória (`Receita` ou `Despesa`), com nome e identidade própria.
* **Herança:** Para não ter que reescrever os mesmos atributos (como data, valor, categoria e descrição) em vários lugares diferentes, criei a classe mãe abstrata `Transacao`. As classes `Receita` e `Despesa` herdam tudo automaticamente dela, o que me poupou muito trabalho e evitou repetição de código.
* **Encapsulamento:** No início, achei confuso entender os Getters, Setters e as propriedades (`@property`), mas percebi a importância deles quando precisei proteger os dados. Usei essa técnica para blindar o atributo `valor`. Agora, se alguém tentar digitar um valor menor ou igual a zero, o próprio objeto barra a inserção e joga um erro, impedindo que o saldo seja corrompido.
* **Polimorfismo:** Implementei um método chamado `exibir()` tanto na classe `Receita` quanto na `Despesa`. Embora tenham o mesmo nome, cada uma responde de um jeito na tela: a receita mostra uma bolinha verde (`🟢`) e a despesa mostra uma bolinha vermelha (`🔴`). Isso me ajudou a limpar o código, eliminando vários blocos de `if/else` que eu usava antes no menu principal.

## Persistência de Dados e Melhorias Extra
Além de converter o sistema para POO, fiz questão de manter e melhorar a persistência em arquivo. O programa lê e grava tudo em um arquivo `transacoes_poo.csv`. Mudei o separador antigo que era vírgula para ponto e vírgula (`;`), porque se o usuário digitasse uma vírgula na descrição, o arquivo antigo quebrava todo.

Também quebrei a cabeça para implementar uma lógica de **IDs automáticos**. Criei um contador que gera um número único para cada transação nova. E para o sistema não se perder quando é fechado e aberto de novo, fiz o código varrer o arquivo CSV, descobrir qual foi o último ID gravado e continuar a contagem dali para frente.

Se o sistema for executado pela primeira vez e não achar o arquivo CSV, eu programei uma carga automática de dados de teste direto na memória. Assim, é possivel ver o sistema funcionando logo de cara com exemplos reais, sem precisar cadastrar tudo do zero.
