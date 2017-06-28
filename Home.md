
## Create and start a basic consumer
You can easily create a consumer for your message by extending the RabbitMqAbstractConsumer with your message type. 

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

---------------------------------

## Enhancements for your consumer

Every customization you want to do about the behaviour of your consumer can be achieved by overriding the base methods. Here are some examples...

### Changing the serialization mode
If your message comes serialized as simple text instead of JSon (the package default). So let's override the method
<pre>
	protected override Message OnDeserializingMessage(string messageContentRaw, string contentType)
	{
	    switch (contentType)
	    {
	        case "application/json": 
	            return base.OnDeserializingMessage(messageContentRaw, contentType);
	        default: 
	            return Message.Parse(messageContentRaw);
	    }
	}
</pre>

###Changing the reading mode
I'm not sure why you should want to change this but you can do it... In this sample we just do the reverse for the received message.
<pre>
	protected override string OnReadingMessage(BasicDeliverEventArgs e)
	{
	    var encoding = e.BasicProperties.IsContentEncodingPresent()
	         ? Encoding.GetEncoding(e.BasicProperties.ContentEncoding)
	         : Encoding.Default;
	    var messageRaw = encoding.GetString(e.Body);
	    var reversed = string.Concat(messageRaw.Reverse);
	    return reversed;
	}
</pre>



---------------------------------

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

---------------------------------

## Enhancements for your publisher


### Changing the serialization mode
If you want to change the default JSon serialization process to add you custom logic just override the method
<pre>
	protected override string OnSerializeMessage(Message messageObject, out string contentType)
	{
	    var serialized = base.OnSerializeMessage(messageObject, out contentType);
	    var reverse = string.Concat(serialized.Reverse());
	    return reverse;
	}
</pre>

