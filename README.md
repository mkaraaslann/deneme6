# Fotoğraftan müşteri kaydı

Pasaport, kimlik ya da müşterinin yazdığı not fotoğraflarından müşteri bilgilerini okuyup büyük harfle bir listeye kaydeden web sayfası. Fotoğrafları Claude okur. Pasaportun alt şeridindeki (MRZ) pasaport no, doğum tarihi, geçerlilik tarihi ve kişisel no kontrol hanesiyle doğrulanır.

## Kurulum

1. Bu klasördeki `index.html` ve `README.md` dosyalarını bir GitHub deposunun ana dizinine yükleyin.
2. Deponun Settings → Pages bölümünde Source olarak "Deploy from a branch", Branch olarak `main` ve `/ (root)` seçip kaydedin.
3. Sayfayı açıp giriş yapın. Ayarlar'a Claude API anahtarını bir kez girin. Anahtarı console.anthropic.com adresinden alabilirsiniz, kullandıkça ücretlendirilir.

## Verilerin saklanması

- Müşteri listesi ve API anahtarı yalnızca kullanılan cihazın tarayıcısında saklanır. İkisi de giriş şifresinden türetilen anahtarla şifrelenir (PBKDF2 + AES-GCM).
- Fotoğraflar saklanmaz. Okuma sırasında doğrudan Anthropic API'sine gönderilir.
- Başka bir cihaza taşımak için Ayarlar'dan "Yedek indir" ile şifreli yedek alıp diğer cihazda "Yedekten yükle"yi kullanın.
- Tarayıcı verileri silinirse liste de silinir. Düzenli yedek alın.

## Güvenlik notları

- Şifre kodda düz yazılmaz, yalnızca SHA-256 karması bulunur. Yine de depo herkese açık olduğu için karma görülebilir. Bu yüzden şifrenin uzun ve tahmin edilmesi zor olması önerilir.
- Giriş ekranı sayfanın kendisini gizlemez, kayıtlı verileri korur: şifre bilinmeden listedeki bilgiler ve API anahtarı okunamaz.
- Şifre değişirse eski şifreyle kaydedilmiş veriler açılamaz. Değiştirmeden önce verileri yeni şifreye aktarmak gerekir.
- Kişisel veriler (pasaport bilgileri) KVKK kapsamındadır. Sayfayı yalnızca yetkili kişilerin kullandığı cihazlarda açın.
