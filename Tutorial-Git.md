# Tutorial Git

Para executar todos os passos a seguir serão executados no terminal do git, sendo assim é necessário que este esteja instalado na máquina. Ele pode ser encontrado no [link](https://git-scm.com/downloads).

## Baixando o projeto para o PC 

Para baixar o projeto abra o **Git Bash** e entre na pasta onde desejar salvar. Em seguida digite o comando:

```
   git clone  git@github.com:barileao/arqcomp_assembly.git
```
Após baixar o projeto entre na pasta com o comando **cd <nome_da_pasta>**. 

## Enviando arquivos para este repositório

A partir de agora qualquer modificação feita nesta pasta o git detectará. Crie e edite os arquivos necessários para o envio ao repositório e em seguida vá ao terminal **Git Bash** e digite o comando:

```
   git status
```
Este comando exibe todas as modificações que foram feitas na pasta. Como exemplo, o arquivo **parte1.txt** foi renomeado para **parte1.s**. O git status exibiria as informações abaixo:

```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	deleted:    parte1.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	parte1.s

no changes added to commit (use "git add" and/or "git commit -a")
```

Para enviar essa nova modificação ao repositório digite o comando:

```
   git add .
```

O ponto no final do comando adiciona todos os arquivos modificados, ou seja, caso tivessem ocorrido modificações em mais de um arquivo todos seriam adicionados. O comando **add** diz para o git quais arquivos serão salvos e posteriomente enviados ao repositório.

Em seguida, para salvar a modificação digite o comando:

```
   git commit -m "<mensagem>"
```

Este comando salva de fato a modificação no git da sua máquina. Para enviá-la para o **github** digite o comando:

```
   git push origin master
```

Estes são os passo básicos para enviar coisas ao repositório. 

## Baixando arquivos para este repositório

Quando se trabalha em equipe usando o git é necessário baixar as atualizações que vão sendo feitas pelos integrantes do projeto. Para atualizar o código que está na sua máquina basta digitar o comando:

```
   git pull origin master
```




