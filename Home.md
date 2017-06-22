
## Create and start a basic consumer
You can easily create a consumer for yout message by extending the RabbitMqAbstractConsumer with your message type. 

In the following sample snippet the consumer is initialized with values from the configuration file

    public class MyRabbitConsumer : RabbitMqAbstractConsumer<MyMessage>
    {
        public MyRabbitConsumer() : base(new RabbitMqSettings
        {
            HostName = ConfigurationManager.AppSettings["Rabbit.HostName"],
            User = ConfigurationManager.AppSettings["Rabbit.User"],
            Password = ConfigurationManager.AppSettings["Rabbit.Password"],
            QueueName = ConfigurationManager.AppSettings["Rabbit.QueueName"],
            VirtualHost = ConfigurationManager.AppSettings["Rabbit.VirtualHost"],
            RoutingKey = ConfigurationManager.AppSettings["Rabbit.RoutingKey"]
        })
        {
            Console.WriteLine("My rabbit consumer has been created");
        }
    }

Once created the consumer can be started and will rise events for every catched message on the queue

    IConsumer<MyMessage> _consumer = new MyRabbitConsumer();    
    _consumer.MessageReceived += MyConsumerOnMessageReceived;
    
    _consumer.BeginConsume();

The handler for the event 

    private void MyConsumerOnMessageReceived(object sender, Envelope<MyMessage> envelope)
    {
        bool successfullyProcessed = MyMessageProcessor.Process(envelope.Message);
        envelope.GiveAck = successfullyProcessed;

        // And if you have a UI you can update it...
        Dispatcher.BeginInvoke(new Action(() =>
        {
            ReceivedMessagesList.Items.Add("Message Received: " + envelope.Message);
        }));
    }

## Enhancements for your consumer

TODO

## Send a message with your publisher

    public class MyRabbitPublisher : RabbitMqAbstractPublisher<MyMessage>
    {
        public MyRabbitPublisher() : base(new RabbitMqSettings
        {
            HostName = ConfigurationManager.AppSettings["Rabbit.HostName"],
            User = ConfigurationManager.AppSettings["Rabbit.User"],
            Password = ConfigurationManager.AppSettings["Rabbit.Password"],
            QueueName = ConfigurationManager.AppSettings["Rabbit.QueueName"],
            VirtualHost = ConfigurationManager.AppSettings["Rabbit.VirtualHost"],
            RoutingKey = ConfigurationManager.AppSettings["Rabbit.RoutingKey"]
        })
        {
        }
    }

Now you can setup your publisher

    IPublisher<MyMessage> _publisher = new MyRabbitPublisher();

and send all messages you want by calling

    _publisher.Publish(msg);

## Enhancements for your publisher

TODO

