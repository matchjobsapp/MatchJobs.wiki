  Como profissional QUERO CRIAR UM LOGIN para poder cadastrar o meu perfil e VISUALIZAR VAGAS que se identificam com o meu perfil cadastrado.


 Para a realização dessa função é necessário preencher um formulário contendo os seguintes dados:

           Email, Senha, Nome Completo, Estado, Cidade.

Especificação Técnica
        
           No caso de não haver como visualizar as vagas com qual o profissional se identifica, o mesmo terá que efetuar um cadastro do login e assim poderá cadastrar o seu perfil para que o aplicativo possa localizar vagas de acordo com o perfil do profissional.

         O recrutador terá um cadastro de login para poder cadastrar as vagas disponíveis,e encontrar um candidato que tenha o perfil de acordo com a vaga.

          Caso o login for cadastrado com email do facebook ou google o mesmo terá uma confirmação no email.
          
         O cadastro do login do profissional deverá ser armazenado no Google Firebase, seguindo este JSON modelo como base:

    {
      “nome": “Fulano de Tal",
       “senha”: “palavra-chave-123”,
       “email”: "fulano.tal@email.com",
     “confirmação de email": "fulano.tal@email.com”,
        “estado”: “São Paulo - SP",
        “cidade": “São Paulo",
  
}

