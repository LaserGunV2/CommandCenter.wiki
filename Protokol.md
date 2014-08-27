# Gambaran Umum

Android mengirimkan paket-paket UDP ke Command Center pada port 21500, berisi string JSON yang dienkodekan dalam ASCII. Setiap JSON memiliki paling tidak satu parameter yaitu `type`, yang menyatakan ini type pesan apa.

Sebaliknya, Command Center mengirimkan paket-paket ke Android pada port 21501.

Contoh:

```javascript
{
    type: "event/update",
    ....
}
```

Parameter-parameter lainnya ditentukan oleh isi dari parameter `type`.

# Daftar Tipe

## `register`

Event ini digunakan Android untuk mendaftarkan diri ke server sesuai dengan game id nya. Paket ini di broadcast.

```javascript
{
    type: "register",
    gameid: "245",
    nomerInduk: "2003730013"
}
```

Paket ini akan direply dengan paket `confirm`

## `confirm`

Event ini digunakan server untuk membalas request `register`. Paket dikirimkan ke IP address android yang mengirim request register tadi.

```javascript
{
    type: "confirm",
    androidId: 3
}
```

## `event/update`

Tipe ini digunakan untuk melakukan update posisi prajurit tertentu. Isinya sesuai contoh di bawah ini:

```javascript
{
    type: "event/update",
    // time: 1407987901, (time belum butuh, kecuali kalau paketnya lama sampainya)
    androidId: 3
    location: "-6.87484,107.60588",
    accuracy: 279,
    heading: 180,
    action: "move"
}
```

action bisa berisi:

* `move`: update posisi prajurit
* `hit`: update + prajurit tertembak
* `shoot`: update + prajurit menembak 

## `endgame`

Perintah ini dikirimkan oleh server untuk memberitahu setiap prajurit bahwa permainan sudah berakhir. Android jika menerima paket ini akan kembali ke state unregistered.

```javascript
{
    type: "endgame"
}
```

# Contoh UDP Sender (Android)

```java
InetAddress address = ...
int port = ...
DatagramSocket outSocket = ...

StringWriter stringWriter = new StringWriter();
JsonWriter json = new JsonWriter(stringWriter);
json.beginObject();
json.name("type").value("event/shoot");
json.name("time").value(1407987958);
json.name("id").value("kris");
json.endObject();
byte[] buffer = stringWriter.toString().getBytes();
DatagramPacket packet = new DatagramPacket(buffer, buffer.length, address, port);
outSocket.send(packet);

outSocket.close();
```