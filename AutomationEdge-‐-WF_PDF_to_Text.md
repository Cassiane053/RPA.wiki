# Objetivo deste Robô

Este robô tem por objetivo ler um arquivo em PDf, separar suas linhas, identificar as informações buscadas e salvá-las em um novo arquivo de Excel.

# Características

| Característica | Descrição |
|---------------------|----|
| Quantidade de Robôs | 01 |
| Quantidade de Workflows | 01 |
| Complexidade | Baixa |
| Esforço utilizado (em horas) | 01 hora |

# Variáveis

| Nome | Descrição | Conteúdo |
|---------------------|----|---|
| FILENAME | Variável com o nome do arquivo PDF | ${FILENAME} |
| OutputText | Conteúdo de cada linha do PDF | --- |
| row | Número da linha | 1103 |
| nome | Informação obtida na linha de Nome | Sabrina Santos |
| nascimento | Informação obtida na linha de Nascimento | 1998/02/01 |
| telefone | Informação contida na linha de Telefone | 4899999999 |


# Fluxo

![Fluxo RPA PDF to Text](https://private-user-images.githubusercontent.com/36904667/363805106-28b9b9c7-9796-4712-ace2-7af91e76ef13.JPG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUzMjI1MDUsIm5iZiI6MTcyNTMyMjIwNSwicGF0aCI6Ii8zNjkwNDY2Ny8zNjM4MDUxMDYtMjhiOWI5YzctOTc5Ni00NzEyLWFjZTItN2FmOTFlNzZlZjEzLkpQRz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MDMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTAzVDAwMTAwNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWQzYzlhOWViY2Y0YTY1YzFkMWY4MzFhMmRjZTQ4N2E2YjdhOTNlOGFiNzhiYmIxODdhOTVmZWRiZDZlNjg1YmQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.1aAcgQH9wQsP-OYTNnufNMsVmsub2ok1kipr6gMRhvA)

