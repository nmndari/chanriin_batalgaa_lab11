# Лаборатори №11: Mutation testing — PIT-ээр тестийн чанараа хэмжих

- **Оюутны нэр:** Б. Намуундарь
- **Оюутны код:** B232270037

## Орчин

JUnit 5.10.2, JaCoCo 0.8.12 (`pom.xml`-д заасан).

`java -version`:

```
openjdk version "17.0.17" 2025-10-21
OpenJDK Runtime Environment Homebrew (build 17.0.17+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.17+0, mixed mode, sharing)
```

`mvn -version`:

```
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: /opt/homebrew/Cellar/maven/3.9.12/libexec
Java version: 17.0.17, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.17/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "15.6", arch: "aarch64", family: "mac"
```
## Алхам 1: Starter төсөл ба хоёр хэмжилт

### JaCoCo анхны хэмжилт
- Line coverage: 25/25 (100%)
- Branch coverage: 38/41 (~92%)

![JaCoCo анхны тайлан](screenshots/alhamA.png)

### PIT анхны хэмжилт
- `>> Generated 63 mutations Killed 17 (27%)`
- Бүтэн гаралт: [results/pit-start.txt](results/pit-start.txt)

JaCoCo-д Line Coverage 100% боловч PIT 63 мутантаас 17-г л устгасан (27%). Өөрөөр хэлбэл бүх мөрийг ажиллуулсан ч олон өөрчлөгдсөн хувилбарыг одоогийн тестүүд илрүүлэхгүй өнгөрүүлжээ. Мөн 41 салааны 3 нь шалгагдаагүй тул line coverage дангаараа тестүүдийн чанарыг бүрэн илэрхийлэхгүй.
