# Qt GUI Trainings

Qt Widgets ile C++ masaüstü arayüz geliştirme çalışmaları. Mikrodenetleyici kartlarıyla haberleşen arayüzler yazmak için temel oluşturdu.

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt_Widgets-41CD52?style=flat-square&logo=qt&logoColor=white)
![Qt Creator](https://img.shields.io/badge/Qt_Creator-41CD52?style=flat-square&logo=qt&logoColor=white)

## Projeler

| Proje | Ne yapıyor | Öğrenilen |
|---|---|---|
| [`button-counter`](button-counter) | Butona kaç kez basıldığını sayar, ikinci butonla durumu "açıldı / kapandı" olarak değiştirir | `MainWindow`, `.ui` tasarımı, sinyal-slot bağlantısı |
| [`combobox-currency`](combobox-currency) | Açılır listeden Dolar, Euro veya Sterlin seçilir, girilen değer seçilen birimle gösterilir | `QComboBox`, seçime göre etiket güncelleme |
| [`textedit-demo`](textedit-demo) | Metin kutusuna yazılanı okuyup etikete aktarır | `QTextEdit::toPlainText()`, `QLabel::setText()` |

## Çalıştırma

1. Proje klasöründeki `.pro` dosyasını Qt Creator ile açın.
2. Bir kit seçin (örneğin Desktop Qt 5.x MinGW).
3. **Run** ile çalıştırın.
