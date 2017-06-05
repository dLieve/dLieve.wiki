Para alterar o veículo de uma rota, basta chamar o método "ChangeVehicle" passando como parâmetro o id da rota e a placa do novo veículo.

        public void TrocarVeiculo()
        {
            var ds = new DlieveServiceClient();
            var request = new ChangeVehicleRequest
            {
                IdExternalRouteId = "123456",
                Plate = "DUJ-5303"
            };
            var result = ds.ChangeVehicle(request, this.Autenticacao());

            //Se tudo ocorreu bem o ErrorCode e ErrorMessage devem vir Null
            if (result.ErrorCode == null)
            {
                Console.WriteLine("ErrorMessage = " + result.ErrorMessage);
                Console.WriteLine("ErrorCode = " + result.ErrorCode);
            }
        }