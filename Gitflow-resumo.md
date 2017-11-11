# URL
<https://fjorgemota.com/git-flow-uma-forma-legal-de-organizar-repositorios-git/>

# Start
git flow init

# Iniciando uma nova feature
git flow feature start recurso-novo

- Mudará a branch para recurso-novo automaticamente

- Trabalhar

# Confirmar a feature
git add -all
git commit -m "nova feature"

# Finalizar (vai estar na branch develop)
git flow feature finish recurso-novo

# Release
git flow release start 0.1.0

- Fazer as mudanças/testes

# Para juntar a branch release a master
git flow release finish 0.1.0

# Bug
git flow hotfix start 0.1.2

- corrigie o bug

# Finaliza o bug
git flow hotfix finish 0.1.2

