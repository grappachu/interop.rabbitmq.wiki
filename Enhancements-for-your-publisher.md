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