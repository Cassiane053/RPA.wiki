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

![WF Excel e Email](https://drive.google.com/file/d/1-D6e9eDfx5heWsOXfbnQUz64OmErRIEc/view?usp=sharing)

>Obs: Caso a imagem acima não carregue, acesse aqui: [Imagem 1](https://drive.google.com/file/d/1-D6e9eDfx5heWsOXfbnQUz64OmErRIEc/view?usp=sharing)
