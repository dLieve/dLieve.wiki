Uma rota é composta de várias entregas com um portador já vinculado a entrega. Ao utilizar o método “CreateDeliveryServiceRoute” as entregas aparecem automaticamente no aplicativo do portador, na ordem em que foram enviadas. Para isso é obrigatório o envio dos seguintes campos: "Nome completo do cliente"; "Nome completo do entregador"; "Username"(usuário para acesso no aplicativo); "Número do pedido"; "Data da entrega"; "Tipo de deslocamento" (Carro, Moto, Bicicleta, A pé). Uma entrega pode ter N Notas fiscais e M volumes para cada nota. 


        private void CriaRota()
        {
            var ds = new DlieveServiceClient();

             /******* Mock InvoiceOrderOfServices******/
            // N notas para M volumes.
            List<Volumes> volumeList = new List<Volumes>();
            var volume = new Volumes();
            volume.Volume = "123456";
            volumeList.Add(volume);

            List<InvoiceOrderOfServices> serviceList = new List<InvoiceOrderOfServices>();
            var invoiceOrderOfServiceList = new InvoiceOrderOfServices
            {
                InvoiceOrderOfService = "123456",
                Volume= volumeList
            };
            serviceList.Add(invoiceOrderOfServiceList);
            /*****************************************/

            var model = new DeliveryServiceRouteItemModel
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
                //Info Portador
                CarrierFullName = "Nome Sobrenome", //not null
                CarrierCPF = null,
                CarrierEmail = null,
                CNPJTransportCompany = null,
                MobileAreaCode = null,
                Mobile = null,
                PhoneAreaCode = null,
                Phone = null,
                Username = "username", //username aplicativo - not null

                //Info Entrega
                OrderNumber = "987654321",
                InvoiceOrderOfService = null,
                InvoiceOrderOfServices = serviceList,
                CTeNumber = null,
                Description = "Descrição do produto",
                DeliveryDateTime = DateTime.Today,//dia da entrega Not Null
                IdExternalRouteId = "123456",
                InitialOdometer = null,

                //Info Veículo
                DisplacementType = "Carro", //Carro/Moto/Caminhão/Bicicleta/ A pé
                VehicleType = null,//Carro/Moto/Caminhão
                RegistrationPlate = null
            };

            List<DeliveryServiceRouteItemModel> list = new List<DeliveryServiceRouteItemModel>();
            list.Add(model);

            /*
             * Cria lista de entrega
             */
            var result = ds.CreateDeliveryServiceRoute (list, this.Autenticacao());
   
        }
