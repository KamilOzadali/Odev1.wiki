Doküman(belge) Veritabanı nedir ?

Belge Veritabanı'da NoSQL yani ilişkisel olmayan veritabanı türüdür.

Belge yönelimli bilgileri depolamak, almak ve yönetmek için tasarlanmış belge odaklı bir veritabanı veya belge deposu, bilgisayar programı olarak da bilinir.

Belge odaklı veritabanları, NoSQL veritabanlarının ana kategorilerinden biridir ve NoSQL teriminin kullanımıyla "belge odaklı veritabanı" teriminin popülaritesi artmıştır. XML veritabanları, birlikte çalışmak için optimize edilmiş belge odaklı veritabanlarının bir alt sınıfıdır. Grafik veritabanları benzerdir, ancak hızlı geçiş için belgeleri bağlamalarına olanak tanıyan başka bir ilişki katmanı ekler.

Belge veritabanları, geleneksel ilişkisel veritabanı (RDB) ile güçlü bir çelişki oluşturuyor.İlişkisel veritabanları genellikle verileri programcı tarafından tanımlanan ayrı tablolarda depolar ve tek bir nesne birkaç tabloya yayılabilir. Belge veritabanları, belirli bir nesneye ilişkin tüm bilgileri veritabanındaki tek bir örnekte depolar ve depolanan her nesne birbirinden farklı olabilir. Bu, verileri veritabanına yüklerken nesne-ilişkisel eşleştirme ihtiyacını ortadan kaldırır.

Belge odaklı bir veritabanının ana kavramı, bir belge kavramıdır. Her belgeye yönelik veritabanı uygulaması bu tanımın ayrıntılarında farklılık gösterse de, genel olarak, belgelerin tümü, bazı standart formatlarda veya kodlamalarda verileri (veya bilgileri) kapsüllediğini ve kodladığını varsayar. Kullanımdaki kodlamalar arasında XML, YAML, JSON ve BSON gibi ikili formlar bulunur.

Belge odaklı bir veritabanının belgeler için desteklediği temel işlemler diğer veritabanlarına benzer terimlerde olsa da , çoğu uygulayıcı bunları aşağıdaki gibi tanıyacaktır:

•Ekleme

•Okuma 

•Güncelleme 

•Silme

Anahtarlar
Belgeler, bu belgeyi temsil eden benzersiz bir anahtar aracılığıyla veritabanında adreslenir. Bu anahtar, basit bir tanımlayıcı (veya ID), tipik olarak bir dize, URI veya patchdir. Anahtar, belgeyi veritabanından almak için kullanılabilir. Tipik olarak veritabanı, belge alımını hızlandırmak için anahtarda bir dizin tutar ve bazı durumlarda belgeyi oluşturmak veya veritabanına eklemek için anahtar gerekir.

Erişim
Belge yönelimli bir veritabanının diğer bir tanımlayıcı özelliğide, bir belgeyi almak için kullanılabilen basit anahtardan belgeye aramanın ötesinde, veritabanının, kullanıcının içeriğe (veya içeriğe dayalı olarak belgeleri almasını sağlayan bir API veya sorgu dili) sunmasıdır.

Düzenleme
Belge veritabanları genellikle bir belgenin içeriğini (veya diğer meta verileri), belgenin tümünü ya da bir belgeyi tek tek düzenlemesine olanak sağlar.
Metadata, meta veri ya da üst veri, bir kaynağın ya da verinin öğelerini tanımlayan bilgilerdir. Kısaca veri hakkında bilgi olarak özetlenebilir

Organizasyon
Doküman veritabanı uygulamaları, dokümanları düzenlemek için çeşitli yollar sunar.

•Koleksiyonlar: Uygulamaya bağlı olarak, bir belgenin tek bir koleksiyonda yaşaması için zorlanabileceği veya birden fazla koleksiyonda yaşamasına izin verilebilecek belge grupları

• Etiketler ve görünmeyen meta veriler: Belge içeriğinin dışındaki ek veriler

• Dizin hiyerarşileri: Genellikle patch'e veya URI'ye dayalı olarak ağaç benzeri bir yapıda düzenlenmiş belge grupları

![](https://www.google.com.tr/url?sa=i&url=https%3A%2F%2Flennilobel.wordpress.com%2F2015%2F06%2F01%2Frelational-databases-vs-nosql-document-databases%2F&psig=AOvVaw3L-Ge_j42QE3iTJyzkP7Po&ust=1601541204168000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCLDu6oe8kOwCFQAAAAAdAAAAABAu)

KAYNAKÇA;

https://en.wikipedia.org/wiki/Document-oriented_database

https://aws.amazon.com/tr/nosql/document/