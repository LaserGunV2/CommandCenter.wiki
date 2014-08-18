_[Status: Proposal]_

# Gambaran Umum

Android mengirimkan paket-paket UDP ke Command Center, berisi string JSON yang dienkodekan dalam ASCII. Setiap JSON memiliki paling tidak satu parameter yaitu `type`, yang menyatakan ini type pesan apa. Contoh:

```javascript
{
    type: "event/update",
    ....
}
```

Parameter-parameter lainnya ditentukan oleh isi dari parameter `type`.

# Daftar Tipe

## `event/update`

Tipe ini digunakan untuk melakukan update posisi prajurit tertentu. Isinya sesuai contoh di bawah ini:

```javascript
{
    type: "event/update",
    time: 1407987901,
    id: "kris"
    location: "-6.87484,107.60588",
    heading: 180
}
```

## `event/shoot`

Tipe ini digunakan untuk update seorang prajurit melepaskan tembakan. Isinya seperti contoh di bawah ini:

```javascript
{
    type: "event/shoot",
    time: 1407987958,
    id: "kris"
    location: "-6.87484,107.60588",
}
```

## `event/hit`

Tipe ini digunakan untuk update seorang prajurit yang terkena tembakan. Isinya seperti contoh di bawah ini:

```javascript
{
    type: "event/hit",
    time: 1407988085,
    id: "pascal",
    shooterid: "kris",
    location: "-6.87484,107.60588"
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