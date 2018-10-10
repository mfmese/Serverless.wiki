# Nedir?
* Scability (ölçeklendirilebilirlik) kavramnın önemli olduğu durumlarda, sunucu configurasyonu, yönetim işlemleri, hata yönetimi gibi konulara takılmadan uygulamayı yada bir fonksiyonu çalıştırabilmeye dayanan mimaridir.
* Herşeyin birer servis olarak kullanılmasıdır.
* İstek üzerine açılan (event-driven) geçici short-running hesaplama birimlerinin isteği tamamlaması ve kapanması mantığına dayanır.
* Azure fonksiyonları, Amazon lambda ve google cloud fonksiyonları serverless mimarisini kullanmak için altyapı sunar.
* **kubernate** üzerinden serverless frameworkü olan **fission** ile serverless mimarisini kullanabiliriz.

# Nelere Dikkat Edilmeli
* Fonksiyonların "Idempotent" olması: provider oluşan event sonucu fonksiyonu birden fazla kez çalıştırabilir.
* Long-running : execution zamanı belirli olmalıdır. Amazon lambda max 5 dakika sağlamaktadır.
* Response time: warm-up durumlarında latency yaşanabilir. serverless pluginleri kullanılabilir
* Provider bağımlılığı: düzgün bir abstractin yapılmadı ise, başka bir provider'a geçmek zor olacaktır.

# Open Source Serverless Framework
* Fission, OpenWhisk, Kubeless
* Bu frameworkler cloud provider agnostic'tir.
* Fission ve kubeless, kubernates'in çalıştığı her ortamda (public cloud, private cloud, laptop) çalışabilmektedir.

# Ne için kullanılır?
* Serverless mimarisi, herhangi bir extra efor ve infrastructure ile uğraşmadan zaman ve paradan tasarruf sağlar.


# Terimler?
## Fission
* Open source bir serverless framework olup, high-level olarak kubernates için bir abtraction layer sağlamaktadır.
* Pyhton, Go, .Net, NodeJS, Perl, Ruby gibi dillerde çalışabilmektedir.
* startup time hızlandırabilmek için built-in bir pre-warm-up mekanizmasına sahiptir.
* Küçük ve dinamik loader'ların bulunduğu warm container'ları maintain etmektedir.
* Cold-started anında ise "warm" container'lardan birisi seçilir ve fonksiyon load edilir.
* Bu sayede cold-start latency'leri ortalama "100msec" civarındadır.
* Using Fission significantly reduces the number of steps and time taken to develop and application.
### Konsept
* Environment : Webserver, dynamic loader ve bir fonksiyonun runtime özelinde parçalarını içeren bir container'dır. Bir fonksiyon oluşturulmadan önce bir environment oluşturulmalıdır
* Function : Execute olacak kod parçasıdır.
* Trigger : Fonksiyonları invoke eden bir event. "HTTP", "Time" ve "MQ" olmak üzere 3 adet trigger vardır. 

# Uygulama
* Fission kullanmak için kubernetes cluster ihtiyacı vardır. https://github.com/fission/fission/releases/download/0.6.0/fission-cli-windows.exe
* 
