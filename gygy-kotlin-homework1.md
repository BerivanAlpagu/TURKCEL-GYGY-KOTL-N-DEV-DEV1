##Encapsulation (Kapsülleme)
***Verileri ve değişkenleri sınıf dışından gelecek hatalı müdahalelere karşı koruma altına almaktır. Değişkenler private yapılarak gizlenir ve bunlara kontrollü erişim (Getter/Setter mantığı) sağlanır.

'''kotlin
class Ogrenci(private var notu: Int) {
    
    // Veriyi koruyarak güncelleme (Setter mantığı)
    fun notuGuncelle(yeniNot: Int) {
        if (yeniNot in 0..100) {
            notu = yeniNot
            println("Not başarıyla güncellendi: $notu")
        } else {
            println("Hata: Geçersiz not değeri!")
        }
    }

    // Veriyi dışarıya sunma (Getter mantığı)
    fun notuOku() = println("Öğrencinin notu: $notu")
}

fun main() {
    val ogrenci = Ogrenci(85)
    ogrenci.notuGuncelle(95)
    ogrenci.notuOku()
    // ogrenci.notu = 150 // HATA! private olduğu için erişilemez.
}



##2. Inheritance (Kalıtım)

***Bir sınıfın özelliklerini (değişkenler) ve yeteneklerini (fonksiyonlar) başka bir sınıfa aktarmasıdır. Kotlin'de sınıflar varsayılan olarak final (miras veremez) olduğu için open anahtar kelimesi kullanılır.

'''kotlin
open class Personel(val isim: String, val maas: Double) {
    fun calis() = println("$isim çalışmaya başladı.")
}

// Mühendis sınıfı Personel sınıfından miras alır
class Muhendis(isim: String, maas: Double, val uzmanlik: String) : Personel(isim, maas) {
    fun kodYaz() = println("$isim, $uzmanlik alanında kod yazıyor.")
}

fun main() {
    val yazilimci = Muhendis("Berivan", 50000.0, "Android")
    yazilimci.calis() // Miras alınan fonksiyon
    yazilimci.kodYaz() // Kendi fonksiyonu
}


##3. Polymorphism (Çok Biçimlilik)
***Aynı isimli bir fonksiyonun farklı nesnelerde farklı çıktılar üretmesidir. Nesnenin türüne göre doğru davranışın sergilenmesini sağlar.

'''kotlin
open class Ses {
    open fun cikart() = println("Genel bir ses...")
}

class Gitar : Ses() {
    override fun cikart() = println("Gitar sesi: Akustik tını 🎸")
}

class Piyano : Ses() {
    override fun cikart() = println("Piyano sesi: Klasik tını 🎹")
}

fun main() {
    val enstrumanlar: List<Ses> = listOf(Gitar(), Piyano())
    for (item in enstrumanlar) {
        item.cikart() // Her nesne kendi sesini çıkarır
    }
}



##4. Abstraction (Soyutlama)
***Karmaşık uygulama detaylarını gizleyip sadece gerekli olan işlevleri kullanıcıya sunmaktır. Bu yapı sayesinde alt sınıfların ne yapması gerektiğini belirtiriz ama "nasıl" yapacaklarını onlara bırakırız. Kotlin'de bu işlem abstract sınıflar veya interfaceler ile yapılır.

'''kotlin
abstract class OdemeSistemi {
    // Soyut fonksiyon: Gövdesi yok, alt sınıflar doldurmak zorunda
    abstract fun odemeYap(miktar: Double)
}

class KrediKarti : OdemeSistemi() {
    override fun odemeYap(miktar: Double) {
        println("Kredi kartı ile $miktar TL ödeme alındı.")
    }
}

class Nakit : OdemeSistemi() {
    override fun odemeYap(miktar: Double) {
        println("Nakit olarak $miktar TL ödeme alındı.")
    }
}

fun main() {
    val odeme1: OdemeSistemi = KrediKarti()
    val odeme2: OdemeSistemi = Nakit()

    odeme1.odemeYap(250.0)
    odeme2.odemeYap(100.0)
}



##Override vs Overloading Farkı
***A. Override (Üzerine Yazma)
Üst sınıfta tanımlanmış bir fonksiyonun içeriğini alt sınıfta yeniden yazmaktır.

Şart: Fonksiyon ismi ve parametreleri birebir aynı olmalıdır.

Bağlam: Kalıtım (Inheritance) ve Çok Biçimlilik (Polymorphism) ile doğrudan ilişkilidir.

***B. Overloading (Aşırı Yükleme)
Aynı sınıf içerisinde aynı isimli bir fonksiyonun farklı versiyonlarını oluşturmaktır.

Şart: Fonksiyon ismi aynı kalırken parametre sayısı veya veri tipleri farklı olmalıdır.

'''kotlin
class MatematikIslemi {
    // Overloading: Aynı isim, farklı parametreler
    fun topla(a: Int, b: Int): Int = a + b
    
    fun topla(a: Int, b: Int, c: Int): Int = a + b + c
    
    fun topla(a: Double, b: Double): Double = a + b
}

fun main() {
    val islem = MatematikIslemi()
    println(islem.topla(10, 20))       // 1. versiyon
    println(islem.topla(10, 20, 30))   // 2. versiyon
    println(islem.topla(5.5, 4.5))     // 3. versiyon
}