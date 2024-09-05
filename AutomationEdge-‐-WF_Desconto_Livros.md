# Objetivo deste Robô

Este robô tem por objetivo ler uma lista do Excel contendo informações de livros (título, autor, editora e valor).
A leitura do arquivo é feita e então adicionado um desconto de 10% e sobrescrever o valor ao final, salvando o arquivo.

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
| título | Título do livro | A noviça |
| autor | Nome do autor do livro | Patricia Vittorini |
| editora | Nome da editora | Coerência |
| valor | Valor inicial do livro | 59,90 |
| desconto | Desconto aplicado de acordo com porcentagem definida | 5,99 |
| descAplicado | Valor final com desconto | 53,90 |
| status | Status da linha (aplicado "ok" quando verificada) | ok |
| data | Data do salvamento | 2021-09-02 |



# Fluxo

![WF Desconto Livros](https://private-user-images.githubusercontent.com/36904667/363790642-ff2dd18a-5a25-47cc-b134-fde2cbe6f24a.JPG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjU1NzQ5ODAsIm5iZiI6MTcyNTU3NDY4MCwicGF0aCI6Ii8zNjkwNDY2Ny8zNjM3OTA2NDItZmYyZGQxOGEtNWEyNS00N2NjLWIxMzQtZmRlMmNiZTZmMjRhLkpQRz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTA1VDIyMTgwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZjYjA5MmRjMDk0NTg1NjUwMmMyNDE2MGY5M2YzNmQ0OGNlM2IzOTQ1MWRkY2ExNzBiNzdiYzQ2OWY4NjU5ZGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.4SvP-734tTYUwI1vD_tL0EmTp7FpfKQMY_xntqwYrEs)
