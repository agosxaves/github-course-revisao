===================================Revisão sobre o git==========================

git config --global user.name "Nome da pessoa" ==> Configurar o nome.

git config --global user.email "Email da pessoa" ==> Configurar o email.

git config user.name ===> Mostra o nome do usuário configurado.

git config user.email mostra o email do usuário configurado.

git config list ==> Mostra o nome e o email configurado através dos comando acima.

cd .git/ ==> Abre um diretório git.

git status ==> Serve para reportar as alterações que o arquivo sofreu.

git add <nome_do_arquivo> ==> Adicionar um arquivo ao índice.

git commit -m "<mensagem_do_commit>" ==> Fazer um commit.

git log ==> mostra uma hash com a modificação dele o autor.

git log --author="Nome do autor" ==> Ele filtra todos os commits do autor selecionado.

git shortlog ==> Mostra os autores em ordem alfabetica quantos commits fizeram e quais foram.

git log --graph ==> Mostra ele mostra em forma gráfica o que está acontecendo com as minhas branchs e as minhas versões.
