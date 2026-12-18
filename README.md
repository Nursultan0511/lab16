# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Урсгал

1. **Тест дизайн** — `test-design.md`-д EP/BVA хүснэгт бөглөх
2. **Репо + CI** — branch protection, гурван хаалгатай `mvn -B verify`
3. **PR #1** — спецификациас тестүүд бичих → улаан → алдаа баримтжуулж засах → ногоон
4. **PR #2** — PIT mutation score хэмжиж сайжруулах
5. **Review** — `review-checklist.md`-ээр

## Командууд

```bash
mvn verify                                     # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html (test-compile-гүй бол «No mutations found»)
```

Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## PR #1 — илэрсэн алдаанууд

Улаан тестийн эхний ажиллуулалтын үр дүн `results/mvn-test-red.txt`-д хадгалагдсан. 23 тестээс 4 параметр мөр унасан; эдгээр нь доорх 3 өөр кодын алдааг илрүүлэв.

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл |
|---------|---------|---------------------|---------------------------------------------|-------|
| 1 | `TicketPricing.java:36` — `age <= 6` | 6 наснаас хүүхдийн 5000₮ үнэ эхэлнэ; үнэгүй нас 0–5 | `basePriceAtBoundaries[3]`: `expected: <5000> but was: <0>` | Зааг утга |
| 2 | `TicketPricing.java:42` — `age > 65` | 65–120 нас ахмадын 4000₮ үнэ авна | `basePriceAtBoundaries[7]`: `expected: <4000> but was: <10000>` | Зааг утга |
| 3 | `TicketPricing.java:55` — `price / 20` | Амралтын өдөр суурь үнэд 20% нэмнэ; бүлгийн хөнгөлөлт нэмэгдлийн дараа тооцогдоно | `finalPriceAtBoundaries[2]`: `expected: <12000> but was: <10500>`; `finalPriceAtBoundaries[5]`: `expected: <10200> but was: <8925>` | Тогтмол/тооцоолол |
