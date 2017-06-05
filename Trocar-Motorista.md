Para trocar o motorista de uma rota, basta chamar o método "ChangeCarrier" passando como parâmetro o Id da rota e o username do motorista.

        public void TrocarMotorista()
        {
            var ds = new DlieveServiceClient();
            var request = new ChangeCarrierRequest
            {
                IdExternalRouteId = "123456",
                Username = "usuário_aplicativo"
            };
            var result = ds.ChangeCarrier(request, this.Autenticacao());

            //Se tudo ocorreu bem o ErrorCode e ErrorMessage devem vir Null
            if (result.ErrorCode == null)
            {
                Console.WriteLine("ErrorMessage = " + result.ErrorMessage);
                Console.WriteLine("ErrorCode = " + result.ErrorCode);
            }
        }