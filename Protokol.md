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
    androidId: 3,
    location: "-6.87484,107.60588",
    accuracy: 279,
    heading: 180,
    action: "move",
    state: "alive/stand",
    idsenjata: 5, /* jika action == hit */
    counter: 123 /* jika action == hit */
}
```

action bisa berisi:

* `move`: update posisi prajurit
* `hit`: update + prajurit tertembak
* `shoot`: update + prajurit menembak 

state bisa berisi:
* `alive/stand`: artinya prajurit masih hidup dan sedang berdiri
* `alive/crawl`: artinya prajurit masih hidup dan sedang tiarap
* `dead/stand`: artinya prajurit sudah mati dan sedang berdiri
* `dead/crawl`: artinya prajurit sudah mati dan sedang tiarap

### Penjelasan: `hit`

Jika action adalah hit, maka paket akan berisi dua informasi tambahan:

* `idsenjata`: menunjukkan id senjata
* `counter`: counter dari id senjata tersebut.

Jika event hit ini dikirimkan saat registrasi, artinya assign senjata (`androidId` akan diasosiasikan sebagai pemilik dari senjata dengan `idsenjata` ini).

Jika event hit dikirimkan pada saat latihan, artinya prajurit ini tertembak. Command Center akan memeriksa counternya, apakah peluru penembak masih tersedia. Jika masih ada peluru, maka Command Center akan mengirimkan pesan `killed` ke prajurit ini.

## `killed`

Dikirimkan untuk menyatakan bahwa prajurit yang bersangkutan terbunuh (akibat tertembak).

```javascript
{
    type: "killed"
}
```

## `endgame`

Perintah ini dikirimkan oleh server untuk memberitahu setiap prajurit bahwa permainan sudah berakhir. Android jika menerima paket ini akan kembali ke state unregistered.

```javascript
{
    type: "endgame"
}
```

## `ping`

Dikirimkan oleh client untuk mengukur kecepatan jaringan. Jika server menerima paket ini, akan mengembalikan paket `pong`

```javascript
{
    type: "ping"
}
```

## `pong`

Digunakan untuk membalas paket `ping`

```javascript
{
    type: "pong"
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