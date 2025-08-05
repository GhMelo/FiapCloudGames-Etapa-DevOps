# Fiap Cloud Games - DevOps

processo de DevOps adotado no projeto Fiap Cloud Games, que inclui a gestão de código-fonte, containers, banco de dados e infraestrutura em nuvem, utilizando os serviços da Microsoft Azure

## Tecnologias

- ACR - Repositório de imagens Docker, com versionamento por build e pela tag latest. A tag latest reflete o estado da branch master.
- ACI - Serviço utilizado para instanciar containers Docker. A publicação é feita automaticamente sempre que uma imagem com a tag latest é enviada ao ACR. A aplicação pode ser acessada via:http://fiapgamesapi2025grupo10.eastus.azurecontainer.io/swagger/index.html
- Azure DevOps - Ferramenta utilizada para gerenciamento de repositório, automação de pipelines de CI/CD e controle de pull requests.
- Azure SQL Server - Banco de dados relacional em nuvem, utilizado para persistência de dados da API.
- New Relic - Ferramenta de monitoramento e observabilidade utilizada para acompanhar métricas de desempenho da aplicação e da infraestrutura, integrada ao Azure

## Passo a Passo

1. Em uma branch baseada na develop, faz o pull request dessa branch com alterações para a de develop
2. Pipeline CI roda e valida o build da API e do projeto de testes
3. Apos aprovação de uma pessoa (Feito assim para testes) o merge pode ser feito
4. Pipeline CI roda novamente em develop, ao final da pipeline como a branch fonte é a develop, é publicado o container do projeto no ACR com a versão do build
5. Apos fazer o pull request para a master e ser aprovado, a pipeline CI e CD rodam na master
6. Pipeline CI publica um novo container com a tag latest no ACR
7. Pipeline CD remove a instancia atual e adiciona uma nova no ACI com a ultima versao do container no ACR
8. Sistema fica disponivel com a nova versão em http://fiapgamesapi2025grupo10.eastus.azurecontainer.io/swagger/index.html 
9. Metricas podem ser observadas na plataforma do new relic

## Dockerfile

- O dockerfile esta na raiz do projeto, ele restaura e compila o projeto com as configurações do new relic
