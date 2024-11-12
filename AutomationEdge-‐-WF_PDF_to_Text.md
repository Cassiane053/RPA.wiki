# Objetivo deste Robô

Este robô tem por objetivo ler um arquivo em PDF, separar suas linhas, identificar as informações buscadas e salvá-las em um novo arquivo de Excel.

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

![WF PDF to Text](https://drive.google.com/file/d/1Y-gY5qhE8vgVlfoTI3T33SQzGJ02h5_T/view?usp=sharing)

>Obs: Caso a imagem acima não carregue, acesse aqui: [Imagem 1](https://drive.google.com/file/d/1Y-gY5qhE8vgVlfoTI3T33SQzGJ02h5_T/view?usp=sharing)