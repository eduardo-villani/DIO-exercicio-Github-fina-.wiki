Welcome to the DIO-exercicio-Github-fina- wiki!

# Aqui você aprenderá como fazer um pull request:

Para fazer um pull request no GitHub, siga estes passos:

Fork o repositório: Primeiro, faça uma cópia do repositório que você deseja contribuir, clicando no botão "Fork" no canto superior direito da página do repositório.

Clone o repositório: Em seguida, clone o repositório para sua máquina local usando o comando git clone.

Crie um novo branch: Crie um novo branch para suas alterações usando git checkout -b nome_do_branch.

Faça as alterações: Faça as alterações necessárias no código ou nos arquivos do repositório.

Commit as alterações: Commite suas alterações com git add . e git commit -m "mensagem das alterações".

Envie as alterações: Envie suas alterações para o seu branch remoto usando git push origin nome_do_branch.

Crie o pull request: Volte para o GitHub, acesse o seu repositório e clique no botão "Compare & pull request" na página principal do repositório. Escreva uma descrição detalhada das suas alterações e envie o pull request.

Aqui está um exemplo visual para ajudar:
1. Fork the repository
2. Clone the repository to your local machine
3. Create a new branch (`git checkout -b feature-branch`)
4. Make changes to the code
5. Commit the changes (`git add .` and `git commit -m "Add a new feature"`)
6. Push the changes (`git push origin feature-branch`)
7. Open a pull request on GitHub

# Como fazer um Merge?
Para fazer um merge no GitHub, você deve combinar as alterações de um branch com o branch principal (geralmente chamado de "main" ou "master"). Aqui estão os passos detalhados:

Clone o repositório: Se ainda não o fez, clone o repositório para sua máquina local.

bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
Atualize seu branch principal: Certifique-se de que seu branch principal está atualizado.

bash
git checkout main  # Ou master, dependendo do seu repositório
git pull origin main
Verifique o branch que você quer mesclar: Mude para o branch que contém as alterações que você deseja mesclar.

bash
git checkout nome_do_branch
Mesclar o branch: Mescle o branch escolhido com o branch principal.

bash
git checkout main
git merge nome_do_branch
Resolver conflitos: Se houver conflitos, você precisará resolvê-los manualmente.

bash
# Edite os arquivos conflitantes para resolver os conflitos
git add arquivos_resolvidos
git commit -m "Resolvidos os conflitos durante o merge"
Envie o merge para o repositório remoto: Finalmente, envie as alterações mescladas de volta para o repositório remoto.

bash
git push origin main
Exemplo Completo:

bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
git checkout main
git pull origin main
git checkout nome_do_branch
git merge main  # Mesclar atualizações do main no seu branch de trabalho
git checkout main
git merge nome_do_branch
# Resolver qualquer conflito, se houver
git push origin main
Assim, você terá mesclado as alterações do seu branch com o branch principal no GitHub. Se precisar de mais ajuda ou tiver outras perguntas, estou aqui para ajudar!