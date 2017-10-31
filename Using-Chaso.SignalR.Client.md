First you need install this package from nuget as:
```
Install-Package Chaso.SignalR.Client -Version 1.0.0
```
Import the namespace `using Chaso.SignalR.Client;`

Create an instance of `SignalRClient<T>`, remember to create a new model to return messages from SignalR Server.

    class Program
    {
        static void Main(string[] args)
        {
            var url = "http://localhost:4478/signalr";
            var hubName = "MyHub";
            var eventName = "OnEvent";
            SignalRClient<MyModel> signalRClient = new SignalRClient<MyModel>(url, hubName, eventName);
            signalRClient.RegisterChannel("MyChannel");
            signalRClient.OnEventReceived += SignalRClient_OnEventReceived;

        }

        private static void SignalRClient_OnEventReceived(object sender, ChannelEvent<MyModel> e)
        {
            //Do something...
            Console.Write("Channel: {0}, Data Key: {1}, Data Value: {2}",e.ChannelName, e.Data.Key, e.Data.Value);
        }
    }

    public class MyModel {
        public string Key { get; set; }
        public string Value { get; set; }
    }

This model should be a representation of SignalR Server return.
