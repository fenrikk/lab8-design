# MUnit Test Design — appointment-to-insurance-flow

**Система:** MedBook → InsureBridge Integration  
**Тестований потік:** `appointment-to-insurance-flow`  
**DataWeave-скрипт:** `appointment-to-insurance.dwl`  

---

## Загальні принципи

Тестовий контур будується за **ризик-орієнтованим підходом**: спочатку визначаються ризики інтеграції, потім під кожен ризик проєктується мінімально достатній тест. Тести не дублюють логіку джерела даних — вони перевіряють **контракт між компонентами**.

### MUnit-механізми, що використовуються

| Механізм | Роль у тесті |
|---|---|
| `Set Event` | Задає вхідний `payload` і `attributes` для імітації вхідного повідомлення |
| `Mock When` | Замінює зовнішні виклики (HTTP Request до InsureBridge) заглушкою |
| `Assert That` | Перевіряє конкретне значення або вираз у результаті |
| `Verify Call` | Підтверджує, що конкретний процесор викликався (або не викликався) N разів |

---

## Тест 1 — Happy Path: повний запис із усіма полями

### Мета
Перевірити, що DataWeave-трансформація коректно генерує XML для стандартного completed-запису з усіма заповненими полями.

### Ризик
Некоректне мапінгу полів призводить до відхилення XML на боці InsureBridge (HTTP 400).

### Вхідні дані

```json
{
  "appointmentId": "f1e2d3c4-b5a6-4789-9012-345678abcdef",
  "status": "completed",
  "startTime": "2026-05-20T10:00:00+02:00",
  "endTime":   "2026-05-20T10:30:00+02:00",
  "patient": {
    "id":        "a1b2c3d4-e5f6-4789-abcd-ef0123456789",
    "firstName": "Іван",
    "lastName":  "Петренко",
    "birthDate": "1990-05-15",
    "phone":     "+380501234567"
  },
  "doctor": {
    "id":            "d9e8f7a6-b5c4-4321-9876-fedcba012345",
    "firstName":     "Олена",
    "lastName":      "Коваленко",
    "licenseNumber": "UA-MED-2018-00421",
    "specialization":"Cardiology"
  },
  "notes": "Турбує біль у грудях."
}
```

### AAA-структура

**Arrange:**
```xml
<munit:set-event>
  <munit:payload value="#[read(vars.happyPathJson, 'application/json')]"
                 mediaType="application/json"/>
</munit:set-event>

<munit-tools:mock-when processor="http:request">
  <munit-tools:with-attributes>
    <munit-tools:with-attribute attributeName="config-ref"
                                whereValue="InsureBridge_Config"/>
  </munit-tools:with-attributes>
  <munit-tools:then-return>
    <munit-tools:payload value='#[{ statusCode: 201 }]'/>
  </munit-tools:then-return>
</munit-tools:mock-when>
```

**Act:**
```xml
<munit:execution>
  <flow-ref name="appointment-to-insurance-flow"/>
</munit:execution>
```

**Assert:**
```xml
<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.RecordId]"
  is="#[MunitTools::equalTo('f1e2d3c4-b5a6-4789-9012-345678abcdef')]"/>

<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.ServiceDate]"
  is="#[MunitTools::equalTo('20.05.2026')]"/>

<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.DurationMinutes]"
  is="#[MunitTools::equalTo(30)]"/>

<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.Patient.FullName]"
  is="#[MunitTools::equalTo('Петренко Іван')]"/>

<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.Patient.DateOfBirth]"
  is="#[MunitTools::equalTo('15.05.1990')]"/>

<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.ServiceCode]"
  is="#[MunitTools::equalTo('CONSULT-001')]"/>
```

### Очікуваний результат
XML сформовано; всі обов'язкові поля присутні; HTTP-запит до InsureBridge викликаний 1 раз.

---

## Тест 2 — Відсутнє необов'язкове поле: `notes` і `phone` не передані

### Мета
Перевірити, що відсутні необов'язкові поля замінюються значеннями за замовчуванням (`""`), а трансформація не генерує помилку та не повертає `null` у XML.

### Ризик
InsureBridge відхиляє XML, якщо тег `<Notes>` відсутній або містить `null` замість порожнього рядка.

### Вхідні дані

```json
{
  "appointmentId": "aaaa1111-bbbb-2222-cccc-333344445555",
  "status": "completed",
  "startTime": "2026-05-21T09:00:00+02:00",
  "endTime":   "2026-05-21T09:20:00+02:00",
  "patient": {
    "id":        "bbbb2222-cccc-3333-dddd-444455556666",
    "firstName": "Марія",
    "lastName":  "Сидоренко",
    "birthDate": "1985-03-22"
  },
  "doctor": {
    "id":            "cccc3333-dddd-4444-eeee-555566667777",
    "firstName":     "Микола",
    "lastName":      "Іванченко",
    "licenseNumber": "UA-MED-2020-00900",
    "specialization":"General Practice"
  }
}
```

*(поля `notes` та `patient.phone` відсутні)*

### AAA-структура

**Arrange:**
```xml
<munit:set-event>
  <munit:payload value="#[read(vars.noOptionalFieldsJson, 'application/json')]"
                 mediaType="application/json"/>
</munit:set-event>
<!-- HTTP mock як у тесті 1 -->
```

**Act:**
```xml
<flow-ref name="appointment-to-insurance-flow"/>
```

**Assert:**
```xml
<!-- Notes має бути порожнім рядком, не null -->
<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.Notes]"
  is="#[MunitTools::equalTo('')]"/>

<!-- Phone має бути порожнім рядком -->
<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.Patient.Phone]"
  is="#[MunitTools::equalTo('')]"/>

<!-- Трансформація не впала: RecordId присутній -->
<munit-tools:assert-that
  expression="#[output application/java --- payload.MedicalServiceRecord.RecordId]"
  is="#[MunitTools::notNullValue()]"/>
```

### Очікуваний результат
XML згенеровано без помилок; `<Notes></Notes>` і `<Phone></Phone>` присутні як порожні теги; HTTP-запит виконаний.

---

## Тест 3 — Некоректний формат: `birthDate` у неправильному форматі

### Мета
Перевірити поведінку потоку при отриманні `birthDate` у форматі `YYYY/MM/DD` замість `YYYY-MM-DD` — DataWeave не зможе розпарсити дату через `as Date {format: "yyyy-MM-dd"}`.

### Ризик
Нерозпізнана дата → `TypeCoercionException` → потік падає без обробки помилки → повідомлення потрапляє в DLQ Kafka без логування реальної причини.

### Вхідні дані

```json
{
  "appointmentId": "dddd4444-eeee-5555-ffff-666677778888",
  "status": "completed",
  "startTime": "2026-05-22T11:00:00+02:00",
  "endTime":   "2026-05-22T11:30:00+02:00",
  "patient": {
    "id":        "eeee5555-ffff-6666-aaaa-777788889999",
    "firstName": "Олег",
    "lastName":  "Бондаренко",
    "birthDate": "1978/11/30"
  },
  "doctor": {
    "id":            "ffff6666-aaaa-7777-bbbb-888899990000",
    "firstName":     "Тетяна",
    "lastName":      "Ковальчук",
    "licenseNumber": "UA-MED-2019-00312",
    "specialization":"Neurology"
  },
  "notes": ""
}
```

### AAA-структура

**Arrange:**
```xml
<munit:set-event>
  <munit:payload value="#[read(vars.badDateFormatJson, 'application/json')]"
                 mediaType="application/json"/>
</munit:set-event>
```

**Act:**
```xml
<flow-ref name="appointment-to-insurance-flow"/>
```

**Assert:**
```xml
<!-- Очікуємо, що потік кинув Mule ERROR і перейшов до error-handler -->
<munit-tools:assert-that
  expression="#[error.errorType.identifier]"
  is="#[MunitTools::containsString('TRANSFORMATION')]"/>

<!-- InsureBridge НЕ повинен бути викликаний -->
<munit-tools:verify-call processor="http:request"
  config-ref="InsureBridge_Config"
  times="0"/>
```

### Очікуваний результат
DataWeave кидає `MULE:TRANSFORMATION`; HTTP-запит до партнера не відбувається; в логах фіксується помилка з appointmentId для ручного аналізу.

> **Інженерне рішення за результатом тесту:** розширити `formatDate()` для обробки обох форматів або додати нормалізацію `birthDate` перед трансформацією (окремий Validate-крок).

---

## Тест 4 — Mock зовнішнього виклику: InsureBridge повертає HTTP 500

### Мета
Перевірити, що при HTTP 500 від InsureBridge потік активує retry-логіку і НЕ підтверджує (commit) Kafka offset — повідомлення залишається в черзі для повторної обробки.

### Ризик
При некоректній обробці HTTP 500 потік може підтвердити offset до повторного надсилання → дані будуть втрачені назавжди, InsureBridge не отримає запис.

### Вхідні дані
Ті самі, що в тесті 1 (happy path JSON).

### AAA-структура

**Arrange:**
```xml
<munit:set-event>
  <munit:payload value="#[read(vars.happyPathJson, 'application/json')]"
                 mediaType="application/json"/>
</munit:set-event>

<!-- Замокати InsureBridge — повертає 500 -->
<munit-tools:mock-when processor="http:request">
  <munit-tools:with-attributes>
    <munit-tools:with-attribute attributeName="config-ref"
                                whereValue="InsureBridge_Config"/>
  </munit-tools:with-attributes>
  <munit-tools:then-return>
    <munit-tools:error typeId="HTTP:BAD_RESPONSE"
                       description="InsureBridge Internal Server Error"/>
  </munit-tools:then-return>
</munit-tools:mock-when>
```

**Act:**
```xml
<flow-ref name="appointment-to-insurance-flow"/>
```

**Assert:**
```xml
<!-- Помилка типу HTTP:BAD_RESPONSE оброблена error-handler-ом -->
<munit-tools:assert-that
  expression="#[error.errorType.identifier]"
  is="#[MunitTools::equalTo('HTTP:BAD_RESPONSE')]"/>

<!-- HTTP-запит був здійснений рівно 1 раз (перша спроба, без автоматичного retry в тесті) -->
<munit-tools:verify-call processor="http:request"
  config-ref="InsureBridge_Config"
  times="1"/>

<!-- Перевіряємо, що DataWeave-трансформація виконалась коректно
     (помилка виникла після трансформації, не в ній) -->
<munit-tools:assert-that
  expression="#[vars.transformedPayload != null]"
  is="#[MunitTools::equalTo(true)]"/>
```

### Очікуваний результат
Потік перехоплює `HTTP:BAD_RESPONSE`; Kafka offset не підтверджується; в error-handler логується повідомлення з `appointmentId`; повідомлення залишається в черзі для retry (або потрапляє в DLQ після вичерпання спроб).

---

## Зведена таблиця тестових сценаріїв

| # | Назва тесту | Тип ризику | Ключовий MUnit-механізм | Очікуваний результат |
|---|---|---|---|---|
| 1 | Happy path | Коректність мапінгу | `Set Event`, `Assert That` | XML сформовано, всі поля вірні |
| 2 | Відсутні необов'язкові поля | Null у XML | `Set Event`, `Assert That` | `<Notes>` = `""`, `<Phone>` = `""` |
| 3 | Некоректний формат дати | TypeCoercionException | `Assert That` (error), `Verify Call` (times=0) | Помилка TRANSFORMATION; HTTP не викликаний |
| 4 | HTTP 500 від партнера | Втрата даних при збої | `Mock When` (error), `Verify Call` (times=1) | Error оброблено; offset не підтверджено |

---

## AAA-шаблон — узагальнена структура

```
┌─────────────────────────────────────────────────────────┐
│  ARRANGE                                                │
│  ─────────────────────────────────────────────────────  │
│  munit:set-event     ← задаємо payload / attributes    │
│  munit-tools:mock-when ← замінюємо зовнішні виклики   │
├─────────────────────────────────────────────────────────┤
│  ACT                                                    │
│  ─────────────────────────────────────────────────────  │
│  flow-ref            ← запускаємо тестований потік     │
├─────────────────────────────────────────────────────────┤
│  ASSERT                                                 │
│  ─────────────────────────────────────────────────────  │
│  assert-that         ← перевіряємо конкретні значення  │
│  verify-call         ← перевіряємо кількість викликів  │
└─────────────────────────────────────────────────────────┘
```

**Правило:** кожен тест перевіряє **одну** бізнес-умову або **один** ризик. Один Assert на одну умову — помилка точно локалізується.
