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

## Хэсэг A: Амьд мутантуудыг ангилах

PIT тайланд 63 мутантаас 17 нь `KILLED`, 46 нь `SURVIVED` болсон. Доорх хүснэгтэд амьд үлдсэн 46 мутантыг source line-аар нэгтгэж, нэг мөрөнд давтагдсан төрлийг тоогоор тэмдэглэв.

| Мөр | Мутаци (PIT-ийн тайлбар) | Ангилал | Арга хэмжээ |
|---:|---|---|---|
| 20 | `changed conditional boundary` ×2 | Тест дутуу | 0 ба 100 онооны хүчинтэй заагийг яг утгаар нь шалгана. |
| 23 | `replaced return value with ""` ×1; `changed conditional boundary` ×1; `removed conditional - replaced comparison check with true` ×1; `removed conditional - replaced comparison check with false` ×1 | Тест дутуу | 90.0 дээр A, 89.99 дээр B гэж шалгана. |
| 24 | `replaced return value with ""` ×1; `changed conditional boundary` ×1; `removed conditional - replaced comparison check with true` ×1; `removed conditional - replaced comparison check with false` ×1 | Тест дутуу | 80.0 дээр B, 79.99 дээр C гэж шалгана. |
| 25 | `replaced return value with ""` ×1; `changed conditional boundary` ×1; `removed conditional - replaced comparison check with true` ×1; `removed conditional - replaced comparison check with false` ×1 | Тест дутуу | 70.0 дээр C, 69.99 дээр D гэж шалгана. |
| 26 | `replaced return value with ""` ×1; `changed conditional boundary` ×1; `removed conditional - replaced comparison check with true` ×1; `removed conditional - replaced comparison check with false` ×1 | Тест дутуу | 60.0 дээр D, 59.99 дээр F гэж шалгана. |
| 27 | `replaced return value with ""` ×1 | Тест дутуу | F үнэлгээний гаралтыг яг шалгана. |
| 36 | `Changed switch default to be first case` ×1 | Тест дутуу | F үнэлгээний GPA-г яг 0 гэж assert хийнэ. |
| 38 | `Replaced double addition with subtraction` ×1 | Тест дутуу | B үнэлгээтэй онооны GPA-г яг утгаар нь шалгана. |
| 40 | `Replaced double addition with subtraction` ×1 | Тест дутуу | D үнэлгээтэй онооны GPA-г яг утгаар нь шалгана. |
| 44 | `replaced double return with 0.0d` ×1 | Тест дутуу | Холимог дүнгийн GPA-г яг утгаар нь assert хийнэ. |
| 48 | `changed conditional boundary` ×2; `removed conditional - replaced comparison check with true` ×1 | Тест дутуу | GPA-ийн 0 ба 4 зааг, сөрөг GPA, сөрөг кредитийг шалгана. |
| 51 | `removed conditional - replaced equality check with false` ×1; `removed conditional - replaced equality check with true` ×1 | Тест дутуу | Сахилгын зөрчилтэй үед тэтгэлэг яг 0 гэдгийг assert хийнэ. |
| 52 | `replaced int return with 0` ×1; `changed conditional boundary` ×2; `removed conditional - replaced comparison check with true` ×2; `removed conditional - replaced comparison check with false` ×2 | Тест дутуу | GPA 3.8, кредит 15-ын зааг болон тус бүрийн доод утгыг шалгаж, 100/70 зэрэглэлийг яг assert хийнэ. |
| 53 | `replaced int return with 0` ×1; `changed conditional boundary` ×2; `removed conditional - replaced comparison check with true` ×2; `removed conditional - replaced comparison check with false` ×2 | Тест дутуу | GPA 3.4, кредит 12-ын зааг болон тус бүрийн доод утгыг шалгаж, 70/50 зэрэглэлийг яг assert хийнэ. |
| 54 | `replaced int return with 0` ×1; `changed conditional boundary` ×1; `removed conditional - replaced comparison check with true` ×1; `removed conditional - replaced comparison check with false` ×1 | Тест дутуу | GPA 3.0 ба түүнээс бага утгын үр дүнг яг assert хийнэ. |

**Тест дутуу:** эдгээр мутаци хүчинтэй оролтын гаралт эсвэл заагийн шийдвэрийг өөрчилдөг тул яг утгын assertion болон заагийн тест дутуу байна. **Equivalent:** equivalent гэж ангилсан мутант алга; дээрх мутант бүр тохирох оролт дээр гаралтыг өөрчилнө.

## Хэсэг B: Тестүүдээ хүчтэй болгох

### B1 — Assertion-уудыг хүчтэй болгох

`assertNotNull` болон мужийн `assertTrue` шалгалтуудыг letter grade, GPA, тэтгэлгийн яг хүлээгдсэн үр дүнг шалгадаг `assertEquals` болгосон. Заагийн шинэ оролтуудыг энэ шатанд нэмээгүй.

- Үр дүн: `>> Generated 63 mutations Killed 45 (71%)`
- Бүтэн гаралт: [results/pit-B1.txt](results/pit-B1.txt)

Анхны хэмжилтийн 17 мутантын оронд B1-д 45 мутант устсан. Яг утгын assertion-ууд буцаах утга болон тооцооны өөрчлөлтийг илрүүлж эхэлсэн ч заагийн мутантуудад B2-ийн тестүүд шаардлагатай хэвээр байна.

### B2 — Зааг утгын тестүүд

Letter grade-ийн босгууд, scholarship-ийн босго ба хүчинтэй оролтын хязгаар, GPA switch-ийн A–F бүх оноонд яг утгын тест нэмсэн.

- Үр дүн: `>> Generated 63 mutations Killed 63 (100%)`
- Бүтэн гаралт: [results/pit-B2.txt](results/pit-B2.txt)

![B2-ийн дараах PIT тайлан](screenshots/pit-test-b2.png)

B1-ийн 45/63 (71%)-аас B2-ийн 63/63 (100%) болсон. Эдгээр зааг болон бүх grade-ийн тестүүд өмнө нь амьд үлдсэн мутантуудыг бүгдийг илрүүлсэн.

## Хэсэг C: Гараар нэг мутант — PIT-гүйгээр

### Зан төлөв өөрчилдөг мутант

`scholarship()` дахь `gpa >= 3.8` нөхцөлийг түр `gpa > 3.8` болгож, `mvn test` ажиллуулаад дараа нь `git restore src/main`-аар буцаасан. `ScholarshipCalculatorTest.scholarship_returnsExpectedAmountAtBoundaries` тест `ScholarshipCalculatorTest.java:97` мөрөнд унаж, `expected: <100> but was: <70>` гэж гарсан. Бүтэн гаралт: [results/mvn-test-manual-mutant.txt](results/mvn-test-manual-mutant.txt).

### Equivalent мутант

Equivalent жишээ болгон нөхцөлд `&& true` нэмэв: `if (gpa >= 3.8 && credits >= 15 && true) return 100;`. `&& true` нь логик үр дүнг өөрчилдөггүй учраас ямар ч оролтод тестүүд ижил үр дүн харах бөгөөд equivalent жишээний ажиллуулсан гаралт [results/mvn-test-equivalent.txt](results/mvn-test-equivalent.txt)-д байна.

## Дүгнэлт

Line Coverage 100% гэдэг нь source-ийн мөр бүр ажилласныг харуулдаг ч тест зөв үр дүнг шалгасныг батлахгүй. Эхний JaCoCo тайланд 41 салааны 3 нь шалгагдаагүй үлдсэн. PIT нь кодын зан үйлийг өөрчилсөн хувилбаруудын хэдийг тестүүд унагаж байгааг хэмждэг бөгөөд эхний Mutation Coverage 17/63 буюу 27% байв. B1-д яг үр дүнг шалгах assertion нэмэхэд 45 мутант устаж, score 71% болсон. B2-д босго болон хязгаарын утгуудыг шалгахад 63/63 мутант устаж, Test Strength 100% болсон. AI-аар тест бичүүлэхэд бүх мөрийг ажиллуулсан ч `assertNotNull` эсвэл өргөн мужийн шалгалт зэрэг сул assertion үлдэж болдог тул coverage дангаараа тестийн чанарыг батлахгүй. Mutation score нь зан төлөвийг өөрчилсөн хувилбаруудыг тест илрүүлж байгаа эсэхийг шалгаж, ийм сул тестийг ил гаргадаг. Гар мутацид `>= 3.8`-ыг `> 3.8` болгоход тэтгэлэг 100-аас 70 болж тест унасан бол `&& true` эквивалент өөрчлөлт зан төлөвийг өөрчлөлгүй тестийг амжилттай өнгөрүүлсэн.
