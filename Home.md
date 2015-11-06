
![](https://github.com/snitkjaer/WinCeWebServer/blob/master/demo.jpg)

Both C# subscribers and broker are running the web server so the broker can push the message to its C# subscribers by sending a POSt request the registered end point. Best practice: one endpoint per event

        [Route(HttpMethod.POST, "/notify/position-change")]
        public void Notify(HttpRequest req, HttpResponse res)
        {
            var data = req.ParseJSON<PublishedResource<PositionEvent>>();
        }

        [Route(HttpMethod.POST, "/notify/soemthing-change")]
        public void Notify(HttpRequest req, HttpResponse res)
        {
            ...
        }

For C++ demo, the subscribers will periodically send request to the broker to check and pull data.