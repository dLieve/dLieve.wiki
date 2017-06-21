Para consultar o status de uma ou mais rotas, basta chamar o método "GetRouteStatus", passando como parâmetro o "IdExternalRoute" ou "InitialDateTime".

        public void ConsultarStatusRota()
        {
            var ds = new DlieveServiceClient();
            var request = new DeliveryServiceRouteRequest
            {
                IdExternalRoute = "123456",
                InitialDateTime = DateTime.Now
            };
            var itens = ds.GetRouteStatus(request, this.Autenticacao());

            foreach (var item in itens)
            {
                if (item.ErrorCode != null)
                {
                    Console.WriteLine("ErrorMessage =" + item.ErrorMessage);
                    Console.WriteLine("Error = " + item.ErrorCode);
                }
                else
                {
                    Console.WriteLine("Tipo=" + item.Type);
                    Console.WriteLine("Data e hora início da rota" + item.StartRouteDateTime);
                    Console.WriteLine("Data e hora fim da rota=" + item.FinishRouteDateTime);
                    Console.WriteLine("Odometro Inicial=" + item.InitialOdometer);
                    Console.WriteLine("Odometro Final=" + item.FinalOdometer);
                    Console.WriteLine("Id Externo da rota (IdViagem) =" + item.IdExternalRoute);
                }
            }
        }