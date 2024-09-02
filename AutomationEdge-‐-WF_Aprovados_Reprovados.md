# Objetivo deste Robô

Este robô tem por objetivo ler uma lista do Excel contendo informações de alunos, como nome e valor das notas de cada matéria.
Após a leitura de todas as matérias, a média é calculada e os alunos com média igual ou menor à 60% são reprovados e os alunos com média maior que 61% são aprovados.
Dois arquivos são gerados ao final, um contendo o nome e notas dos alunos reprovados e outro contendo o nome e notas dos alunos aprovados.

# Características

| Característica | Descrição |
|---------------------|----|
| Quantidade de Robôs | 01 |
| Quantidade de Workflows | 01 |
| Complexidade | Baixa |
| Esforço utilizado (em horas) | 01 hora e 30 minutos |

# Variáveis

| Nome | Descrição | Conteúdo |
|---------------------|----|---|
| StudName | Nome do Estudante | Marcos |
| RollNo | Número da linha | 1103 |
| MathsMarks | Nota de Matemática | 10 |
| ScienceMarks | Nota em Ciências | 9 |
| ComputerMarks | Nota em Computação | 10 |
| EnglishMarks | Nota em Inglês | 8 |
| total | Valor total das notas | 37 |
| porcentagem | Porcentagem do valor mínimo necessário para passar | 80% |



# Fluxo

![Fluxo RPA Excel](https://private-user-images.githubusercontent.com/36904667/363791160-f0f1d051-cc1e-4eef-97c1-729362fa7eaf.JPG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUzMTI5MzYsIm5iZiI6MTcyNTMxMjYzNiwicGF0aCI6Ii8zNjkwNDY2Ny8zNjM3OTExNjAtZjBmMWQwNTEtY2MxZS00ZWVmLTk3YzEtNzI5MzYyZmE3ZWFmLkpQRz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTAyVDIxMzAzNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQ2NGFlOGI1MjlkMDY0MDg3MGZlZDU5ZDhiMmJkN2M4NTM0NGNlYTJiNDIwYWQxYTYxOWNjOThiMzNlM2ZiMmEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0._QQUuhbwxFW7tp4LlayI6FMLkZyX-cCfz7M3EM4uBaY)

