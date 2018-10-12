Como profissional EU QUERO cadastrar meu currículo PARA QUE POSSAM APARECER oportunidades de trabalho que se identificam de acordo com meu perfil e localização.

Para a realização dessa função é necessário preencher um formulário contendo os seguintes dados:

Nome Completo, Sexo, Data de Nascimento, CPF, Nacionalidade, Cidade Residente, Email, Telefone, Experiência, Formação Acadêmica, Idiomas, Apresentação Profissional.

Especificação Técnica

No caso de não haver cadastro para o login do Match Jobs, será necessário a criação de um cadastro profissional.Nos campos email, nome completo, cidade o mesmo já estará com a informação dos campos preenchidos conforme o usuário ter criado o login.

Todos os campos obrigatórios pelo menos um registro, no caso de campos que há possibilidades de mais informações, como telefone, formação e experiência.
O Profissional será incluído na coleção referente a área cadastrada, TI, Adm, Financeira, Compras, etc.

	O cadastro deste profissional deverá ser armazenado no Google Firebase, seguindo este JSON modelo como base:
{
  "profissionais": {
    "administrativa": 
}
      "numero_cpf1": {
	“999.999.999-99”,
}
                "nome": {
"Fulano de Tal",
}
        "sexo": {
"M",
}
        "data_nascimento": {
"21/03/1999",
}
        "nacionalidade": {
"brasileira",
}
        "naturalidade": {
"São Paulo - SP",
}
        "endereco": {
          "logradouro": "Rua da casa",
          "numero": 1,
          "complemento": "Apartamento 201",
          "cep": "05000-000",
          "bairro": "O Bairro",
          "cidade": "São Paulo",
          "uf": "SP",
          "pais": "Brasil"
        },
        "email": "fulano.tal@email.com",
        "telefones": {
          "+55 11 99999-0000": {
            "tipo": "celular"
          },
          "+55 11 4444-0000": {
            "tipo": "fixo",
            "contato": "Alguém"
          }
        },
        "experiencias": {
         “nome da empresa”: “randon s.a”,
         “cargo”: “analista de sistemas”,
         “data de início": “20/08/2017”,
         “data de término": “23/03/2018",
},
        "formacao_academica": {
        “instituto de ensino": “UNINOVE",
       “area de estudo": “sistemas de informacao",
       “data de inicio": “15/02/2016",
       “data de termino": “20/12/2019",
},
        "idiomas": {
       “basico": “ingles basico",
       “intermediário: “ingles intermediário”,
       “avançado”: “ingles avançado”,
 },
        "apresentacao": ""
      }
    },
    "Contabilidade": {},
    "TI": {}
  }
}

