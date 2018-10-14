# Controle de Versão (Git)

Esta página mostrará como funcionará o nosso sistema de versionamento de software utilizando o Git e o GitHub.

***

## O que é controle de versão e onde aprender?

Um **VCS** (Sistema de Controle de Versão) serve basicamente para controlar as versões de um projeto por meio do registro do histórico de desenvolvimento, o que facilita bastante o gerenciamento do andamento do trabalho. Para isso, uma série de recursos (comandos) são utilizados. O VCS que vamos utilizar é o mais famoso deles: o **Git**.

Penso que um dos cursos online de Git é o [Git Tutorial](https://www.codecademy.com/learn/learn-git), da Codecademy. Ele é bem objetivo e mostra os principais conceitos, até mesmo sobre repositórios remotos (que é a essência de uma organização do GitHub). Na verdade uma organização é como uma conta de usuário padrão, porém os seus recursos, como repositórios, são compartilhados com colaboradores. Estes conseguem, por exemplo, clonar de um repositório remoto da organização e trabalhar nele.

Para quem prefere algo mais textual, há também o site [Aprenda Git](http://aprenda.vidageek.net/aprenda/git), que aborda todos os comandos básicos do Git em uma só página.

Prossiga apenas quando estiver mais familiarizado com o Git.

## Padrões para o projeto

[Esta seção ainda está sendo feita. Mas é **muito** importante que vocês já aprendam a como trabalhar com o Git e com o GitHub]

Será recomendado o uso do [GitKraken], uma interface gráfica para Git que faz a execução dos comandos e a visualização da árvore de desenvolvimento fique mais limpa e objetiva.

Antes de tudo, clone os dois repositórios do projeto.

Caso esteja utilizando o GitKraken, faça o login com sua conta do GitHub e vá em _File > Clone Repo_ para selecionar o repositório no item _GitHub.com_:

![Clonar repositórios no GitKraken](http://oi67.tinypic.com/mpngm.jpg)

Caso algo dê errado tente clonar apenas pela URL mesmo. Você deverá ver depois algo assim:

![Árvore de desenvolvimento no GitKraken](http://oi64.tinypic.com/dzwkep.jpg)

Para cada atividade que um grupo tenha que fazer, é preciso criar um branch. Este deverá ter um nome com a seguinte estrutura: _nome-do-lider/nome-da-atividade_ (exemplo: _pedro-paulo/adicionar-tarefa_). Dessa forma, os branches ficarão localizados dentro de pastas com o nome dos líderes de grupo, como é mostrado na imagem.

Outras considerações:
* Sempre dê nomes de commits diretos e que resumem as alterações feitas. Divida os commits feitos de forma lógica;
* Não reutilize branches após fazer o merge para o master. Isso provavelmente causará conflitos entre arquivos antigos e futuros;
* Se for possível, use mais de um branch para as tarefas do grupo ao longo do desenvolvimento. Fazendo o merge de branches aos poucos ajuda a manter uma diferença menor em relação ao master. Um exemplo seria criar primeiro um branch chamado "criar-tarefa" e, depois de ter completado essa parte da atividade, imergí-la no master. Em seguida, cria-se outro branch que se chama "gerenciar-tarefas", e o processo se repete tantas vezes quanto for preciso. Resumindo, crie branches conforme a necessidade;
* Faça o pull em intervalos regulares, principalmente antes de fazer o push para o repositório remoto. É muito importante sempre ter a versão mais atualizada do projeto para fazer modificações nele. Para facilitar a resolução de eventuais conflitos, sugiro que sempre utilize o _stash/pop_ do Git antes de realizar o pull.

## Referências

Alguns links úteis:
* [O que é](https://help.github.com/articles/differences-between-user-and-organization-accounts/) uma organização no GitHub e [como criar uma](https://help.github.com/articles/creating-a-new-organization-from-scratch/);
* [Guia básico para uso do GitKraken](https://support.gitkraken.com/start-here/guide).