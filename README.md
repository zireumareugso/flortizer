# flortızer

Claude için bir kadınla konuşma rehberi. Instagram DM'inin, story'nin, profilin ya da flört uygulaması eşleşmesinin ekran görüntüsünü atarsın, "ne yazayım" dersin. Skill de o kişiye özel 2-3 mesaj önerir, her birinin ne işe yaradığını söyler ve sıradaki hamleyi gösterir. Yüz yüze tanışma için de kullanılabilir.

Öneriler 1945 sonrası dilbilim, kadın edebiyatı ve feminist kuram, psikoloji, sosyoloji ve biyoloji araştırmalarına dayanıyor. Kaynakça `skills/insta-flort-kocu/references/arastirma-tabani.md` dosyasında.

## Neyi yapar, neyi yapmaz

Yapar:
- sohbeti açmak için kişiye özel bir kanca ve soru bulur
- iltifatı görünüşten zevke, fikre, emeğe kaydırır
- onun enerjisini ve flört stilini okur
- Teoman tarzı (dürüst, kendini tiye alan, acelesiz) ya da Barney tarzı (özgüvenli, abartılı mizah) ton verir

Yapmaz:
- negging, yalan, sahte kimlik, kıskandırma gibi manipülasyon teknikleri
- "hayır"dan ya da sessizlikten sonra ısrar
- reşit olmayan, sarhoş ya da rahatsız olduğu belli biri için mesaj

## Kurulum

**Claude Code:**

```
/plugin marketplace add zireumareugso/flortizer
/plugin install flortizer@flortizer
```

**claude.ai:** repodaki `flortizer-skill.zip` dosyasını indir, Ayarlar > Capabilities > Skills bölümünden yükle.

## Örnek

> (story ekran görüntüsü: kahve fincanı ve bir Tezer Özlü kitabı) buna ne yazayım

Skill şöyle önerir: `çocukluğun soğuk geceleri mi yoksa yaşamın ucuna yolculuk mu` (önce bunu at: kitabı fark ettiğini gösterir ve cevabı kolay bir soru).

## Lisans

MIT
