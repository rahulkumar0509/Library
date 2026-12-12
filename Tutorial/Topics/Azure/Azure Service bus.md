We use Azure service bus to define Queue system which can be used to asynchronously send message from one service to another service. For e.g., OrderService send Payment request to PaymentService. 

In one case like Big Basket, we place the order and sends the payment request and do not wait for it.
Once payment is done it will confirm back to order service, if it fails then user gets COD or retry payment option.

This is Asynchronous call, Order service sends message to Azure service bus Queue. 
Payment service have one backgroundService which keeps listeneing to any event from same queue.

## Setup 

1. We have sender & receiver part logic.

Sender part
====================
We have to define Publish event service class with interface. It is done in Infrastructure layer.
.AddScoped<IOrderQueuePublisher, OrderQueuePublisher>();

under OrderQueuePublisher class, define orderCreatedAsync method.
============================================================================
public class OrderQueuePublisher: IOrderPublisher
{
    private readonly ServiceBusClient _client;
    private readonly string _queueName;

    public OrderQueuePublisher(ServiceBusClient client)
    {
        _client = client;
        _queueName = "ordersqueue";
    }

    public async Task PublishOrderCreatedAsync<T>(T order)
    {
        ServiceBusSender sender = _client.CreateSender(_queueName);
        string payload = JsonSerializer.Serialize(order);
        ServiceBusMessage message = new ServiceBusMessage(payload);

        message.MessageId = Guid.NewGuid().ToString();

        try
        {
            await sender.SendMessageAsync(message);
        } 
        catch(Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}

And also define OrderCreatedEvent contract under Application layer.
========================================================================
public class OrderCreatedEvent
{
    public Guid OrderId { get; set; }
    public required Guid ProductId { get; set; }
    public int Quantity { get; set; }
}


And in dependencyInjection.cs
====================================
            services.AddSingleton<ServiceBusClient>(
                new ServiceBusClient(
                    configuration["ServiceBus:ConnectionString"],
                    new DefaultAzureCredential(),
                    new ServiceBusClientOptions
                    {
                        RetryOptions =
                        {
                            MaxRetries = 3,
                            Delay = TimeSpan.FromSeconds(2)
                        }
                    })
            );

And then we need consumer class as backgroundService in another MicroService.
==================================================================================
For this we need ServiceBusProcessor,

public class OrderQueueConsumer: BackgroundService
{
    private readonly ServiceBusProcessor _processor;
    public OrderQueueConsumer(ServiceBusClient client)
    {
        _processor = client.CreateProcessor("ordersqueue", new ServiceBusProcessorOptions
        {
            AutoCompleteMessages = false,
            MaxConcurrentCalls = 3 // no of message it can handles at any time.
        });
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _processor.ProcessMessageAsync += HandleMessage;
        _processor.ProcessErrorAsync += HandleError;

        await _processor.StartProcessingAsync(stoppingToken);

    }

// ReplyTo vs Event architecture
    private async Task HandleMessage(ProcessMessageEventArgs args)
    {
        var json = args.Message.Body.ToString();
        var order = JsonSerializer.Deserialize<OrderCreatedEvent>(json);
        Console.WriteLine($"Received order: {order.OrderId}");
        await args.CompleteMessageAsync(args.Message);

        // throw new Exception(
        // "Testing DLQ");
    }

    private Task HandleError(ProcessErrorEventArgs args)
    {
        Console.WriteLine($"Error in sibscribing the response: {args.Exception.Message}");
        return Task.CompletedTask;
    }
}

Similar to consumer, we can define DLQ handler
======================================================

only change is to add SubQueue = SubQueue.DeadLetter for ServiceBusProcessorOptions for DeadLetterConsumer class.

    public DeadLetterConsumer(ServiceBusClient client)
    {
        _processor = client.CreateProcessor("ordersqueue", new ServiceBusProcessorOptions
        {
            MaxConcurrentCalls = 5,
            AutoCompleteMessages = false,
            SubQueue = SubQueue.DeadLetter
        });
    }




ReplyTo versus separate response queue
Read dead letter queue
MessageId

Store MessageId and 

Negative scenarios
=============================
1. Message did not reach Product Service

use retry:
    var client =
new ServiceBusClient(
 connectionString,
 new ServiceBusClientOptions
 {
    RetryOptions =
    {
       MaxRetries = 5,
       Delay = TimeSpan.FromSeconds(2)
    }
 });

 
2. Product Service is down
Data is still in queue and when product service is back all the data comes to product services.

3. Duplicate Messages:
    Store processed message IDs in Table.,
    check for exisitng Messages id in consumer whenveer the events triggers.
    if(exists)
    {
        await args.CompleteMessageAsync(args.Message);
        return;
    }
    process the message
    add the new message id.

4. DLQ
Dead letter queue
define new ServiceBusProcessorOptions
{
    MaxConcurrentCalls = 5
}
Max Delivery Count = 10 // no of attmepts to deliver message.
after 10 retry it will move the message to dead letter queue
