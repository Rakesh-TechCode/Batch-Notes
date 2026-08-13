# Spring Batch — Phase 1 Notes

## 🏦 Bank Transaction Reconciliation & Statement Processing System

### Phase 1 Goal

Build this basic pipeline:

```text
CSV
 ↓
Read
 ↓
Validate / Transform
 ↓
Write
 ↓
MySQL
```

---

# 1. Batch Processing Fundamentals

## What is Batch Processing?

* Batch processing means processing **a group of data together**.
* Data is usually collected and processed at a scheduled/specific time.
* It is useful when immediate response is not required.
* Example: Process 5 million banking transactions every night.

```text
5M Transactions
      ↓
   Batch Job
      ↓
 Process Together
```

## Batch vs Real-Time

| Batch                                 | Real-Time                    |
| ------------------------------------- | ---------------------------- |
| Processes data in groups              | Processes data immediately   |
| Usually scheduled                     | Triggered immediately        |
| Good for huge periodic workloads      | Good for immediate responses |
| Example: daily transaction processing | Example: ATM payment         |

### Why Batch for our project?

* Our project simulates **5M+ transactions**.
* We don't need to process every transaction immediately in this particular batch workflow.
* Processing them together at a scheduled time is suitable.
* Spring Batch provides a structured way to process large datasets.

---

# 2. Spring Batch Architecture

## What is Spring Batch?

* Spring Batch is a Spring framework for **batch processing**.
* It provides infrastructure for reading, processing and writing large amounts of data.
* It also manages Jobs, Steps and execution metadata.
* Our main architecture:

```text
Job
 ↓
Step
 ↓
Reader → Processor → Writer
```

## Main Components

### Job

* A **Job** represents the complete batch task.
* Example: `transactionJob`.
* A Job can contain one or multiple Steps.

### Step

* A **Step** represents one part of a Job.
* A Job can contain multiple Steps.
* Example:

```text
Job
 ├── Step 1 → Read transactions
 ├── Step 2 → Process transactions
 └── Step 3 → Generate summary
```

### JobRepository

* Stores information about Job and Step executions.
* Spring Batch uses it to track execution state and metadata.
* Examples: `JobInstance`, `JobExecution`, `StepExecution`.

---

# 3. Job & Step Relationship

```text
Job = Complete Task
        ↓
      Steps
   ┌────┼────┐
 Step1 Step2 Step3
```

* **Job** = complete business process.
* **Step** = smaller part of that process.
* A Job can have one or many Steps.
* Steps execute according to the Job's configured flow.

### Example

```text
transactionJob
      ↓
transactionStep
      ↓
summaryStep
```

---

# 4. Job Execution Model ⭐

## JobInstance

* Represents a **unique logical instance of a Job**.
* It is identified using the Job name + identifying JobParameters.
* Same Job + same identifying parameters → same JobInstance.
* Different identifying parameters → different JobInstance.

### Tiny Example

```text
transactionJob + file=A.csv
        ↓
    JobInstance 1

transactionJob + file=B.csv
        ↓
    JobInstance 2
```

---

## JobParameters

* Parameters supplied when launching a Job.
* They provide information/context to the Job.
* They can also help identify a JobInstance.
* Example:

```text
fileName = transaction.csv
```

---

## JobExecution

* Represents **one execution attempt of a JobInstance**.
* It contains execution information such as status.
* Example statuses: `STARTING`, `STARTED`, `COMPLETED`, `FAILED`.

```text
JobInstance
     ↓
JobExecution
     ↓
COMPLETED
```

---

## StepExecution

* Represents one execution of a particular Step.
* Stores information about that Step's execution.
* A JobExecution can have multiple StepExecutions.

```text
JobExecution
   ├── StepExecution → transactionStep
   └── StepExecution → summaryStep
```

---

# 5. JobRepository

* JobRepository stores Spring Batch execution metadata.
* It tracks Jobs, Steps, parameters and execution status.
* Spring Batch uses it to know what happened during execution.
* It stores metadata in database tables when configured with a database.

```text
Job
 ↓
JobRepository
 ↓
Execution Metadata
```

> We only covered its **basic purpose** in Phase 1.

---

# 6. Chunk-Oriented Processing ⭐⭐⭐

## What is Chunk Processing?

* Instead of processing all records at once, Spring Batch processes records in **small groups called chunks**.
* Chunk size determines how many items are processed in one chunk.
* Example:

```java
.chunk(3)
```

This means a chunk can contain up to 3 items.

```text
T1 T2 T3 → Chunk 1
T4 T5 T6 → Chunk 2
```

---

## Reader → Processor → Writer

This is the most important architecture:

```text
Reader
  ↓
Processor
  ↓
Writer
```

* Reader reads an item.
* Processor validates/transforms an item.
* Writer writes processed items.
* Reader and Processor work item-by-item.
* Writer receives the processed chunk.

---

## Why Chunk Processing?

Instead of:

```text
5M records → one huge operation
```

We can do:

```text
1000 records → Chunk 1
1000 records → Chunk 2
1000 records → Chunk 3
...
```

This makes large processing more manageable.

---

# 7. Chunk Size

Example:

```java
.chunk(3)
```

If there are 7 items:

```text
Chunk 1 → T1 T2 T3
Chunk 2 → T4 T5 T6
Chunk 3 → T7
```

* Chunk size is **not the number of Steps**.
* It is the number of items grouped into a chunk.
* The final chunk can contain fewer items.

---

# 8. Chunk Transaction ⭐

A chunk is processed within a transaction boundary.

```text
Read
 ↓
Process
 ↓
Write
 ↓
COMMIT
```

If Writer succeeds:

```text
Writer ✅
   ↓
COMMIT ✅
```

If Writer fails:

```text
Writer ❌
   ↓
ROLLBACK 🔄
```

### Important

A failed chunk rolls back as a unit.

```text
Chunk 1 → SUCCESS → COMMIT ✅
Chunk 2 → FAILURE → ROLLBACK ❌
```

> Previous committed chunks aren't automatically rolled back.

---

# 9. PlatformTransactionManager

* Manages database transactions.
* It allows Spring Batch to perform commit and rollback.
* In our chunk Step we configured:

```java
.transactionManager(transactionManager)
```

Conceptually:

```text
Chunk
 ↓
Transaction
 ↓
Write
  ↙    ↘
Success Failure
  ↓       ↓
Commit  Rollback
```

---

# 10. ItemReader

## What is ItemReader?

* `ItemReader` reads input data **one item at a time**.
* In our project, the input is a CSV file.
* Each CSV row becomes a `Transaction` object.

```text
CSV Row
   ↓
ItemReader
   ↓
Transaction Object
```

---

# 11. FlatFileItemReader

* `FlatFileItemReader` is used to read flat files such as CSV.
* It reads the file line-by-line.
* We used it to read our transaction CSV.
* It converts CSV rows into Java objects using field mapping.

---

## CSV Header Handling

For:

```text
transactionId,accountId,amount
T001,ACC101,500
```

We can use:

```java
.linesToSkip(1)
```

This means:

```text
Header → Skip ❌
T001   → Read ✅
```

If there are two unwanted lines:

```java
.linesToSkip(2)
```

---

# 12. Delimited CSV

Our CSV uses commas:

```text
T001,ACC101,DEBIT,500
```

So we configure a delimiter:

```java
.delimited()
```

Conceptually:

```text
T001 | ACC101 | DEBIT | 500
  ↓       ↓       ↓       ↓
field0  field1  field2  field3
```

---

# 13. Field Names & Mapping

We give names to CSV fields:

```java
.names(
    "transactionId",
    "accountId",
    "transactionType",
    "amount",
    "transactionDate",
    "referenceNumber"
)
```

Then `FieldSetMapper` maps them to:

```text
CSV fields
    ↓
Transaction object
```

Example:

```text
T001,ACC101,DEBIT,500
       ↓
   Transaction
```

---

# 14. BeanWrapperFieldSetMapper

* `BeanWrapperFieldSetMapper` maps CSV fields to Java object properties.
* It uses property names/getters/setters.
* Example:

```text
transactionId → Transaction.transactionId
accountId     → Transaction.accountId
amount        → Transaction.amount
```

* It can also perform basic type conversion, such as CSV text → `double`.

---

# 15. End of File

The Reader keeps reading:

```text
read() → T001
read() → T002
read() → T003
read() → no more data
```

* When there are no more records, the Reader indicates the end of input.
* Spring Batch then knows there are no more items to process.
* **Reader reaching EOF ≠ Processor returning null.**

---

# 16. ItemProcessor ⭐

## What is ItemProcessor?

* `ItemProcessor` processes **one item at a time**.
* It can validate data.
* It can transform data.
* It returns the processed object to the Writer.

```text
Transaction
     ↓
Processor
     ↓
Processed Transaction
```

---

# 17. Validation with ItemProcessor

Example:

```java
if (transaction.getAmount() <= 0) {
    return null;
}
```

Meaning:

```text
Amount > 0  → valid → Writer ✅
Amount ≤ 0  → null  → Filter ❌
```

---

# 18. `return null` in Processor ⭐

* `return null` means **filter this particular item**.
* The item is not passed to the Writer.
* It does **not** mean the whole Job stops.
* Example:

```text
T001 → valid → Writer
T002 → invalid → null → filtered
T003 → valid → Writer
```

### Important

For our Phase 1 learning, we used `null` for simple filtering.

Advanced skip/retry handling is **Phase 2**.

---

# 19. Transformation in Processor

Processor can also transform data.

Example:

```java
transaction.setTransactionType(
    transaction.getTransactionType().toUpperCase()
);
```

So:

```text
debit → DEBIT
Debit → DEBIT
DEBIT → DEBIT
```

Processor can therefore:

```text
Validate
   +
Transform
   ↓
Return object
```

---

# 20. ItemWriter

## What is ItemWriter?

* `ItemWriter` writes processed items to the destination.
* Unlike Reader/Processor, Writer receives the **processed chunk**.
* Example:

```text
Reader      → T1
Processor   → T1

Reader      → T2
Processor   → T2

Reader      → T3
Processor   → T3
                ↓
              Writer
            [T1,T2,T3]
```

---

# 21. JdbcBatchItemWriter ⭐

* `JdbcBatchItemWriter` writes processed objects to a database using JDBC.
* It is suitable for chunk-based database writing.
* Our destination is MySQL.
* We use it instead of simply printing data to the console.

```text
Chunk
 ↓
JdbcBatchItemWriter
 ↓
JDBC Batch Write
 ↓
MySQL
```

---

# 22. `.beanMapped()`

We used:

```java
.beanMapped()
```

It maps Java bean properties to named SQL parameters.

Example:

```sql
VALUES (
    :transactionId,
    :accountId,
    :amount
)
```

Maps conceptually to:

```text
:transactionId → transaction.getTransactionId()
:accountId     → transaction.getAccountId()
:amount        → transaction.getAmount()
```

So we don't manually map every parameter.

---

# 23. Our Banking Transaction Model

We used:

```text
Transaction
├── transactionId
├── accountId
├── transactionType
├── amount
├── transactionDate
└── referenceNumber
```

Example:

```text
T001
ACC101
DEBIT
500
2026-08-11
REF001
```

---

# 24. CSV → MySQL End-to-End ⭐⭐⭐

Our completed Phase 1 pipeline:

```text
transactions.csv
       ↓
FlatFileItemReader
       ↓
Transaction Object
       ↓
ItemProcessor
   ┌─────┴─────┐
Validate   Transform
   └─────┬─────┘
       ↓
JdbcBatchItemWriter
       ↓
     MySQL
```

> We successfully tested this with our project.

---

# 25. Our Validation Example

Input:

```text
T006,ACC106,DEBIT,-500,...
```

Processor:

```java
if (transaction.getAmount() <= 0) {
    return null;
}
```

Result:

```text
T006
 ↓
amount = -500
 ↓
Invalid
 ↓
return null
 ↓
NOT written to MySQL ❌
```

> We verified this behavior in the database.

---

# 26. What We Have Completed ✅

### Phase 1 Topics Covered

* ✅ Batch processing fundamentals
* ✅ Batch vs real-time
* ✅ Spring Batch architecture
* ✅ Job
* ✅ Step
* ✅ JobInstance
* ✅ JobExecution
* ✅ StepExecution
* ✅ JobParameters
* ✅ JobRepository basics
* ✅ Chunk processing
* ✅ Chunk size
* ✅ Reader → Processor → Writer
* ✅ ItemReader
* ✅ FlatFileItemReader
* ✅ CSV mapping
* ✅ Header handling
* ✅ ItemProcessor
* ✅ Validation
* ✅ Transformation
* ✅ Filtering with `null`
* ✅ ItemWriter
* ✅ JdbcBatchItemWriter
* ✅ Chunk transactions
* ✅ Commit
* ✅ Rollback
* ✅ PlatformTransactionManager
* ✅ CSV → MySQL practical application

---

# 🏦 Final Phase 1 Architecture

```text
                  Spring Batch Job
                       │
                       ▼
                   Chunk Step
                       │
                       ▼
               ┌─────────────────┐
               │  ItemReader     │
               │  CSV File       │
               └────────┬────────┘
                        ↓
               ┌─────────────────┐
               │ ItemProcessor   │
               │ Validate        │
               │ Transform       │
               └────────┬────────┘
                        ↓
               ┌─────────────────┐
               │   ItemWriter    │
               │ JdbcBatchWriter │
               └────────┬────────┘
                        ↓
                      MySQL
```

### ⭐ The One-Line Concept to Remember

> **Spring Batch reads items one-by-one, processes them one-by-one, groups them into chunks, and writes each chunk to the database inside a transaction.**

---

# 🎯 Phase 1 Foundation = DONE 💪
