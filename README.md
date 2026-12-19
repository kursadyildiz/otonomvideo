# otonomvideo

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kursadyildiz/otonomvideo/blob/main/otonomvideo_anime_aksam.ipynb)

Ücretsiz AI kısa video pipeline'ı: Google Colab (T4) üzerinde arayüzsüz ComfyUI + Wan 2.2 TI2V 5B → ffmpeg ile 1080×1920 kurgu, Türkçe yazı ve geçişler.

## İlk format: "Sıradan Akşam, Anime Olsaydı"
El çizimi anime estetiğinde 4 gündelik Türkiye sahnesi (vapurda çay, mahalle bakkalı, yağmurda tramvay, balkonda gece), açılış kancası ve kapanış sorusu. Yaklaşık 15 sn, Reels / TikTok / Shorts için.

## Kullanım
1. `otonomvideo_anime_aksam.ipynb` dosyasını Colab'da açın.
2. Çalışma zamanı türü: **T4 GPU**.
3. Hücreleri sırayla çalıştırın. Final video `MyDrive/otonomvideo/otonomvideo_final.mp4` içine yazılır.

## Notlar
- ComfyUI web arayüzü açılmaz ve tünel kurulmaz; her şey notebook hücrelerinden API ile yürür.
- ComfyUI sürümü `3345662d` commit'ine sabitlenmiştir; API grafiği bu sürümle doğrulanmıştır.
- Yeni bölüm için 4. hücredeki `SCENES` listesini değiştirin.
- Model lisansı: Wan 2.2 (Apache 2.0). Paylaşırken platformların AI etiketini açın.

## İkinci format: "Kemal Bey" (PS2 tarzı mini sitcom)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kursadyildiz/otonomvideo/blob/main/kemal_bey_pilot.ipynb)

Sakin, ifadesiz Kemal Bey ("Hıı.") + saçmalayan müşteriler + ters köşe; ~55 sn, sarı altyazılı, 1080x1920.
Karakter kartları ve sahne kareleri **FLUX.2 [klein] 4B** (Apache-2.0) ile referanslı üretilir (karakter tutarlılığı), birkaç çekim **Wan 2.2 5B** ile hareketlenir. Tamamı ücretsiz Colab T4.
