# RYLR998 LoRa on ESP32

`no_std` Rust code for the REYAX RYLR998 LoRa module on an ESP32, using Embassy and esp-hal. It wraps the module's AT commands in an async `Lora` struct with `init`, `send`, `send_to` and `recv`, and reports RSSI and SNR for each received packet.

## Wiring

| ESP32 | Connected to |
| --- | --- |
| GPIO4 (UART2 RX) | RYLR998 TXD |
| GPIO23 (UART2 TX) | RYLR998 RXD |
| GPIO5 | Buzzer, toggled on each received packet (optional) |

## Usage

`main.rs` holds both the driver and an example. Set `IS_A_RECEIVER` to `true` on one board and `false` on the other.

```rust
let config = LoraConfig::default_eu().network(18).sf(9);
let mut lora = Lora::new(uart, config);
lora.init().await;
lora.send("hello").await;
```

The example overrides the frequency to 915 MHz. Set the frequency and power to values allowed in your region.
