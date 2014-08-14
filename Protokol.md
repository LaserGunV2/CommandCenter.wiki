_[Status: Proposal]_

# Gambaran Umum

Android mengirimkan paket-paket UDP ke Command Center, berisi string JSON yang dienkodekan dalam ASCII. Setiap JSON memiliki paling tidak satu parameter yaitu `type`, yang menyatakan ini type pesan apa. Contoh:

    {
        type: "event/move",
        ....
    }

Parameter-parameter lainnya ditentukan oleh isi dari parameter `type`.

# Daftar Tipe

## `event/move`

Tipe ini digunakan untuk melakukan update posisi prajurit tertentu. Isinya sesuai contoh di bawah ini:

    {
        type: "event/prajuritmove",
        time: 1407987901,
        id: "kris"
        location: "-6.87484,107.60588",
        heading: 180
    }

## `event/shoot`

Tipe ini digunakan untuk update seorang prajurit melepaskan tembakan. Isinya seperti contoh di bawah ini:

    {
        type: "event/shoot",
        time: 1407987958,
        id: "kris"
    }

## `event/hit`

Tipe ini digunakan untuk update seorang prajurit yang terkena tembakan. Isinya seperti contoh di bawah ini:

    {
        type: "event/hit",
        time: 1407988085,
        id: "pascal",
        shooterid: "kris"
    }
