## Thinkerer
● C++, [grpc](https://grpc.io/), protobuf
● Internal file-based storage
There were two logic vulnerabilities in the service.

Thinkirer is a simple messanger service. Users can write messages to each others. Thinkerer has grpc-based protocol. See list of aviable methods in the [thinkerer.proto](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/proto/thinkerer.proto) file.

### Forward message
The service has ability to forward one message to another user. To do this you should add ```MsgForward msg_forward = 6;``` field to a message and specify a forwarded message id and timestamp.

Look at the [GetMessageById](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L67) function to how the service finds the forwarded message. You can see there, there is no message permition checks: you can forward any message you like, you should only know its id and timestamp.

[Message id is the number thats incremented by one with each message](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L50). So, to get a valid message ids, you can send a message to yourself and see its id (and decrement it). 

To get a valid message timestamp you should first notice [that you should find timestamp approximately](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L68). So if need recent flags you can use current time as message timestamp.

To patch this vulnerability you should add permition check to the GetMessageById function.