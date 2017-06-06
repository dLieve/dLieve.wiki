Para consultar o status das entregas de uma rota, basta chamar o método "GetRouteItensStatus" passando o Id da rota. O Id da rota é criado pelo próprio embarcador e enviado pelo método "CreateDeliveryServiceRoute".

        public void ConsultarStatus()
        {
            var ds = new DlieveServiceClient();
            var request = new DeliveryServiceRouteRequest
            {
                IdExternalRouteId = "123456"
            };
            var itens = ds.GetRouteItensStatus(request, this.Autenticacao());

            foreach (var item in itens)
            {
                if (item.ErrorCode != null)
                {
                    Console.WriteLine("ErrorMessage =" + item.ErrorMessage);
                    Console.WriteLine("Error = " + item.ErrorCode);
                }
                else
                {
                    Console.WriteLine(item.IdDeliveryServiceStatus);
                    Console.WriteLine(item.IdDeliveryServiceRouteItemStatus);
                    Console.WriteLine(item.InvoiceOrderOfService);
                    Console.WriteLine(item.OrderNumber);
                    Console.WriteLine(item.CTeNumber);
                    Console.WriteLine(item.IdNonDeliveryReason);
                    Console.WriteLine(item.NonDeliveryDescription);
                    Console.WriteLine(item.FirstImageUrl);
                    Console.WriteLine(item.SecondImageUrl);
                    Console.WriteLine(item.ThirdImageUrl); 
                }
            }
        }