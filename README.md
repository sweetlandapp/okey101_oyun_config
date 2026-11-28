# okey101_oyun_config

101 Okey Meydan oyununun **sürüm kontrolü** dosyası. Oyun açılışta bu deponun
`version.json` dosyasını raw.githubusercontent üzerinden okur ve kendi derleme
numarasıyla (`pubspec.yaml` → `version: <ad>+<kod>`, kod kısmı; Play'deki sürüm
kodu) karşılaştırır. Depo **public** olmak zorunda: raw okuma kimlik
doğrulamasız. Dosya oyun sunucusundan bağımsızdır: sunucu kapalıyken ya da
taşınırken de güncelleme çağrısı çalışır.

Okunan adres:
`https://raw.githubusercontent.com/sweetlandapp/okey101_oyun_config/main/version.json`

## Alanlar

| Alan | Anlamı |
|---|---|
| `minVersion` | Derleme numarası bunun **altındaysa** güncelleme **zorunlu**: kapatılamayan pencere, GÜNCELLE mağazayı açar. |
| `targetVersion` | Bunun altındaysa güncelleme **önerilir**: GÜNCELLE / SONRA. |
| `infoVersion` | Bunun altındaysa yalnız sürüm yazısının yanında "Güncelle" görünür; pencere yok. Oyuncu istediği an dokunup günceller. |
| `versionName` | Pencerede ve sürüm satırında gösterilen yeni sürüm adı (`1.0.3` gibi). |
| `updateUrl` | GÜNCELLE'nin açacağı adres. **Boşsa** oyun kendi mağaza sayfasını açar (kurulu paketin Play sayfası). Doluysa o adres açılır: oyun başka mağazaya taşınırsa ya da paket adı değişirse eski sürümler buraya yönlendirilir. Yalnız `https://`, `market://` ve `appmarket://` adresleri kabul edilir; başkası yok sayılır. |
| `stores` | İsteğe bağlı, mağazaya özel değerler. Anahtar mağaza adıdır (`play`, `huawei`); içindeki alanlar üsttekilerin yerine geçer. Yazılmayan alan üstteki değeri kullanır. |

Sıra: zorunlu > önerilen > bilgi. Alan yoksa, bozuksa ya da dosya okunamazsa
oyun sessizce "güncel" sayar (ağ hatası oyuncuyu durdurmaz; internetsiz
Alıştırma her zaman çalışır).

Ayrıntılar:
- Numara değere **eşitse** altında sayılmaz (`targetVersion: 5` → derleme 5 uyarı görmez).
- `stores.<mağaza>` içindeki boş `updateUrl` (`""`), üstteki dolu adresin yerine
  geçer: o mağazanın derlemesi kendi mağaza sayfasını açar.
- Varsayılan mağaza sayfası Google Play'dir. Huawei derlemesi (`STORE=huawei`)
  için `stores.huawei.updateUrl` alanına `appmarket://details?id=<paket>` yazılır.
- `versionName` yalnız harf, rakam, nokta, artı ve tire içerebilir (en çok 20
  karakter); uymayan ad gösterilmez.
- Adres açılamazsa oyun kendi mağaza sayfasına düşer.

Mağazaya özel örnek (Huawei'de sürüm kodu ve adres farklı):

```json
{
    "minVersion": 1,
    "targetVersion": 12,
    "infoVersion": 12,
    "versionName": "1.2.0",
    "updateUrl": "",
    "stores": {
        "huawei": { "targetVersion": 11, "infoVersion": 11, "versionName": "1.1.9" }
    }
}
```

Paket adı değişti, eski paketi yeni sayfaya gönder:

```json
{
    "minVersion": 9999,
    "versionName": "2.0.0",
    "updateUrl": "https://play.google.com/store/apps/details?id=com.sweetland.yeni_paket"
}
```

## Yeni sürüm çıkarınca

1. Play'de yeni paket **yayına girdikten sonra** (öncesinde oyuncu mağazada
   eski sürümü bulur) `targetVersion` ve `infoVersion`'ı yeni derleme
   numarasına, `versionName`'i yeni ada çek.
2. `minVersion` yalnız eski sürümün **çalışmaması gerekiyorsa** yükseltilir
   (protokol değişti, kritik hata, sunucu taşındı). Zorunlu güncelleme oyuncuyu
   oyuna sokmaz; sık kullanılmaz.
3. Commit + push. Değişiklik oyuna bir sonraki açılışta iner (GitHub'ın
   önbelleği yüzünden birkaç dakika sürebilir).

Oyun sunucusundaki sürüm kapısı ayrıdır (`OKEY_MIN_CLIENT_BUILD`): o, eski
sürümün masaya oturmasını sunucuda engeller; oyuncuya görünen üç seviye bu
dosyadan gelir.

## İki mağaza (Google Play ve Huawei AppGallery)

Oyun iki mağazada çıkar; Huawei paketi `stores.huawei` altındaki değerleri kullanır (orada
olmayan alan üstteki değerden gelir).

- İnceleme günleri farklıdır. Bir mağazanın eşiği (`minVersion`, `targetVersion`, `infoVersion`),
  yeni sürüm **o mağazada yayına girmeden** yükseltilmez; yoksa oyuncu bulamayacağı bir sürüme
  zorlanır. Gerekirse Huawei eşikleri `stores.huawei` içinde ayrı tutulur.
- `stores.huawei.updateUrl` AppGallery sayfasını açar (`appmarket://details?id=com.sweetland.okey101`).
- Sunucudaki `OKEY_MIN_CLIENT_BUILD` tek sayıdır: ancak yeni sürüm iki mağazada da yayındayken
  yükseltilir.
