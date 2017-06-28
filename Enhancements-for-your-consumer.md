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
