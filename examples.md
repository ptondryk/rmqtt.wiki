# Examples

## Example 1

This example shows how to verify that `subscribe` was successful and how to call `await_new_message` with timeout.

```rust
extern crate rmqtt;

use std::time::Duration;
use std::thread;
use rmqtt::*;

fn main() {
    match MqttSessionBuilder::new("test-client-05", "localhost:1883")
            .credentials("user", "password")
            .clean_session()
            .will_message("test-topic-1", "test content", 0, false)
            .keep_alive(120)
            .connect() {
        Ok(ref mut mqtt_session) => {
            let subscribe_res = mqtt_session.subscribe("test-topic-2", 2);
            match mqtt_session.await_subscribe_completed(
                    subscribe_res.packet_id, None) {
                Ok(return_code) => {
                    println!("subscribe return code {:?}", return_code);
                }, Err(_) => {
                    println!("subscribe failed");
                }
            }
       
            // wait max 7 seconds on new message
            match mqtt_session.await_new_message(Duration::new(7,0)) {
                Ok(message) => {
                    println!("topic = {:?}, payload = {:?}", message.topic,
                        String::from_utf8(message.payload).unwrap());
                }, Err(_) => {
                    println!("no message received");
                }
            }
        }, Err(_) => { println!("connection failed"); }
    }
}
```