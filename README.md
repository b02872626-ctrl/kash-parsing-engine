# Kash parsing engine

The SMS parser behind [Kash](https://kash-140.pages.dev), a free Android app
that turns Ethiopian bank and wallet SMS into a spending record.

It reads alerts from CBE, CBE Birr, Telebirr, Bank of Abyssinia, Awash,
Dashen, Berhan and NIB. Plain Kotlin, no Android needed.

## Use it

```kotlin
import com.financeapp.parsing.SmsMessage
import com.financeapp.parsing.SmsParserEngine

val tx = SmsParserEngine.parse(
    SmsMessage(sender = "CBE", body = "Dear Abebe your Account 1*****1234 has been debited with ETB 250.00 ...", timestamp = System.currentTimeMillis())
)
// tx is a TransactionEntity (amount, type, balance, counterparty, refNumber, ...) or null
```

## How it works

- `SmsParserEngine.parsers` is an ordered list. Each SMS goes to the first
  parser whose `canParse` matches, so specific parsers come before permissive
  ones and `UnknownBankParser` is last.
- One `BankParser` per SMS shape, in `parsing/parsers/`, named
  `<Bank><Kind>Parser`.
- `ParserUtils` has the shared amount, date and account helpers.

## Run the tests

```bash
./gradlew test
```

Needs Java 17. The tests use real SMS wording with made-up names, numbers
and balances.

## Source

Copied from the Kash app (`app/src/main/java/com/financeapp/parsing/`).
`TransactionEntity` here is the app's Room entity with the database
annotations removed.
