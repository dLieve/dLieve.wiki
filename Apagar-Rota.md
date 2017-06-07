Para apagar uma rota, basta chamar o método "DeleteRoute", passando o "IdExternalRoute". Se tudo ocorrer bem O "ErrorCode" e o "ErrorMessage" devem vir nulos.

        public void ApagarRota()
        {
            var ds = new DlieveServiceClient();
            var request = new DeleteRouteRequest
            {
                IdExternalRoute = "123456"
            };
            var result = ds.DeleteRoute(request, this.Autenticacao());

            //Se tudo ocorreu bem o ErrorCode e ErrorMessage devem vir Null
            if (result.ErrorCode == null)
            {
                Console.WriteLine("ErrorMessage = " + result.ErrorMessage);
                Console.WriteLine("ErrorCode = " + result.ErrorCode);
            }
        }