# 08-modul — Software Security

### Tahdid, zaiflik va himoya choralarini tushuntirish

| Daraja | Vaqt | Yakuniy natija |
|---|---:|---|
| A2–B2 | 90–110 daqiqa | Amaliy security guideline va risk tahlili |

## O‘quv maqsadlari

- threat, vulnerability va risk tushunchalarini farqlash;
- xavfsizlik hodisasini sabab–oqibat bilan tushuntirish;
- foydalanuvchiga aniq himoya tavsiyasi berish;
- riskni ehtimol va ta’sir bo‘yicha baholash.

## Warm-up

1. Kuchli parolning o‘zi yetarlimi?
2. Nega dastur faqat kerakli ma’lumotni yig‘ishi kerak?
3. Phishing xabarini qanday aniqlaysiz?
4. Xavfsizlik kimning mas’uliyati?

## Technical vocabulary

| Termin | Sodda ta’rif | Misol |
|---|---|---|
| threat | something that may cause harm | Phishing is a common threat. |
| vulnerability | a weakness that can be exploited | The old library contained a vulnerability. |
| risk | likelihood and impact of harm | The team evaluated the security risk. |
| authentication | verifying identity | Multi-factor authentication protects accounts. |
| authorization | deciding what a user may access | Authorization blocks access to admin pages. |
| encryption | protecting data by encoding it | Encryption protects data in transit. |
| patch | an update fixing a problem | The administrator installed the security patch. |
| phishing | a message designed to steal information | The phishing email copied the university logo. |

## Reading

A small learning platform stores passwords without strong protection and uses an outdated library. An attacker sends a phishing link to students and gains access to one account. Because authorization rules are weak, the account can view records belonging to other users. The team resets passwords, patches the library, enables multi-factor authentication and corrects access rules. It also informs affected users. The incident shows that security requires several layers, not a single feature.

## Comprehension

1. Which vulnerability exists before the attack?
2. How does the attacker obtain an account?
3. Why can one account see other records?
4. Which four actions does the team take?

## Language focus — advice and obligation

- Users **should** verify suspicious links.
- Developers **must** protect stored passwords.
- The system **must not** expose private records.
- Teams **need to** install security patches promptly.

## Darajali topshiriqlar

### Beginner — A2

Talabalar uchun beshta qisqa xavfsizlik qoidasini yozing va ikki termin ishlating.

### Intermediate — B1

100–140 so‘zda threat, vulnerability, impact va control ko‘rsatilgan risk tavsifi yozing.

### Advanced — B2

180–220 so‘zda voqeaga javob rejasini yozing: detection, containment, recovery, communication va prevention.

## Wiki writing

**How should a university protect an online learning platform?**

Kamida 6 ta modul termini, uchta aniq control va foydalanuvchi uchun tavsiya kiriting.

## Peer-review

- Threat va vulnerability farqlanganmi?
- Tavsiya amaliy va aniqmi?
- Privacy hisobga olinganmi?
- Riskning ta’siri tushuntirilganmi?

## Self-assessment

- [ ] Men threat, vulnerability va riskni farqlay olaman.
- [ ] Men authentication va authorization farqini bilaman.
- [ ] Men himoya choralarini ustuvorlashtirdim.
- [ ] Men foydalanuvchiga tushunarli tavsiya yozdim.

---

[← 7-modul](Module-7-Software-Error-and-Debugging) · [Barcha modullar](Lessons) · [9-modul →](Module-9-Project-Management-Tools)
