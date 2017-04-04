Com as entregas cadastradas, é possível buscar o status de cada entrega através do Id da entrega (gerado pela dLieve), Número do pedido ou Nota Fiscal.

        public void VerificaEntrega()
        {
            var ds = new DlieveServiceClient();
            var request = new DeliveryServiceRequest
            {
                IdDeliveryService = Id,
                OrderNumber = "Número do Pedido",
                InvoiceOrderOfService = “Nota fiscal”
            };
            var deliveryService = ds.GetDeliveryService(request, this.Autenticacao());

            if (deliveryService.ErrorCode != null)
            {
                Console.WriteLine("ErrorMessage =" + deliveryService.ErrorMessage);
                Console.WriteLine("Error = " + deliveryService.ErrorCode);
            }
            else
            {
                Console.WriteLine("IdDeliveryServiceStatus = " + deliveryService.IdDeliveryServiceStatus);
                Console.WriteLine("InvoiceOrderOfService = " + deliveryService.InvoiceOrderOfService);
                Console.WriteLine("OrderNumber = " + deliveryService.OrderNumber);
                Console.WriteLine("Description = " + deliveryService.Description);
                Console.WriteLine("Latitude = " + deliveryService.Latitude);
                Console.WriteLine("Longitude = " + deliveryService.Longitude);
                Console.WriteLine("EstimateDeliveryHour = " + deliveryService.EstimateDeliveryHour);
                Console.WriteLine("InitialEstimateDeliveryHour = " + deliveryService.InitialEstimateDeliveryHour);
                Console.WriteLine("DeliveryDateTime = " + deliveryService.DeliveryDateTime);
                Console.WriteLine("EstimateDeliveryDistance = " + deliveryService.EstimateDeliveryDistance);
                Console.WriteLine("IdNonDeliveryReason = " + deliveryService.IdNonDeliveryReason);
                Console.WriteLine("NonDeliveryDescription = " + deliveryService.NonDeliveryDescription);
                Console.WriteLine("StartDisplacementDateTime = " + deliveryService.StartDisplacementDateTime);
                Console.WriteLine("StartDisplacementLatitude = " + deliveryService.StartDisplacementLatitude);
                Console.WriteLine("StartDisplacementLongitude = " + deliveryService.StartDisplacementLongitude);
                Console.WriteLine("FinishDisplacementLatitude = " + deliveryService.FinishDisplacementLatitude);
                Console.WriteLine("FinishDisplacementLongitude = " + deliveryService.FinishDisplacementLongitude);
                Console.WriteLine("ReceiverName = " + deliveryService.ReceiverName);
                Console.WriteLine("ReceiverDocument = " + deliveryService.ReceiverDocument);
                Console.WriteLine("Description = " + deliveryService.NonDeliveryMessage);
                Console.WriteLine("ImageUrl = " + deliveryService.ImageUrl);
            }
        }
