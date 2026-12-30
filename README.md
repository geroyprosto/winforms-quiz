# Almanca kelime oyunu

Türkçe ipuçlarından yola çıkarak Almanca kelime bulduğun 20 soruluk bir Windows Forms oyunu. Her turda ortadaki düğme sıradaki kelimenin ilk harfini gösterir. Doğru cevaplar yeşil, yanlış cevaplar kırmızı renkle işaretlenir. Son sorudan sonra puanını ve cevap anahtarını görebilirsin.

**C# · Windows Forms · .NET Framework 4.7.2**

## İlk tur

1. **BAŞLA** düğmesine bas. İlk harf **A**, ipucu ise “akşam” olacak.
2. Cevap alanına `abend` yaz ve ortadaki **A** düğmesine bas.
3. **A** kutusu yeşile döner, doğru sayısı bir artar ve **B** sorusu açılır.

Oyun, yanıtları yazıldıkları biçimiyle karşılaştırır. Küçük harf kullan ve yanıtın başında ya da sonunda boşluk bırakma.

## Windows’ta çalıştırma

Visual Studio’da **.NET masaüstü geliştirme** iş yükü ve **.NET Framework 4.7.2** hedefleme paketi kurulu olmalı.

```powershell
git clone https://github.com/geroyprosto/winforms-quiz.git
cd winforms-quiz
```

[proje.sln](proje.sln) dosyasını aç. Çözüm Gezgini’nde **paspaparola** projesine sağ tıklayıp **Başlangıç Projesi Olarak Ayarla** seçeneğini seç. **F5** ile başlat.

Komut satırını tercih ediyorsan Visual Studio Developer PowerShell içinde şu komutları çalıştırabilirsin.

```powershell
msbuild proje.sln /p:Configuration=Release
.\paspaparola\bin\Release\paspaparola.exe
```

## Kaynak kod

- [Form1.cs](paspaparola/Form1.cs) soru sırasını, cevap kontrolünü ve puanları yönetir.
- [Form1.Designer.cs](paspaparola/Form1.Designer.cs) harf düğmelerini, soru alanını ve sonuç tablosunu yerleştirir.
- [paspaparola.csproj](paspaparola/paspaparola.csproj) iki WAV dosyasını [ortak kaynak klasöründen](oyun/Resources) alıp uygulamaya gömer. Sesler için ayrıca klasör oluşturman gerekmez.

Çözümdeki [oyun](oyun) projesi ayrı bir form taslağıdır. Kelime oyunu **paspaparola** içinde çalışır.

<details>
<summary>English overview</summary>

A 20-question Windows Forms quiz with Turkish clues and German vocabulary. Open [proje.sln](proje.sln) on Windows with the .NET Framework 4.7.2 targeting pack installed. Set **paspaparola** as the startup project and press **F5**. Choose **BAŞLA**, type `abend` for the first clue and press **A** to check your answer. The game compares lowercase answers exactly.

</details>
