.NET Core & Elasticsearch Logging Infrastructure
Bu proje, .NET Core uygulamalarından gelen logların Elasticsearch 8.x üzerinde güvenli, performanslı ve otomatik yönetilen bir yapıda (DataStream) depolanmasını sağlayan kurumsal bir loglama altyapısıdır.

🚀 Mimari Özellikler
Veri Akışı: .NET Core -> Elastic.Clients.Elasticsearch -> DataStream (Elasticsearch).

Otomasyon: ILM (Index Lifecycle Management) ile 30 günlük otomatik silme periyodu.

Güvenlik: API Key tabanlı kimlik doğrulama ve RBAC (Rol Tabanlı Erişim Kontrolü).

Arama Performansı: Edge N-Gram analizörü ile "yazarken ara" (autocomplete) desteği.

🛠️ Teknik Altyapı
1. Docker & Servis Kurulumu
Proje, ortam bağımsızlığı için Docker Compose kullanılarak ayağa kaldırılmıştır.

Elasticsearch 8.15.0: Single-node modunda, güvenlik (x-pack) aktif şekilde yapılandırıldı.

Kibana: Log izleme, görselleştirme ve Dev Tools yönetimi için entegre edildi.

2. Veri Yönetimi (ILM & DataStream)
Logların depolama maliyetini yönetmek ve sorgu hızını korumak için aşağıdaki politikalar uygulanmıştır:

Retention Policy: Loglar 7 günde bir veya 50GB boyuta ulaştığında devredilir (Rollover).

Retention: 30 gün sonunda eski veriler otomatik olarak silinir.

crm-ds (DataStream): Loglar manuel indeks yönetimi yerine tarih bazlı otomatikleşmiş bir akış üzerinden kaydedilir.

3. Arama ve Analizör Optimizasyonu
Kullanıcı deneyimini iyileştirmek adına autocomplete_analyzer tanımlanmıştır:

Edge N-Gram: Kelimeler karakter parçalarına (örn: C -> Ca -> Can) ayrılarak anlık arama sonuçları üretilir.

Mapping: Veri modelleri (User, Log vb.) doğru veri tipleriyle (Text, Keyword, Integer) eşleştirilerek indeks boyutu optimize edilmiştir.

4. Yazılım Entegrasyonu
Kütüphane: Modern, System.Text.Json tabanlı Elastic.Clients.Elasticsearch kullanıldı.

Güvenlik: Kullanıcı adı/şifre yerine uygulama katmanında API Key (Encoded) kullanılarak güvenli bağlantı sağlandı.

Modelleme: Tüm log girişleri, Elasticsearch zaman serisi standartlarına uygun @timestamp alanı ile gönderilir.
