# Objetivo deste Robô

Este robô tem por objetivo ler e comparar informações de duas planilhas ("DetalhesFuncionarios" e "DetalhesProjeto") e unir as informações para que sejam lidas e filtradas.
Após a filtragem, o robô deve calcular o valor do salário base + o valor do bônus a receber (caso faça parte do projeto), salvar em uma nova planilha a ralação de funcionários que receberão o bônus, suas informações gerais e o valor total a receber. Ao final, deve enviar a planilha por e-mail.

# Características

| Característica | Descrição |
|---------------------|----|
| Quantidade de Robôs | 01 |
| Quantidade de Workflows | 01 |
| Complexidade | Baixa |
| Esforço utilizado (em horas) | 02 horas |

# Variáveis

| Nome | Descrição | Conteúdo |
|---------------------|----|---|
| FuncNome | Nome do funcionário | Henry |
| Dept | Departamento do funcionário | Finance |
| DataNascimento | Data de nascimento do funcionário | 1984/01/19 |
| Contato | Telefone de Contato do funcionário | 999999999 |
| Endereco | Endereço do Funcionário | Mira Road |
| Email | E-mail do funcionário | henry@gmail.com |
| FuncID | ID do funcionário | 1.0 |
| MembroDoProjeto | Coluna que define se o funcionário é membro do projeto ou não | Yes / No |
| Basico | Valor do salário base do funcionário | 2500 |
| Bonus | Valor do Bônus à somar no salário | 4500 |
| TotalSalario | Valor total do salário mais o bônus | 7000 |


# Fluxo

![Fluxo RPA Excel e Envio de Email](https://private-user-images.githubusercontent.com/36904667/363793483-42462c52-8dfd-4277-b4be-06364d64b06c.JPG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUzMTM0MDMsIm5iZiI6MTcyNTMxMzEwMywicGF0aCI6Ii8zNjkwNDY2Ny8zNjM3OTM0ODMtNDI0NjJjNTItOGRmZC00Mjc3LWI0YmUtMDYzNjRkNjRiMDZjLkpQRz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTAyVDIxMzgyM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTllZjUzMGZkZDE3YTgwZjlkNTk2MTg2NmJjYmU4ODM5NWYwMTZmN2UyM2MxNjM5NGIyMDE5MGNkYjQxYTQyZmImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.82mRAPUKADrPQCWrPKi8j6-qeR1bzHgzbo_3o5Qyvi8)

