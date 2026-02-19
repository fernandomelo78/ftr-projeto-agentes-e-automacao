#  Projeto: workflow-chatbot-telegram.json

##  Descrição

O presente projeto tem como objetivo retornar a **temperatura em graus Celsius** da cidade informada pelo usuário através de um chatbot integrado ao Telegram utilizando o n8n.

## Funcionamento

O workflow recebe o nome da cidade enviado pelo usuário via telegram, seguindo os passos
1 - solicita ao gemini que faça a extração da cidade e UF, 
2 - Faz o parse do JSON
     2.1  Se der erro, retorna a msg ao usuário via telegram para fornecer a cidade correta conforme exemplo
     2.2  Se der sucesso, se der sucesso verificar se esta completo a cidade e UF
3 - Consulta a API OpenWeatherMap
4 - Se encontrou as informações, envia a mensagem com os dados de temperatura
5 - Se não encontrou os dados, envia a msg de cidade não encontrada  com o exemplo
      
## Exemplos de Uso

| Entrada do Usuário | Retorno Esperado |
|--------------------|------------------|
| São José, SC | A temperatura em sao jose é de 28º C |
| Florianópolis, SC | A temperatura em florianopolis é de 28º C |
| Askaban, SC | Cidade não encontrada. Use o formato Cidade,UF.  (ex.: Florianópolis, SC) |



# Docker
# arquivo 
docker-compose.yml

# env
OPENWEATHER_API_KEY=
TELEGRAM_BOT_TOKEN=

# subindo a infra docker
Docker compose up -d

# Importando o workflow
- Acesse o N8n
- Clique em Create WorkFlow
- No workflow criado, acesse a opção import from file
- importe o arquivo workflow-telegram-chatbot.json

Após importação do arquivo, insira as credenciais do telegram e OpenWeatherMap, abaixo segue a criação das credenciais.

# Criando as credenciais no n8n

# Telegram
Acesse Create credential
Selecione Telegram API e clique em continue
Adicione a variável {{$env.TELEGRAM_BOT_TOKEN}} em Access Token
Clique em save

# OpenWeatherMap
Acesse Create credential
Selecione OpenWeatherMap API e clique em continue
Adicione a variável {{$env.OPENWEATHER_API_KEY}} em Access Token
Clique em save








