## Setup
Before you can connect to the websocket you must enable the websocket within `<SYNAPSE_FOLDER>/bin/theme-wpf.json`. Within the file, there is an object for WebSocket, just search for it and set Enabled to true opposed to false. 

## Connectivity
Synapse UI Websocket exposes two urls which you can use to connect. The base url for these two urls is the following `ws://localhost:24892`. This url exposes two resources:
* execute `(ws://localhost:24892/execute)`
* attach `(ws://localhost:24892/attach)`
Before executing you must attach first or else you will get the response `NOT_READY`.

### Attaching
To attach you need to connect to the `attach` websocket and send the following message `ATTACH`, after doing so you should be greeted with a few messages
* `ATTEMPTING`
* `INJECTING`
* `CHECK_WL`
* `SCANNING`
* `READY`

Once you have received the `READY` response you may close the socket and connect to the execute websocket.

**NOTE**: If you're already attached and you try to attach again you will receive the `ALREADY_ATTACHED` message.

### Executing
To execute code, you must first attach, read the above if uncertain how to.
Once you have attached to roblox you can connect to the `execute` websocket, once you have connected any message you send will be executed, and you should get a response of `OK`

## Example code in rust using tungstenite.
```rs
use tungstenite::{connect, Message};
use url::Url;

fn attach() {
    let (mut socket, response) =
        connect(Url::parse("ws://localhost:24892/attach").unwrap()).expect("Can't connect");

    println!("Connected to the server");
    println!("Response HTTP code: {}", response.status());
    println!("Response contains the following headers:");
    for (ref header, _value) in response.headers() {
        println!("* {}", header);
    }

    socket.write_message(Message::Text("ATTACH".into())).unwrap();
    loop {
        let msg = socket.read_message().expect("Error reading message");
        println!("Received: {}", msg);
        if msg == Message::Text("ALREADY_ATTACHED".into()) || msg == Message::Text("READY".into()) {
            println!("Attached.");
            break;
        }
    
    }
    socket.close(None);
}
fn execute(code:&str) {
    let (mut socket, response) =
        connect(Url::parse("ws://localhost:24892/execute").unwrap()).expect("Can't connect");

    println!("Connected to the server");
    println!("Response HTTP code: {}", response.status());
    println!("Response contains the following headers:");
    for (ref header, _value) in response.headers() {
        println!("* {}", header);
    }

    socket.write_message(Message::Text(code.clone().into())).unwrap();
    loop {
        let msg = socket.read_message().expect("Error reading message");
        println!("Received: {}", msg);
        if msg == Message::Text("OK".into()) {
            println!("Executed code.");
            break;
        }
    }
    socket.close(None);
}

fn main () {
    attach();
    execute("print'poggers'")
}
```
View src [here](https://github.com/pozm/Synapse/tree/main/examples/rust-synapse-ui-websocket)