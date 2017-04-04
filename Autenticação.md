Para cada request, é necessário enviar uma autenticação composta de usuário e senha fornecidas pelo sistema dLieve.

        public authentication Autenticacao()
        {
            var auth = new authentication
            {
                UserName = "usuário",
                Password = "senha"
            };
            return auth;
        }
