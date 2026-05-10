# ПР-9. DataWeave-трансформація та MUnit-тестування

**Студент:** Стукалов Нікіта  
**Система:** MedBook — система онлайн-запису до лікаря

---

## 1. Опис сценарію інтеграції

### Контекст

Медична клініка, що використовує MedBook, зобов'язана щодня передавати до страхової компанії **InsureBridge** записи про завершені прийоми для автоматичного відшкодування медичних витрат. InsureBridge приймає виключно XML у власному форматі `MedicalServiceRecord`.

### Джерело даних

**AppointmentService** — внутрішній мікросервіс MedBook.  
Тригер: Kafka-подія `medbook.appointments.completed` (статус запису змінено на `completed`).  
Формат вхідних даних: **JSON**

### Цільова система

**InsureBridge Partner API**  
Ендпоінт: `POST https://api.insurebridge.example.com/v2/records`  
Формат вихідних даних: **XML** (`application/xml`)  
Схема: `MedicalServiceRecord v2.1`

### Що має бути трансформовано

| Операція | Опис |
|---|---|
| **Перейменування полів** | `id` → `RecordId`, `firstName`+`lastName` → `FullName` (конкатенація) |
| **Зміна формату дати** | ISO 8601 (`2026-05-20T10:00:00+02:00`) → `DD.MM.YYYY` для `ServiceDate` |
| **Обчислення тривалості** | `endTime - startTime` у хвилинах → `DurationMinutes` |
| **Перетворення типу** | `birthDate` (string) → локалізований формат `DD.MM.YYYY` |
| **Значення за замовчуванням** | `notes` відсутній → `""` (порожній рядок); `serviceCode` — константа `"CONSULT-001"` |
| **Фільтрація** | До партнера передаються тільки записи зі статусом `completed` |
| **Збагачення** | Додається `submittedAt` — поточна дата і час генерації документа |

---

## 2. Вхідна та вихідна структури

### Вхідний JSON (з AppointmentService)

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
  "notes": "Турбує біль у грудях після навантаження."
}
```

### Цільовий XML (для InsureBridge)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<MedicalServiceRecord xmlns="http://insurebridge.example.com/schema/v2">
  <RecordId>f1e2d3c4-b5a6-4789-9012-345678abcdef</RecordId>
  <ServiceDate>20.05.2026</ServiceDate>
  <DurationMinutes>30</DurationMinutes>
  <Patient>
    <PatientId>a1b2c3d4-e5f6-4789-abcd-ef0123456789</PatientId>
    <FullName>Петренко Іван</FullName>
    <DateOfBirth>15.05.1990</DateOfBirth>
    <Phone>+380501234567</Phone>
  </Patient>
  <Provider>
    <LicenseNumber>UA-MED-2018-00421</LicenseNumber>
    <FullName>Коваленко Олена</FullName>
    <Specialization>Cardiology</Specialization>
  </Provider>
  <ServiceCode>CONSULT-001</ServiceCode>
  <Notes>Турбує біль у грудях після навантаження.</Notes>
  <SubmittedAt>2026-05-20T11:05:33Z</SubmittedAt>
</MedicalServiceRecord>
```

---

## 3. Правила мапінгу полів

| Вхідне поле | Вихідне поле | Обов'язкове | Трансформація | Значення за замовч. |
|---|---|---|---|---|
| `appointmentId` | `RecordId` | **так** | без змін (string) | — |
| `startTime` | `ServiceDate` | **так** | ISO → `DD.MM.YYYY` | — |
| `startTime`, `endTime` | `DurationMinutes` | **так** | різниця у хвилинах (integer) | — |
| `patient.id` | `Patient/PatientId` | **так** | без змін | — |
| `patient.lastName` + `patient.firstName` | `Patient/FullName` | **так** | конкатенація `"lastName firstName"` | — |
| `patient.birthDate` | `Patient/DateOfBirth` | **так** | `YYYY-MM-DD` → `DD.MM.YYYY` | — |
| `patient.phone` | `Patient/Phone` | ні | без змін | `""` |
| `doctor.licenseNumber` | `Provider/LicenseNumber` | **так** | без змін | — |
| `doctor.lastName` + `doctor.firstName` | `Provider/FullName` | **так** | конкатенація | — |
| `doctor.specialization` | `Provider/Specialization` | **так** | без змін | — |
| *(константа)* | `ServiceCode` | **так** | завжди `"CONSULT-001"` | `"CONSULT-001"` |
| `notes` | `Notes` | ні | без змін | `""` |
| *(системний)* | `SubmittedAt` | **так** | `now()` у форматі ISO 8601 UTC | — |

---

## 4. DataWeave-артефакт

### Структура файлу `appointment-to-insurance.dwl`

```
%dw 2.0                                     ← ЗАГОЛОВОК: версія DataWeave
output application/xml                      ← ЗАГОЛОВОК: вихідний MIME-тип
     indent = true,                         ← ЗАГОЛОВОК: параметри виводу
     encoding = "UTF-8"
ns ins http://insurebridge.example.com/schema/v2   ← ЗАГОЛОВОК: namespace
---                                         ← РОЗДІЛЮВАЧ
<тіло трансформації>                        ← ТІЛО
```

### Повний скрипт

```dataweave
%dw 2.0
output application/xml indent = true, encoding = "UTF-8"
ns ins http://insurebridge.example.com/schema/v2

// ── Змінні ───────────────────────────────────────────────────────────────────
var appt    = payload
var patient = appt.patient
var doctor  = appt.doctor

// ── Допоміжні функції ─────────────────────────────────────────────────────────

// Перетворює ISO-дату "YYYY-MM-DD" або datetime у формат "DD.MM.YYYY"
fun formatDate(isoDate: String): String =
  (isoDate as Date {format: "yyyy-MM-dd"}) as String {format: "dd.MM.yyyy"}

// Обчислює різницю між двома datetime у хвилинах
fun durationMinutes(start: String, end: String): Number =
  ((end as DateTime) - (start as DateTime)) as Number {unit: "minutes"}

// Будує повне ім'я у форматі "Прізвище Ім'я"
fun fullName(last: String, first: String): String =
  "$(last) $(first)"

---
// ── Тіло трансформації ────────────────────────────────────────────────────────
{
  ins#MedicalServiceRecord: {
    ins#RecordId:        appt.appointmentId,
    ins#ServiceDate:     formatDate(appt.startTime[0 to 9]),
    ins#DurationMinutes: durationMinutes(appt.startTime, appt.endTime),

    ins#Patient: {
      ins#PatientId:   patient.id,
      ins#FullName:    fullName(patient.lastName, patient.firstName),
      ins#DateOfBirth: formatDate(patient.birthDate),
      ins#Phone:       patient.phone default ""
    },

    ins#Provider: {
      ins#LicenseNumber: doctor.licenseNumber,
      ins#FullName:      fullName(doctor.lastName, doctor.firstName),
      ins#Specialization: doctor.specialization
    },

    ins#ServiceCode: "CONSULT-001",
    ins#Notes:       appt.notes default "",
    ins#SubmittedAt: now() as String {format: "yyyy-MM-dd'T'HH:mm:ss'Z'"}
  }
}
```

### Пояснення ключових конструкцій

| Конструкція | Призначення |
|---|---|
| `%dw 2.0` | Оголошення версії DataWeave — обов'язковий перший рядок |
| `output application/xml` | Визначає MIME-тип результату; DataWeave генерує валідний XML |
| `ns ins http://...` | Реєстрація XML-namespace; всі елементи отримають префікс `ins:` |
| `var appt = payload` | Псевдонім payload для зручності читання; не впливає на поведінку |
| `fun formatDate(...)` | Повторно використовувана функція; уникає дублювання логіки |
| `default ""` | Оператор значення за замовчуванням — спрацьовує при `null` або відсутності поля |
| `now()` | Вбудована функція DataWeave; повертає поточний `DateTime` |
| `as Date {format: "..."}` | Явне приведення типу з маскою формату |
| `[0 to 9]` | Slice-операція: витягує перші 10 символів із datetime-рядка (дату) |

---

## 5. Опис інтеграційного потоку (Mule Flow)

```
appointment-to-insurance-flow:

  [Kafka Listener]           ← слухає medbook.appointments.completed
       |
  [Logger] "Received appointment #{payload.appointmentId}"
       |
  [Choice Router]            ← перевіряє status == "completed"
       |-- [YES] ──►
       |              [Transform Message]     ← DataWeave: JSON → XML
       |              (appointment-to-insurance.dwl)
       |                    |
       |              [HTTP Request]           ← POST до InsureBridge API
       |              (insurebridge-config)
       |                    |
       |              [Logger] "Submitted: #{payload.RecordId}"
       |
       |-- [NO]  ──► [Logger] "Skipped: status is #{payload.status}"
```

---

## 6. Висновок

### Які ризики знімає тестування

- Регресія при зміні формату дати у вхідних даних AppointmentService (test #3)
- Порушення XML Schema на боці InsureBridge через відсутні обов'язкові поля (test #1, #2)
- Повторна відправка запису партнеру при retry-логіці Kafka (test #4 — mock)
- Некоректне обчислення тривалості при перенесенні прийому через північ (крайній випадок)

### Які дефекти залишаються поза тестами

- Мережеві помилки при зверненні до InsureBridge (потрібне тестування circuit breaker)
- Поведінка при `startTime == endTime` (нульова тривалість)
- XML-валідація на боці InsureBridge (end-to-end тест з реальною схемою XSD)
- Кодування UTF-8 з кириличними символами при передачі через HTTPS

### Що ще потрібно перевіряти в реальному проєкті

- Contract test: валідація генерованого XML проти XSD-схеми InsureBridge
- Performance test: трансформація 1000 записів за хвилину (batch-сценарій)
- Security test: відсутність PHI у логах (перевірка Logger-компонента)
- Retry test: поведінка при HTTP 500 від InsureBridge (exponential backoff)
