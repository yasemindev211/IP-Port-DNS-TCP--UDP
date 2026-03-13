# Bilgisayar Mimarisi (CPU, RAM, Cache)

Bu başlık altında, bilgisayarın beyninden belleğine kadar nasıl çalıştığını anlamaya çalışacağım. Kod yazarken aslında bu parçaların nasıl işlediğini bilmek bana büyük avantaj sağlayacak.

## CPU İç Yapısı

CPU, yani işlemci, bilgisayarın “beynidir”. Kendi içinde iki temel parçaya ayrılıyor:

### ALU (Arithmetic Logic Unit)
Burası benim hesap makinem gibi. Tüm matematiksel ve mantıksal işlemleri burada yapıyorum:
- Toplama, çıkarma, çarpma, bölme  
- Karşılaştırmalar, mantıksal kontroller

### Kontrol Birimi (Control Unit)
Burası komutan gibi. ALU’ya ne yapacağını söylüyor ve CPU’nun diğer parçalarıyla veri akışını sağlıyor. Programdaki komutları tek tek okuyor ve yönlendiriyor.

---

## Cache Katmanları (L1–L2–L3)

Cache, CPU ile RAM arasındaki hızlı hafıza. Bazen RAM çok yavaş geliyor, işte cache devreye giriyor:

- **L1 Cache:** CPU’ya en yakın ve çok hızlı. Küçük ama kritik.  
- **L2 Cache:** L1’den biraz daha büyük ve biraz daha yavaş.  
- **L3 Cache:** Tüm çekirdekler arasında paylaşılıyor, büyük ama L1 kadar hızlı değil.

**Neden önemli?**  
CPU sürekli RAM’e gitseydi çok yavaş olurduk. Cache sayesinde sık kullandığım veriler çok hızlı geliyor ve işlerim hızlanıyor.

---

## RAM (Random Access Memory) Nasıl Çalışır?

RAM, bilgisayarımın geçici hafızası. Çalışan programlar ve veriler burada duruyor. Enerji kesilirse kayboluyor, yani kalıcı değil.  

- DRAM: Sürekli yenilenmesi gerekiyor  
- SRAM: Daha hızlı, genellikle cache’de kullanılıyor

CPU ile RAM arasındaki veri akışı çok önemli. Kod yazarken buradaki gecikmeleri bilmek bana optimizasyon yapma fırsatı veriyor.

---

## Kazanç

Bu konuyu anlamak bana şunları kazandırıyor:  
- Kodumun donanım seviyesinde nasıl işlediğini görebiliyorum  
- Performans odaklı daha bilinçli yazabiliyorum  
- CPU, RAM ve Cache’in nasıl etkileştiğini bilmek, bana gelecekteki projelerde büyük avantaj sağlar.

# İşletim Sistemi Temelleri (OS Basics)

Burada amacım, yazdığım kodun bilgisayarın üzerinde **gerçekte nasıl çalıştığını** anlamak. İşletim sistemi olayı biraz görünmez ama çok kritik.

## Kernel Nedir?

Kernel, işletim sisteminin kalbi.  
- Donanım ile yazılım arasındaki köprü gibi çalışıyor.  
- Belleğe, CPU’ya, disk ve giriş/çıkış aygıtlarına erişimi yönetiyor.  
- Kısaca, bilgisayarın tüm kaynaklarını organize eden “süper yönetici” diyebilirim.

---

## Süreç (Process) – İş Parçacığı (Thread) Farkı

- **Process (Süreç):**  
  Kendi bellek alanına sahip, bağımsız çalışan bir program örneği.  
  Örnek: Aynı anda açtığım Chrome ve VS Code ayrı süreçlerdir.  

- **Thread (İş Parçacığı):**  
  Process’in içinde çalışan daha küçük birimler.  
  Aynı process’in içinde birden fazla thread olabilir ve aynı bellek alanını paylaşırlar.  
  Örnek: VS Code’da bir yanda dosya editörün, bir yanda terminal, aslında farklı thread’lerde çalışıyor.

---

## Bellek Yönetimi Nasıl Yapılır?

- İşletim sistemi, RAM’i programlar arasında paylaştırıyor.  
- **Sanal bellek (Virtual Memory)** sayesinde her program kendi büyük bellek alanına sahipmiş gibi davranıyor.  
- Bellek yönetimi olmasaydı programlar çakışır, bilgisayar çökerdi.  

---

## CPU Zamanlayıcıları (Schedulers) Nedir?

- CPU’nun hangi süreçleri ne zaman çalıştıracağını belirleyen mekanizma.  
- Farklı algoritmalar var:  
  - **Round Robin:** Sırayla kısa süre CPU verir.  
  - **Priority Scheduling:** Önemli süreçleri öne alır.  
- Benim kodumun hızlı çalışması ve diğer uygulamalarla çakışmaması bu sayede mümkün.