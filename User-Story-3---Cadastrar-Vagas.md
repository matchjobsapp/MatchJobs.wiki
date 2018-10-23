Como empresa EU QUERO cadastrar uma vaga PARA QUE POSSAM APARECER pessoas em busca de uma vaga que se identifiquem de acordo com os requisitos da vaga e localização


Para a realização dessa função é necessário preencher um formulário contendo os seguintes dados:


Nome fantasia, CNPJ, Estado, Cidade, CEP, Email, Telefone, Nome da vaga, Tipo de Contrato, Experiência, Requisitos, Idiomas.


Especificação Técnica


No caso de não haver cadastro para o login do Match Jobs, será necessário a criação de um cadastro profissional.

Todos os campos obrigatórios pelo menos um registro, no caso de campos que há possibilidades de mais informações, como telefone, requisitos e experiência. 

O cadastro do login do profissional deverá ser armazenado no Google Firebase, seguindo este JSON modelo como base:

    {
       “nome fantasia”: “randon S.A",
       “CNPJ": “00.000.000/0000-00",
       “estado": “São Paulo - SP",
       “cidade": “São Paulo",
       “cep”: “00000-000",
       “email”: "fulano.tal@email.com",
        "telefones": {
          "+55 11 99999-0000": {
            "tipo": "celular"
          },
          "+55 11 4444-0000": {
            "tipo": "fixo",
            "contato": "Alguém"
          },
          “nome da vaga": “analista de sistemas",
          “experiencia":{ 
                 “testes de sistemas”
        },
          “tipo de contrato”:{
                  “CLT",
                  “estagio”,
                  “menor aprendiz",
                  “Temporario"
        },
        “requisitos”:{
                    “ensino superior completo”
           },
          
          "idiomas": {
       “basico": “ingles basico",
       “intermediário: “ingles intermediário”,
       “avançado”: “ingles avançado”,
          },

Montado por Edson B. de Oliveira
