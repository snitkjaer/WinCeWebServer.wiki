
![](https://github.com/snitkjaer/WinCeWebServer/blob/master/demo.jpg)

Both C# subscribers and broker are running the web server. When an event is published, the broker will forward the message to its C# subscribers by sending POST requests to the registered endpoints. Best practice for subscriber: one endpoint per event type

        [Route(HttpMethod.POST, "**/notify/position-change**")]
        public void Notify(HttpRequest req, HttpResponse res)
        {
            var data = req.ParseJSON<PublishedResource<PositionEvent>>();
            // do something
        }

        [Route(HttpMethod.POST, "/notify/something-change")]
        public void Notify(HttpRequest req, HttpResponse res)
        {
            ...
        }

        // how to subscribe an event
        var data = new Subscription()
        { 
             ClientId = clientId,
             Endpoint = string.Format("**http://localhost:{0}/position-change**", webConf.Port),
             SubscribedEvent = "position"
        };

        WebClient.PostJsonAsync(
             string.Format("http://localhost:{0}/subscribe", DefaultSettings.BrokerPort),
             data,
             OnSubscribed);

For C++ demo, the subscribers basically periodically send requests to the broker to check and pull data.