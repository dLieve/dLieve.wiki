Para cadastrar uma ou mais entregas é necessário chamar o método “CreateDeliveryService”. Os únicos campos obrigatórios são: "Nome do cliente" e "Número do pedido".


        private void CriaEntrega()
        {
            var ds = new DlieveServiceClient();
            var model = new DeliveryServiceModel
            {
                //Cadastro Cliente
                CustomerEmail = "Email",
                CustomerFullName = "Nome Sobrenome",
                CustomerCPF = "CPF",
                AddressStreet = "Rua",
                AddressNumber = "Número",
                AddressComplement = "Complemento",
                AddressNeighborhood = "Bairro",
                AddressCity = "Cidade",
                PostalCode = "CEP",
                State = "Estado",
                CompanyName = "Nome Empresa",
                CNPJ = "CNPJ",

                //Info Entrega
                InvoiceOrderOfService = "Nota Fiscal",
                Description = "Descrição do Produto",
                OrderNumber = "Número do Pedido"
            };

            List <DeliveryServiceModel> list = new List<DeliveryServiceModel>();
            list.Add(model);
            
            /*
             * Cria lista de entrega
             */
            var result = ds.CreateDeliveryService(list, this.Autenticacao());

            foreach (var value in result.IdDeliveryServiceList)
                Console.WriteLine("IdDeliveryService = " + value);

            foreach (var value in result.ErrorCode)
                Console.WriteLine("ErrorCode = " + value);

            foreach (var value in result.ErrorMessage)
                Console.WriteLine("ErrorMessage = " + value);
        }
