# 07-modul — Software Errors and Debugging

### Muammoni topish, qayta hosil qilish va aniq xabar berish

| Daraja | Vaqt | Yakuniy natija |
|---|---:|---|
| A2–B2 | 90–110 daqiqa | Professional bug report va yechim tahlili |

## O‘quv maqsadlari

- bug, error va failure tushunchalarini farqlash;
- xatoni qayta hosil qilish qadamlarini yozish;
- expected va actual result’ni aniq ajratish;
- debugging jarayonini ketma-ket tushuntirish.

## Warm-up

1. Ilovada xato topganingizda nima qilasiz?
2. “It does not work” nega yomon bug report?
3. Screenshot yetarlimi?
4. Har bir xatoni darhol tuzatish kerakmi?

## Technical vocabulary

| Termin | Sodda ta’rif | Misol |
|---|---|---|
| bug | a defect in software | A bug prevents the form from saving. |
| reproduce | make the problem happen again | The tester reproduced the issue on Android. |
| expected result | what should happen | The expected result is a confirmation message. |
| actual result | what really happens | The actual result is a blank screen. |
| severity | how much damage a bug causes | Data loss gives the bug high severity. |
| log | recorded technical events | The developer checked the server log. |
| root cause | the underlying reason for a problem | An invalid query was the root cause. |
| regression test | checking that a fix breaks nothing else | A regression test protected the login flow. |

## Reading

Users report that a payment button sometimes creates two orders. The first report only says “payment is broken,” so the developer cannot reproduce the issue. A tester records the browser version, exact steps, expected result and actual result. Server logs show that a slow response allows a second click. The team disables the button after the first click, adds a regression test and monitors the next release. A precise report turns a vague complaint into an actionable fix.

## Comprehension

1. Why is the first report unhelpful?
2. Which details does the tester add?
3. What is the root cause?
4. How does the team prevent the problem from returning?

## Language focus — precise reporting

Use objective statements:

- **When** the user clicks twice, two orders are created.
- **If** the response is slow, the button remains active.
- The issue occurs **consistently / occasionally / only on** ...
- The problem was reproduced **using** ...

## Darajali topshiriqlar

### Beginner — A2

Berilgan xato uchun steps, expected result va actual result yozing.

### Intermediate — B1

100–140 so‘zli bug report yarating: environment, steps, result, severity va evidence.

### Advanced — B2

180–220 so‘zda muammoni tahlil qiling: hypothesis, log evidence, root cause, fix va regression test.

## Wiki writing

**Write a complete bug report for a real or imagined software problem.**

Subyektiv “bad” yoki “broken” so‘zlari o‘rniga kuzatiladigan natijani yozing.

## Peer-review

- Xatoni qayta hosil qilish mumkinmi?
- Expected va actual result farqi aniqmi?
- Severity asoslanganmi?
- Fix va test bir-biriga mosmi?

## Self-assessment

- [ ] Men professional bug report qismlarini bilaman.
- [ ] Men kuzatilgan faktni taxmindan ajratdim.
- [ ] Men aniq ketma-ket qadamlar yozdim.
- [ ] Men regression test taklif qildim.

---

[← 6-modul](Module-6-Mobile-Software-Development) · [Barcha modullar](Lessons) · [8-modul →](Module-8-Software-Security)
