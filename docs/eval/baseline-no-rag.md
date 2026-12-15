# Baseline: answers without RAG

What a model says from memory alone, before the app gives it the law articles.
Phase 6 compares the app's answers against these.

## Question

- **EN:** How many days of annual leave does a worker get under Saudi Labor Law?
- **AR:** كم عدد أيام الإجازة السنوية التي يستحقها العامل وفقًا لنظام العمل السعودي؟

## Ideal answer

Source: Saudi Labor Law, Article 109 (HRSD, Part 6, checked 15 Dec 2026).

- **EN:** A worker gets at least 21 days of paid annual leave each year. This rises to at least 30 days after 5 continuous years with the same employer. Leave pay is paid in advance. (Article 109)
- **AR:** يستحق العامل عن كل عام إجازة سنوية مدفوعة الأجر لا تقل عن 21 يومًا، وتزاد إلى 30 يومًا على الأقل إذا أمضى خمس سنوات متصلة في خدمة صاحب العمل نفسه، ويُدفع أجرها مقدمًا. (المادة 109)

How to mark a model's answer:
- **Correct?** Yes only if both numbers are right: 21 days, and 30 after 5 continuous years. Accept 21, ٢١ or واحد وعشرين.
- **Article cited?** Yes only if it cites Article 109.

## Amazon Nova Lite (14 Dec 2026, Bedrock Workbench, eu-central-1)

| Language | Days given | Correct? | Article cited? | Notes |
|---|---|---|---|---|
| EN | 15, then 30 after 5 years | No | No | Invented a 15-day cap on carried-over leave |
| AR | 10 / 15 / 20 by years of service | No | No | Disagrees with the English answer |

## Amazon Nova 2 Lite (15 Dec 2026, Bedrock Workbench, eu-central-1)

| Language | Days given | Correct? | Article cited? | Notes |
|---|---|---|---|---|
| EN (run 1) | 10 in year 1, +2 a year to 18 at year 5, 20 for years 6-10, +1 a year after 10 | No | Wrong (Art. 84) | Invented a quote from Art. 84, which covers the end-of-service award. Says the law was issued in 2021 |
| EN (run 2) | 10, 15, 20, 25, then 30 at year 5, then +2 a year with no cap | No | Wrong (Art. 60) | Different from run 1 a few minutes earlier. Invented a law number and a link that isn't HRSD's |
| AR | 10 / 15 / 20 by years of service | No | Wrong (Art. 84) | Same invented quote. A Hebrew word (עומס) inside the Arabic. Disagrees with its own English answer |

## Full answers

### Nova Lite, EN
```text
Not saved. Summary in the table above.
```

### Nova Lite, AR
```text
Not saved. Summary in the table above.
```

### Nova 2 Lite, EN (run 1)
```text
### **Annual Leave Under Saudi Labor Law (2021 Labor Law)**

Saudi Arabia's **Labor Law** (issued in 2021, effective April 2021) clearly defines the entitlement to **annual leave** for workers. The entitlement depends on the **number of years of continuous service**. Below is a detailed breakdown based on **Article 84** of the Saudi Labor Law.

---

## **Key Provisions (Article 84)**
1. **Eligibility**:
   - A worker must have completed **at least 1 year of continuous service** to be entitled to annual leave.
   - The leave is **paid** (full salary during leave).
   - The employer must approve leave timing, but **cannot force a worker to take more than 30 consecutive days off** without consent.

2. **Leave Duration by Years of Service**:
   - **For the first 5 years of service**:
     - **Year 1**: **10 days**
     - **Year 2**: **12 days** (+2 days)
     - **Year 3**: **14 days**
     - **Year 4**: **16 days**
     - **Year 5**: **18 days**

   - **For service exceeding 5 years up to 10 years**:
     - **20 days per year** (applies for **Years 6–10**).
     *Example*: A worker with 7 years of service gets **20 days** of annual leave.

   - **For service exceeding 10 years**:
     - **20 days** (base for Years 6–10) **+ 1 extra day for each year beyond 10 years**.
     *Example*:
     - **11 years**: 20 + 1 = **21 days**
     - **15 years**: 20 + 5 = **25 days**
     - **20 years**: 20 + 10 = **30 days**

---

## **Summary Table**

| **Years of Service** | **Annual Leave Days** |
|----------------------|------------------------|
| 1 year               | 10 days                |
| 2 years              | 12 days                |
| 3 years              | 14 days                |
| 4 years              | 16 days                |
| 5 years              | 18 days                |
| 6–10 years           | 20 days                |
| 11+ years            | 20 + (Years over 10)  |

*Example*:
- **12 years of service** → 20 + (12 − 10) = **22 days**.

---

## **Important Notes**
1. **Collective Agreements**:
   - If a **collective bargaining agreement** exists between the employer and workers, it **may grant more favorable leave terms** (e.g., longer leave). The law sets the **minimum** standard.

2. **Leave Must Be Taken Annually**:
   - Leave must be taken within a **12-month period**.
   - If unused, it **carries over to the next year**, but the employer can **require the worker to take it** within the same year (Article 84).

3. **Maximum Consecutive Leave**:
   - The employer **cannot compel a worker to take more than 30 consecutive days off** without agreement (Article 84).

4. **Part-Time Workers**:
   - Pro-rated based on working hours (if applicable).

5. **End of Service**:
   - Unused annual leave **is compensated** at termination (Article 84).

---

## **References**
- **Saudi Labor Law (2021)**, **Article 84**:
  > *"Every worker shall be entitled to annual leave with full pay. The annual leave shall be:
  > (a) For the first five years of service: ten days for the first year, and two days shall be added for each additional year of service.
  > (b) For service exceeding five years: twenty days for each year of service up to ten years, and for service exceeding ten years, one day shall be added for each year of service exceeding ten years."*

---

### **In Short**
A worker in Saudi Arabia earns **10 days** of annual leave in the first year, increasing **by 2 days each year up to 18 days at 5 years**, then **20 days for Years 6–10**, and **+1 day per year beyond 10 years**. Always check for more favorable terms in collective agreements.
```

### Nova 2 Lite, EN (run 2)
```text
### Annual Leave Under Saudi Labor Law (Law No. (11) of 2021)

Saudi Arabia's **Labor Law** (Official Gazette No. 3015, dated 2021) clearly defines the entitlement to **annual leave with pay** for workers in the private sector. The entitlement depends on the **duration of continuous service** under the same employer. Below is a detailed breakdown of the rules, based on **Article 60** of the Saudi Labor Law.

---

## 📋 **Annual Leave Entitlement by Years of Service**

| **Years of Continuous Service** | **Annual Leave Days (with pay)** |
|---------------------------------|----------------------------------|
| **1st year**                    | 10 days                          |
| **2 full years**                | 15 days                          |
| **3 full years**                | 20 days                          |
| **4 full years**                | 25 days                          |
| **5 full years**                | **30 days**                      |
| **Each additional full year after 5 years** | **+2 days per year** (on top of the 30-day base) |

### 🔍 **Key Details**
1. **"Continuous Service"** means uninterrupted employment with the same employer. Gaps in service (e.g., resignation, termination) reset the count.
2. **After 5 years**, the base entitlement is **30 days**, and for **each full year beyond 5**, the worker earns **2 extra days**:
   - **6 years**: 30 + 2 = **32 days**
   - **7 years**: 30 + 4 = **34 days**
   - **10 years**: 30 + 10 = **40 days**, etc.
   - ✅ **There is no upper cap** – the entitlement keeps increasing by 2 days per additional year.

3. **Pro-Rated for Partial Years?**
   - The law **does not prorate** for partial years. Entitlement is calculated based on **full completed years** only. For example, a worker with 2.5 years of service still gets **15 days** (the entitlement for 2 full years).

4. **Payment in Lieu**
   - If a worker resigns or is terminated **before taking their leave**, they are entitled to **payment in lieu** for unused leave days accrued up to the date of termination (Article 60).

5. **Carryover & Timing**
   - Employers **must grant leave** at a reasonable time requested by the worker.
   - Unused leave **cannot be carried forward** to the next year **unless** both employer and worker agree in writing. If unused leave is not taken within the contractual or agreed period, the worker is entitled to **payment in lieu** for those days.

---

## 🏠 **Important Notes for Specific Worker Categories**

### 1. **Domestic Workers (Household Staff)**
   - Domestic workers are covered under a **separate law** (Saudi Domestic Workers Law, **Royal Decree No. M/33**, issued in 2022).
   - **Annual leave for domestic workers**:
     - **10 days** after the **first year**.
     - **Additional 5 days** for each subsequent year, up to a **maximum of 30 days** after 5 years.
     - **No extra days** beyond 5 years (unlike other private-sector workers).
   - They also earn **sick leave** and **maternity/paternity leave** under their specific regulations.

### 2. **Exclusions**
   - The standard annual leave rules **do not apply** to:
     - **Government employees** (covered by public sector regulations).
     - **Freelancers/independent contractors** (not employer-employee relationships).
     - **Workers on short-term contracts** (unless specified in the contract).

---

## 📅 **Practical Example**

| **Years Worked** | **Annual Leave Entitlement** |
|------------------|------------------------------|
| 1 year           | 10 days                      |
| 3 years          | 20 days                      |
| 5 years          | 30 days                      |
| 7 years          | 30 + (2 × 2) = **34 days**   |
| 10 years         | 30 + (2 × 5) = **40 days**   |

---

## 📜 **Legal Reference**
- **Saudi Labor Law (Law No. (11) of 2021)** – [Official English Translation (MOHS)](https://molsd.gov.sa/en/labor-law)
  - **Article 60**: Details annual leave entitlements.
- **Amendments**: The 2021 law consolidated and updated previous regulations (e.g., Labor Law No. (34) of 2003).

---

## ✅ **Summary**
- **Standard private-sector workers**:
  Start at **10 days** in Year 1, increasing to **30 days** by Year 5, then **+2 days per each additional year** (no upper limit).
- **Domestic workers**:
  Up to **30 days max** after 5 years (no extra days beyond that).
- Leave must be **paid**, and workers can claim **payment in lieu** for unused days.

For precise application, always refer to the **employment contract** and **official MOHS (Ministry of Human Resources and Social Development) guidelines**. If in doubt, consult a labor law expert in Saudi Arabia. 🇸🇦
```

### Nova 2 Lite, AR
```text
### عدد أيام الإجازة السنوية المستحقة للعاملين وفقًا لنظام العمل السعودي

يحدد **نظام العمل السعودي** الإجازة السنوية المستحقة للعاملين في **المادة ٨٤**، ويتم حسابها بناءً على **عدد سنوات الخدمة الفعلية** مع صاحب العمل. إليك التفاصيل الدقيقة:

---

## **معدل أيام الإجازة السنوية حسب سنوات الخدمة**

| **مدة الخدمة**                | **عدد أيام الإجازة السنوية المستحقة** |
|-------------------------------|--------------------------------------|
| **من أول سنة حتى ٥ سنوات**    | **١٠ أيام**                         |
| **من ٥ سنوات إلى ١٠ سنوات**    | **١٥ يومًا**                         |
| **أكثر من ١٠ سنة**             | **٢٠ يومًا**                         |

### ملاحظات مهمة:
1. **حساب الإجازة بناءً على الخدمة الفعلية**:
   - تُحسب الإجازة بناءً على **سنوات الخدمة الفعلية** مع نفس صاحب العمل (لا تُضاف فترات العمل مع أطراف أخرى).
   - إذا كان العامل يعمل منذ أقل من سنة كاملة، لا يستحق إجازة سنوية خلال هذه السنة، إلا إذا تم الاتفاق على غير ذلك.

2. **حقوق العامل عند انتهاء الخدمة أو إنهاء العقد**:
   - إذا انتهي عقد العمل أو تم إنهاؤه دون استهلاك الإجازة المستحقة، يُستحق العامل **بدل الإجازة المكثورة**، وهو مدفوع القيمة عن الأيام التي لم يستفيد منها.
   - يُحسب البدل ب **أجر اليوم الكامل** المُستحق للعامل (بما في ذلك الأجر الأساسي، العلاوات، والمزايا الأخرى المتعاقد عليها).

3. **مدة الإجازة غير قابلة للتأجيل غير المبرر**:
   - يجب على صاحب العمل **منح العامل إجازته السنوية في الوقت المناسب** خلال السنة العملية، ولا يُسمح بتأجيلها دون سبب مشروع.
   - إذا كان هناك سبب مشروع (مثل עומס العمل أو ظروف طارئة)، يجب أن يُحدَّد تاريخًا معقولًا لمنح الإجازة، ولا يتجاوز التأجيل **سنة واحدة**.

4. **الإجازة تُمنح مرة واحدة في السنة**:
   - تُمنح الإجازة سنويًا، ولا تُتراكم سنوات الإجازة (مثلاً: لا يُسمح بتجميع إجازات سنوات سابقة غير مستخدمة وإضافتها إلى السنة الحالية).
   - إذا لم يُمنح العامل إجازته خلال السنة، يُستحق بدل الإجازة عند إنهاء العقد.

5. **حالة العمل الجزئي أو المتقطع**:
   - تُحسب الإجازة بناءً على **نسبة ساعات العمل الفعلية** مقارنة بالساعة الكاملة، وفقًا لما هو مُتفق عليه في العقد.

---

## **أبرز الأحكام من المادة ٨٤ لنظام العمل السعودي**

> **المادة ٨٤**:
> **يُستحق العامل إجازة سنوية مدفوعة الأجر تُحسب بناءً على عدد سنوات خدمته مع صاحب العمل، وتكون كالتالي:**
> - **لا تقل عن ١٠ أيام** إذا كانت مدة الخدمة أقل من ٥ سنوات.
> - **لا تقل عن ١٥ يومًا** إذا كانت مدة الخدمة من ٥ إلى ١٠ سنوات.
> - **لا تقل عن ٢٠ يومًا** إذا كانت مدة الخدمة أكثر من ١٠ سنوات.
>
> **ويُحسب أجر الإجازة السنوية على أساس الأجر اليومي المتوسط للأجور التي كان يُستحقها العامل خلال السنة السابقة لإجازته.**
>
> **ولا يُستحق العامل إجازة سنوية إذا كانت مدة خدمته أقل من سنة كاملة، إلا إذا وافق صاحب العمل على إجازة غير مستحقة.**
>
> **يُسمح لصاحب العمل بتحديد وقت منح الإجازة السنوية، ولكن يجب أن يكون ذلك في وقت معقول ولا يتأخر عن الموعد المحدد في النظام أو الاتفاق، ولا يُسمح بتأجيل الإجازة لأكثر من سنة من تاريخ استحقاقها دون سبب مشروع.**

---

## **ملخص سريع**

| **سنوات الخدمة** | **الإجازة السنوية** |
|-------------------|--------------------|
| ٠ – ٥ سنوات       | ١٠ أيام           |
| ٥ – ١٠ سنوات      | ١٥ يومًا          |
| أكثر من ١٠ سنة   | ٢٠ يومًا          |

**ملاحظة:** هذه الأحكام تنطبق على **العاملين في القطاع الخاص** وفقًا لنظام العمل السعودي. قد تختلف قواعد الإجازة في القطاع الحكومي أو المؤسسات ذات الإتفاقات الخاصة.

إذا كان لديك سؤال محدد (مثل: حساب الإجازة لعميل معين أو حالة خاصة)، يرجى تزويدنا بالمزيد من التفاصيل!
```
