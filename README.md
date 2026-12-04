# plc-agirlik-bazli-ayristirma-sistemi
Siemens TIA Portal (S7-PLCSIM) ve Factory I/O ile geliştirilmiş, modüler PLC mimarisine sahip ağırlık kontrollü 3 yönlü otomatik kutu ayrıştırma sistemi.
<img width="1347" height="841" alt="Ekran görüntüsü 2026-12-04 211352" src="https://github.com/user-attachments/assets/44a2b02d-86b3-4b17-9bee-1b16d47a6188" />


## Kullanılan Teknolojiler
* **PLC Programlama:** Siemens TIA Portal (Ladder Logic - LAD)
* **Simülasyon:** S7-PLCSIM & Factory I/O
* **Mimari:** Modüler Fonksiyon Blokları (FC) ve Global Veri Blokları (DB)

## Sistem Çalışma Mantığı ve Ağırlık Aralıkları
1. **Besleme ve Yığılma Kontrolü:** Kutu tartı bandına girdiğinde (`%I0.0`) giriş konveyörü durdurulur ve yığılma önlenir.
2. **Merkezleme ve Hassas Tartım:** Kutu tartı bandının merkezinde konumlandıktan sonra bant durdurulur, analog sensörden (`%ID30`) gelen veri `NORM_X` (0.0–10.0) ve `SCALE_X` (0.0–10.0) bloklarıyla gerçek kilogram değerine dönüştürülerek hafızaya kaydedilir.
3. **3 Yönlü Yönlendirme (Pop-up Wheel Sorter):** Kaydedilen ağırlık `IN_RANGE` bloklarıyla karşılaştırılarak kutu ilgili hatta aktarılır:
   * **0.5 – 3.0 kg (Hafif):** Sol Konveyör (`%Q0.2` + `%Q0.6`)
   * **3.001 – 7.0 kg (Orta):** Ön / İleri Konveyör (`%Q0.6`)
   * **7.001 – 10.0 kg (Ağır):** Sağ Konveyör (`%Q0.4` + `%Q0.6`)
4. **Tahliye ve Sıfırlama:** Kutu ilgili çıkış sensöründen geçtiğinde kenar tetikleme (P-Edge) ile sistem hafızası sıfırlanır ve bir sonraki kutu tartıya alınır.

## Yazılım Mimarisi
* **`FC1_Sistem_Kontrol`:** Start/Stop mühürleme ve `Sistem Aktif` kontrolü.
* **`FC_Besleme_ve_Tarti`:** Giriş/tartı konveyör kontrolü, merkezleme ve tartım zamanlayıcıları (`TON`), çıkış sensörü sıfırlama mantığı.
* **`FC3_Analog_Tartim`:** Analog tartı verisinin ölçeklenmesi (`NORM_X` / `SCALE_X`).
* **`FC_Yonlendirme`:** Ağırlık aralıklarına göre Pop-up Wheel Sorter ve tahliye konveyörlerinin sürülmesi.
* **`Data_Global` (DB):** Adım bayrakları (`Tartı Dolu`, `Adım tartılıyor`, `Adim Yönlendirme`) ve kayıtlı ağırlık verileri.

## I/O Adres Tablosu

| Adres | Sembol | Tip | Açıklama |
| :--- | :--- | :--- | :--- |
| `%I0.0` | Ölçekli Giriş | Bool (NC) | Tartı bandı giriş sensörü |
| `%I0.4` | Soldaki Çıkışta | Bool (NC) | Sol tahliye hattı çıkış sensörü |
| `%I0.6` | Çıkış Tarafında | Bool (NC) | Ön/İleri tahliye hattı çıkış sensörü |
| `%I1.0` | Sağdaki Çıkışta | Bool (NC) | Sağ tahliye hattı çıkış sensörü |
| `%I1.3` | Stop | Bool (NC) | Sistem durdurma butonu |
| `%ID30` | Ağırlık | Real | Tartı konveyörü analog ağırlık verisi |
| `%Q0.0` | Giriş Konveyör | Bool | Besleme konveyörü motoru |
| `%Q0.1` | Ağırlık Konveyörü + | Bool | Tartı konveyörü motoru |
| `%Q0.2` | Sola Gönderme | Bool | Yönlendirici tekerlekleri sola çevirme |
| `%Q0.3` | Sol Konveyör | Bool | Sol tahliye bandı |
| `%Q0.4` | Sağa Gönderme | Bool | Yönlendirici tekerlekleri sağa çevirme |
| `%Q0.5` | Sağ Konveyör | Bool | Sağ tahliye bandı |
| `%Q0.6` | İleri Gönderme | Bool | Yönlendirici ana sürüş motoru |
| `%Q0.7` | Ön Konveyör | Bool | İleri tahliye bandı |

## Kurulum ve Çalıştırma
1. `plc-project/` klasöründeki `.zap` arşiv dosyasını TIA Portal'da **Project > Retrieve...** ile açın.
2. Projeyi derleyip **S7-PLCSIM** üzerine yükleyin ve PLC'yi **RUN** moduna alın.
3. Factory I/O sahnesini açıp `File > Drivers` bölümünden **Siemens S7-PLCSIM** bağlantısını kurun.
4. Simülasyonu başlatıp kontrol panosundaki **Start** butonuna basın.
5. ---
*Not: Projenin algoritma geliştirme, sensör mantığı doğrulama ve hata ayıklama (debugging) aşamalarında yapay zeka araçlarından destek alınmıştır.*
