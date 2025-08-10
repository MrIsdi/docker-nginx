# Belajar Docker

cara menggunakan `docker run`

## Pertama: buka docker desktop

## Kedua: buka terminal jalankan command:

`docker run --name my-nginx -p 8080:80 -d nginx`

Dimana:

1. `--name` itu untuk bikin nama image di docker container
2. `-p` atau `--port` itu untuk mendefinisikan port berapa yang digunakan
3. `-d` itu untuk mengaju ke direktori apa yang dijalankan

Setelah menjalankan command tersebut silahkan buka browser kemudian buka link: `http://localhost:8080` maka akan muncul halaman awal pada nginx

## Ketiga: mengedit index.html yang ada pada direktori nginx

1. buat sebuah folder dengan nama docker-nginx (penamaan folder bebas), dengan command `mkdir docker-nginx`
2. kemudian buka folder tersebut, dengan command `cd docker-nginx`
3. buat sebuah folder dengan nama html, dengan command `mkdir html`
4. buka text editor untuk membuat sebuah file html dan isi tag html yang dijalankan contohnya: `<h1>Hello docker</h1>`
5. kembali ke terminal awal hentikan dan hapus docker yang dibuat tadi dengan command: `docker stop my-nginx` dan `docker rm my-nginx`
6. kemudian gunakan command: `docker run --name my-nginx -p 8080:80 -v "${PWD}\html:/usr/share/nginx/html:ro" -d nginx`

Setelah menjalankan command tersebut refresh browser tadi. maka hasilnya akan sesuai dengan index html yang dibuat
