# Welcome to Appline Wiki!

## Explanation

***
This library will help create a connection between applications for data exchange between private and complex objects with Anonymous Pipes.

## Development

***
To connect between the two ends of a line, you must create a start point and a final point.
Create a starting point for sending simple messages.
`           NotifyMessage notifyMessage = new NotifyMessage();
            notifyMessage.Connected += NotifyMessage_Connected;
            notifyMessage.Disconnected += NotifyMessage_Disconnected;
            notifyMessage.Timeout += NotifyMessage_Timeout;
            notifyMessage.Message += NotifyMessage_Message;
            MessageLine line = LineFactory.Launcher(notifyMessage, "path\\app.exe", 3000, false, "-some 'send to second app'");
`
In the second application, specify the following code for the endpoint.
`            NotifyMessage notifyMessage = new NotifyMessage();`
            `notifyMessage.Connected += NotifyMessage_Connected;`
            `notifyMessage.Disconnected += NotifyMessage_Disconnected;`
            `notifyMessage.Timeout += NotifyMessage_Timeout;`
            `notifyMessage.Message += NotifyMessage_Message;`
            `MessageLine line = LineFactory.Application(notifyMessage,"pass entry point args");`

***
To transfer complex objects, the code will be slightly different.
`            NotifyContext<SomeDataContext> notifyContext = new NotifyContext<SomeDataContext>();`
            `notifyContext.Connected += NotifyMessage_Connected;`
            `notifyContext.Disconnected += NotifyMessage_Disconnected;`
            `notifyContext.Timeout += NotifyMessage_Timeout;`
            `notifyContext.Message += NotifyMessage_Message;`
            `ContextLine<SomeDataContext> line = LineFactory.Launcher<SomeDataContext>(notifyContext, "path\\app.exe", 3000, false, "-some 'send to second app'");`
A for the second point.
`            NotifyContext<SomeDataContext> notifyContext = new NotifyContext<SomeDataContext>();`
            `notifyContext.Connected += NotifyMessage_Connected;`
            `notifyContext.Disconnected += NotifyMessage_Disconnected;`
            `notifyContext.Timeout += NotifyMessage_Timeout;`
            `notifyContext.Message += NotifyMessage_Message;`
            `ContextLine<SomeDataContext> line = LineFactory.Application<SomeDataContext>(notifyContext, "pass entry point args");`
