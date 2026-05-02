# Module 08: High Level Networking - Reflection

**1. What are the key differences between unary, server streaming, and bi-directional streaming RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?**
* **Unary:** Klien mengirimkan satu *request* ke server dan mendapatkan satu *response* balasan, di mana klien menunggu hingga respons tersebut diterima[cite: 1]. Metode ini cocok untuk mengambil satu *item* dari *database*, autentikasi pengguna, atau melakukan perhitungan matematika[cite: 1].
* **Server Streaming:** Server mengirimkan aliran data (*stream*) sebagai respons kepada klien setelah menerima satu *request*[cite: 1]. Pendekatan ini sangat cocok untuk skenario di mana server harus mendorong data dalam jumlah besar secara terus-menerus, seperti *update* harga saham *real-time*, cuaca, atau mengirim *file* besar dalam bentuk *chunks*[cite: 1].
* **Bi-directional Streaming:** Klien dan server dapat saling mengirimkan banyak pesan secara bersamaan dalam aliran yang berkelanjutan (*real-time*, *two-way communication*)[cite: 1]. Metode ini cocok untuk aplikasi interaktif berkelanjutan seperti aplikasi *chat* atau analitik *real-time*[cite: 1].

**2. What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?**
* gRPC memiliki dukungan bawaan (*built-in*) untuk autentikasi dan *load balancing* yang dapat meningkatkan keamanan dan skalabilitas sistem[cite: 1]. Komunikasi yang efisien dan aman melalui gRPC dapat secara langsung meningkatkan performa sekaligus melindungi data selama transit di dalam arsitektur perangkat lunak[cite: 1].

**3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?**
* Tantangan utamanya adalah mengelola banyak proses secara bersamaan tanpa memblokir sistem[cite: 1]. Dalam Rust gRPC, hal ini ditangani dengan menggunakan fungsi asinkron (seperti `tokio::spawn`) untuk memproses pesan yang masuk di dalam *task* asinkron baru[cite: 1]. Selain itu, diperlukan manajemen *channel* (seperti `mpsc::channel`) dengan ukuran *buffer* yang dioptimalkan sesuai dengan ekspektasi trafik, serta penanganan *error* yang baik (misalnya dengan `unwrap_or_else`) agar kegagalan penerimaan pesan tidak membuat layanan terhenti[cite: 1].

**4. What are the advantages and disadvantages of using `tokio_stream::wrappers::ReceiverStream` for streaming responses in Rust gRPC services?**
* **Kelebihan:** Sangat praktis karena `ReceiverStream` berfungsi sebagai utilitas untuk mengubah ujung penerima (*receiver*) dari *channel* `tokio` menjadi *stream* yang kompatibel dan dapat bekerja dengan *framework* `tonic`[cite: 1]. Hal ini memungkinkan respons dikembalikan dengan mudah sebagai bagian dari aliran gRPC[cite: 1].
* **Kekurangan:** Kode menjadi sangat bergantung pada ekosistem spesifik `tokio` dan `tonic`. Jika di masa depan proyek perlu bermigrasi ke *runtime* asinkron lain, akan dibutuhkan *refactoring* yang cukup signifikan.

**5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?**
* Kode dapat dimodularisasi menggunakan *macro* seperti `pub mod services { tonic::include_proto!("services"); }` untuk membungkus kode Rust yang dihasilkan secara otomatis dari definisi Protobuf[cite: 1]. Untuk tingkat pemeliharaan yang lebih baik, setiap implementasi *service* (seperti `MyPaymentService`, `MyTransactionService`, `MyChatService`) sebaiknya dipisah ke dalam *file* atau modul Rust (*crate*) yang berbeda agar berkas *entry point* (`grpc_server.rs`) tidak menjadi terlalu tebal.

**6. In the `MyPaymentService` implementation, what additional steps might be necessary to handle more complex payment processing logic?**
* Dalam skenario dasar, kode hanya mensimulasikan proses dengan mengembalikan hasil sukses (`Ok(Response::new(PaymentResponse { success: true }))`)[cite: 1]. Untuk logika riil yang lebih kompleks, diperlukan:
    * Integrasi dengan *database* transaksi atau *gateway* pembayaran eksternal.
    * Validasi ketat terhadap *input* parameter (*user_id* dan *amount*).
    * Penanganan *error handling* untuk kasus seperti kegagalan otorisasi atau saldo tidak cukup menggunakan mekanisme `tonic::Status`.

**7. What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?**
* Adopsi gRPC sangat mendukung arsitektur *microservices* skala besar karena memfasilitasi komunikasi yang jauh lebih cepat dan efisien antar sistem[cite: 1]. gRPC menggunakan Protocol Buffers sebagai *Interface Definition Language* (IDL) dan mendukung berbagai bahasa pemrograman, sehingga memungkinkan interkoneksi yang mulus dalam lingkungan sistem yang ekosistem bahasanya beragam (*multi-language*)[cite: 1].

**8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?**
* **Kelebihan HTTP/2:** Memiliki fitur *multiplexing* yang memungkinkan banyak *request* dan *response* dikirim secara bersamaan melalui satu koneksi TCP tanpa *head-of-line blocking*[cite: 1]. HTTP/2 juga menggunakan *binary framing* yang mempercepat pemrosesan, serta fitur kompresi *header* (HPack) untuk mengurangi ukuran transmisi data[cite: 1].
* **Kekurangan gRPC (HTTP/2):** Kelemahan utamanya adalah dukungan *browser* yang masih rendah, sehingga pengaplikasiannya sering kali terbatas pada sistem internal (seperti *server-to-server*)[cite: 1]. Sebaliknya, REST dengan HTTP/1.1 didukung penuh oleh semua lingkungan *browser* standar[cite: 1].

**9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?**
* REST API mengikuti siklus *unary* yang kaku melalui metode HTTP (satu *request* untuk satu *response*)[cite: 1]. Klien harus terus melakukan *polling* atau *request* baru untuk mendapatkan pembaruan data. Sebaliknya, *bidirectional streaming* pada gRPC memungkinkan klien dan server beroperasi dan berinteraksi secara independen dalam satu koneksi persisten[cite: 1]. Keduanya dapat memancarkan aliran data kapan saja, sehingga jauh lebih responsif untuk aplikasi *real-time*[cite: 1].

**10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?**
* **gRPC (Protobuf):** Data diserialisasi ke dalam format biner yang ringkas[cite: 1]. Pendekatan berbasis skema (*schema-based*) ini secara otomatis memvalidasi setiap pesan terhadap kontrak API dan mendukung *code generation* di berbagai bahasa secara *native*[cite: 1]. *Parsing* data biner ini juga memakan lebih sedikit memori dan CPU[cite: 1].
* **REST (JSON):** Menggunakan format *plain-text* yang sangat fleksibel dan mudah dibaca oleh manusia[cite: 1]. Namun, sifat *schema-less* ini mengharuskan pengembang untuk menulis logika validasi ekstra secara manual[cite: 1] dan tidak memiliki kapabilitas bawaan yang seragam untuk *code generation* seperti Protobuf[cite: 1].