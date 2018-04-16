## Thinkerer  
● C++, [grpc](https://grpc.io/), protobuf  
● Internal file-based storage  
There were two logic vulnerabilities in the service.  

Thinkirer is a simple messanger service. Users can write messages to each others. Thinkerer has grpc-based protocol. See list of aviable methods in the [thinkerer.proto](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/proto/thinkerer.proto) file.

### Forward message
The service has ability to forward one message to another user. To do this you should add ```MsgForward msg_forward = 6;``` field to a message and specify a forwarded message id and timestamp.

Look at the [GetMessageById](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L67) function to how the service finds the forwarded message. You can see there, there is no message permission checks: you can forward any message you like, you should only know its id and timestamp.

[Message id is the number thats incremented by one with each message](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L50). So, to get a valid message ids, you can send a message to yourself and see its id (and decrement it). 

To get a valid message timestamp you should first notice [that you should find timestamp approximately](https://github.com/HackerDom/ructf-2018/blob/master/services/thinkerer/thinkerer/thinkerer_stor.cc#L68). So if need recent flags you can use current time as message timestamp.

To patch this vulnerability you should add permission to check the GetMessageById function.

## Hologram

- C#, http-server, websockets, just binaries in vulnerable image
- 3 dimensional storage of "holograms"
- 2 logic vulns in service

"Holograms" is simple documents storage service, with a "limited" view in three-dimensional space.

### Vulnerabilities

#### Negative radius
You could open a websocket connection with negative radius, which provides you to bypass limits of "view" [WsServer.cs#L178](https://github.com/HackerDom/ructf-2018/blob/master/services/Hologram/Hologram/Ws/WsServer.cs#L178)  
`ws://10.60.27.1:5000/ws/holograms?x=0&y=0&z=0&rad=-100000000`

#### Query string Parsing
Query() methods provided query string parsing into the List<(string key, string value)>, so it can store same (key - value) pairs.
So, [WsServer.cs#L142](https://github.com/HackerDom/ructf-2018/blob/master/services/Hologram/Hologram/Ws/WsServer.cs#L142) check was a bit incomplete, so you could send same keys twice, but only first will be checked correctly. So, only the last kv pair, which is met in kv List, will be used after using custom ToDictionary() method.
`ws://10.60.27.1:5000/ws/holograms?x=0&y=0&z=0&rad=1&rad=100000000`

### Defence
The easiest way - create a proxy server, which is filtering incorrect query-strings and cutting negative "rad"s.

## Eloquent

- Python 3
- DOM Based XSS in a web server, written with in-page javascript execution.

### Syntax and logical mistakes
Because of wrong comparing and setting in javascript-file `static/js/frontend.js:106-118` when creating an article we can assign any value with prefix `'Current title:'` to the object with id=`mid-text` (in navigation bar). And it will be built into the html-page.
#### Attack
Using logical bug we can inject a html tag `<script>...</script>`. Possible way do it is using markdown syntax for create link inside an article. Doing requests to the other hosts is forbidden by CORS policy. It means, that we must do request to the out host. For example, we can write script, which build and submit html-form with a private suggestion to ourself with any information from the page (cookies in this case). All markdown text generates into html with some escaping, but it overcomes with adding javascript variables.

### Defense
Just fix the logical bug.


## Nodbrary

- NodeJS 
- storage with MongoDB

___________________
**Attack** 
<br> We know our `EC(a, b, p, G, n)` and two points on it:
<br> `G` - base point of `EC`
<br> `P` - user’s public key (You can find it before “Librarian's note:” at “Visits journal” page
<br><br>`P = nG`, where `n` is user’s _private key_ (or password for service).
<br>Our `EC` has very small `p` value. It means that we can try _discrete logarithm_ to solve. 

**Defense**
<br>You need to use one of precompiled good curves.
_________________________

**Attack** 
<br>There is an [vulnerability](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm#Signature_generation_algorithm) in ECDSA realisation. Using same `k` for signing, but need to use a random one each time.

a) So you can take `(m1, m2)` and `(s1, s2)` from journal (are located at the end of each note). Compute `k`.
<br>
b) Use `r` (from your own signature. It is same for everyone), `s` and `m` from needed user’s note to compute his _private key_. 

```py
k = (m1 - m2) * inverse_mod(s1 - s2, n) % n
priv_key = (s3*k - m3) * inverse_mod(r, n) % n
```

**Defense**
<br>a) remove **constant** `k` from curve initialisation. 
<br>b) generate **random** `k` for each sign (not only when it is undefined).
