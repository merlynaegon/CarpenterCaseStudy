# Marangoz Oyunu Case Study

Bu proje, Marangoz Oyunu Case Study için Unreal Engine 5.7 üzerinde Blueprint kullanılarak hazırlanmıştır.

## Test Bilgisi

Proje aşağıdaki ayarlarla test edilmiştir:

- Net Mode: Play As Listen Server
- Number of Players: 4

## Kontroller

- E: Etkileşim
- G: Eldeki ürünü bırakma

## Yapılan Sistemler

- Ortak bütçe sistemi
- Ürün taşıma / bırakma sistemi
- Basit interaction sistemi
- Rastgele sipariş oluşturma
- Sipariş teslim ve ödeme kontrolü
- Yontma makinesinde ürün seçme ve üretme
- Yontma makinesi seçiminin tüm oyuncularda aynı görünmesi
- Boyama tezgahına ürün koyma ve geri alma
- Boya kutuları ile ürün rengini değiştirme
- Ürün renginin tüm oyuncularda güncellenmesi
- Basit outline sistemi

## Oynanış

Oyuncular ortak bir bütçe ile başlar. Belirli aralıklarla yeni siparişler oluşur. Oyuncular yontma makinesinden istenen ürünü üretir, ürünü alıp boyama tezgahına koyar ve boya kutuları ile rengini değiştirir.

Ürün sipariş alanına bırakıldığında sistem ürün tipini ve rengini kontrol eder.

- Ürün ve renk doğruysa tam ödeme alınır.
- Ürün doğru, renk yanlışsa ödemenin yarısı alınır.
- Ürün yanlışsa ödeme alınmaz.

## Multiplayer

Gameplay tarafındaki kararlar server üzerinden yürütülmektedir. Client tarafında yapılan etkileşimler server’a istek olarak gönderilir. Bütçe, siparişler, ürün taşıma durumu, ürün rengi ve yontma makinesi seçimi oyuncular arasında senkronize edilir.

## Klasör Yapısı

Proje dosyaları `Content/CarpenterGame` altında düzenlenmiştir.

Temel klasörler:

- Blueprints
- UI
- Data
- Inputs
- Interfaces
- Materials
- Meshes

## Not

Sanatsal detaylara odaklanılmadı. Öncelik sistemlerin düzgün çalışması, multiplayer akışı ve Blueprint düzeni oldu.