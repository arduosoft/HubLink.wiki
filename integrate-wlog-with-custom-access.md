## Integrate wlog in your application with custom access
In practices any client application can integrate with wlog whit easy, just calling REST apis.

At that moment we implemented only one simple api that record an event (in future implementation we also support bulk insert).

To add a log entry just call **http:/your-wlog-url/api/log** posting:

```json
{
  "SourceDate": "2015-12-20T11:17:38.8150506+01:00",
  "Message": "sample string 2",
  "Level": "<one of ERROR,INFO,DEBUG,WARNING>",
  "ApplicationKey": "<place here you app Public Key>"
}
```

or


```xml
<LogMessage xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/Wlog.Web.Code.Classes">
  <ApplicationKey><<place here you app Public Key>></ApplicationKey>
  <Level><<one of ERROR,INFO,DEBUG,WARNING>></Level>
  <Message>sample string 2</Message>
  <SourceDate>2015-12-20T11:17:38.8150506+01:00</SourceDate>
</LogMessage>
```


See **http:/your-wlog-url/help/** to get a full description of available services.

## Suggestiona about client implementation

To call a remote url, even nowadays it is usually faster tha in past, it's a cost. We have to reduse as much we can this overhead, using if it's possible:

* Async calls
* Buffering calls and make it in background
* send to remote log only useful data, using right levels


## We need contributors to extend our client support 
Please suggest any other missing log library implementation or, if you already done it, send us your implementation. We'd like to extend our client library support.
**you can simply contact us by open a issue**