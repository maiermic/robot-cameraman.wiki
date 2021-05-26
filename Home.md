Notes about research topics

## Cameras

### Panasonic
Only camera brand that is supported right now by the robot (create issue for any other camera you like to use). REST API is used. Live view and current state (e.g. zoom) via UDP.

### Sony
Not supported yet, but similar to Panasonic: [Camera Remote API](https://developer.sony.com/develop/cameras/) (REST). Live view via TCP. Current state only via REST request, e.g. long polling is required to get current zoom value, which is inaccurate due to latency.

Promising alternative: Multiport or LANC cable.

### Canon
- [EOS Digital SDK](https://developers.canon-europe.com/developers/s/article/Latest-EOS-SDK-Version-3-x) (PTP, USB cable)
- [CCAPI](https://developers.canon-europe.com/developers/s/camera) (HTTP)

## Transmitter

### Wi-Fi
Small range, but fast. Is currently used for manual control and streaming live image.

### Bluetooth 5 Long Range (Coded Phy)
Smartphone may be used as transmitter. Only a few [models](https://github.com/opendroneid/receiver-android/blob/master/supported-smartphones.md#list-of-devices-and-their-capabilities) with decent support. Smartphones only have low transmit power.

According to [this](https://www.arendi.ch/media/ble_5_-_longrange.pdf) presentation:

> Zusammenfassung
> * Im Moment gibt es noch keine zufriedenstellende Lösung mit coded
PHY
> * Kleiner Gewinn in Büroumgebung
> * Kein Gewinn im Freifeld
> * Die gemessenen Werte sind weit weg von den versprochenen 12dB

> Nachteile von Coded PHY:
> * Langsamere Kommunikation
> * 2-8 mal höherer Stromverbrauch
> * Risiko von Kollisionen mit anderen Funkgeräten steigt
> * Andere Funkgeräte werden eher gestört
> * Längere «Blindzeit» beim Central device

### [nRF24](https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF24-series)
Range of 1 km may be possible. Quite cheap. May be used to send GPS location of target and simple control commands.
* [Arduino + NRF24 simple tutorial and range test](https://www.youtube.com/watch?v=57pdX6b0sfw&ab_channel=TehnoManik)
* [Praxisbericht: NRF24L01 2,4 GHz Sende und Empfangsmodul für Arduino](https://www.rc-modellbau-portal.de/index.php?threads/nrf24l01-2-4-ghz-sende-und-empfangsmodul-f%C3%BCr-arduino.6753/)
* [Smart Buoy [Episode 2] - GPS, Radio (NRF24) and a SD card module tutorial](https://www.youtube.com/watch?v=xz1ix76U28E&ab_channel=T3chFlicks)
* [NRF24L01 PA NLA Funkmodul für Arduino](https://www.youtube.com/watch?v=-kNligGP8GU&ab_channel=AEQ-WEB)