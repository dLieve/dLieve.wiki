Para consultar o status das entregas de uma rota, basta chamar o método "GetRouteItensStatus" passando o Id da rota. O Id da rota é criado pelo próprio embarcador e enviado pelo método "CreateDeliveryServiceRoute". O atributo "InvoiceOrderOfServices" é uma lista de notas fiscais, que contem para cada Nota Fiscal uma lista de Volumes.

        public void ConsultarStatus()
        {
            var ds = new DlieveServiceClient();
            var request = new DeliveryServiceRouteRequest
            {
                IdExternalRouteId = "123456",
                InitialDate = DateTime.Now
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
                    Console.WriteLine("Status Entrega=" + item.IdDeliveryServiceRouteItemStatus);
                    Console.WriteLine("Lista NotasFiscais/Volumes" + item.InvoiceOrderOfServices);
                    Console.WriteLine("Número Pedido=" + item.OrderNumber);
                    Console.WriteLine("Número Conhecimento=" + item.CTeNumber);
                    Console.WriteLine("Id Ocorrencias EDI=" + item.IdNonDeliveryReason);
                    Console.WriteLine("Motivo da não entrega =" + item.NonDeliveryDescription);
                    Console.WriteLine("Data e Hora Entrega Finalizada" + item.DeliveryDateTime);
                    Console.WriteLine("Data e Hora Entrega Iniciada" + item.StartDisplacementDateTime);
                    Console.WriteLine("Odômetro Inicial" + item.InitialOdometerValue);
                    Console.WriteLine("Odômetro Final" + item.FinalOdometerValue);
                    Console.WriteLine("Imagem 1=" + item.FirstImageUrl);
                    Console.WriteLine("Imagem 2=" +item.SecondImageUrl);
                    Console.WriteLine("Imgagem 3=" +item.ThirdImageUrl); 
                }
            }
        }