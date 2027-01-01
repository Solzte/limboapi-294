# TuselCraft LimboAPI #294

Velocity 4.4.2 ve Geyser 2.13.0 ile Minecraft 26.3 ve 26.4 giriş paketleri için özel derleme.

Temel kaynak: https://github.com/primeXbunny/LimboAPI/commit/4fc13a4837bcb32ca84c80fba4aea43b14ec1803

Düzeltme: https://github.com/Elytrium/LimboAPI/pull/294

Orijinal yama fix294.patch dosyasında. Uygulanan sürümde iki fazla noktalı virgül kaldırıldı ve FastPrepare importu dağıtım JAR'ındaki paket adına uyarlandı. Değiştirilen sınıf plugin/src/main/java/net/elytrium/limboapi/server/LimboImpl.java dosyasında.

limboapi-294.jar, 1.2.0-veloflame.1 dağıtımında yalnızca LimboImpl.class yeniden derlenerek oluşturuldu. Java 25 kullanıldı. Bu dosya canlı proxydeki JAR ile eşleşiyor. SHA256SUMS içindeki LimboImpl.java kaydı yukarıdaki kaynak dosyaya aittir.

Lisans: GNU AGPL v3 veya sonrası. Üst projenin LICENSE ve README.md dosyaları korunmuştur.
