<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0E7C66,50:0B5C4B,100:06231D&amp;height=200&amp;section=header&amp;text=Payment%20Application&amp;fontSize=62&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=A%20four-layer%20card%20payment%20terminal%20written%20in%20plain%20C&amp;descSize=20&amp;descAlignY=60" width="100%" alt="Payment Application"/>

<a href="https://github.com/Mahmoud976/paymentApplication">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1100&amp;color=0E7C66&amp;center=true&amp;vCenter=true&amp;width=900&amp;height=40&amp;lines=Card+data+in%2C+decision+out%2C+balance+written+back;Four+modules%2C+one+transaction+path;Flat+files+instead+of+a+database+server" alt="Typing animation"/>
</a>

<br/>

![C](https://img.shields.io/badge/C-ANSI%20C-283593?style=for-the-badge&logo=c&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-Project1.sln-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Persistence](https://img.shields.io/badge/Persistence-flat%20files-0E7C66?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/External%20libraries-none-6B7280?style=for-the-badge)

![Kind](https://img.shields.io/badge/kind-course%20project-0E7C66?style=flat-square)
![Scope](https://img.shields.io/badge/scope-console%20only%2C%20no%20hardware-8957E5?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-2EA44F?style=flat-square)

<br/>

<table align="center">
<tr>
<td align="center"><h2>4</h2><sub>layers<br/>card · terminal · server · app</sub></td>
<td align="center"><h2>9</h2><sub>checks before<br/>an approval</sub></td>
<td align="center"><h2>12</h2><sub>accounts in<br/>the data file</sub></td>
<td align="center"><h2>50,000</h2><sub>per-transaction<br/>ceiling</sub></td>
<td align="center"><h2>0</h2><sub>external<br/>dependencies</sub></td>
</tr>
</table>

<br/>

**[Overview](#overview) · [Architecture](#architecture) · [Transaction path](#path) · [Rules](#rules) · [Data files](#data) · [Status codes](#codes) · [Build](#build) · [Run](#run) · [Checks](#checks) · [Limits](#limits) · [Structure](#structure) · [Author](#author)**

</div>

<br/>

<a id="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Overview&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Overview"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=0E7C66&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=A+card+terminal+simulated+in+four+layers" alt="Section subtitle"/>
</div>

A console program that walks one card transaction from the first prompt to the last write. The cardholder types a name, an expiry date and a card number; the program checks the card, checks the terminal, asks the server whether the account exists, is open, and holds enough money, and then either declines with a named reason or approves, updates the stored balance and prints the new one.

The point of the project is the layering, not the payments: every layer is a separate pair of `.c` and `.h` files with its own error enum, the application layer only sequences calls, and the "database" is two text files read with `fopen`/`fgets`. No external libraries, no framework, no hardware.

### 📇 Project card

| | |
|---|---|
| 🏷 **Type** | Course project in structured C (embedded-systems track) |
| 🗓 **Written** | November 2022, revised since |
| 🧰 **Toolchain** | Microsoft Visual Studio, `Project1.sln`, MSVC (`v143`) |
| 💾 **Persistence** | Two whitespace-padded text files read at fixed byte offsets |
| 🖥 **Interface** | Console prompts on `stdin` / `stdout` |
| 🔌 **Hardware** | None. The "terminal" and "server" are functions, not devices |
| 📜 **Licence** | MIT |

> [!NOTE]
> This is a teaching implementation of a payment flow. It is not a payment product: there is no encryption, no PIN verification, no network, and the account data is plain text in the repository. Real card handling has rules this project does not attempt.

<br/>

<a id="architecture"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Architecture&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Architecture"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=0E7C66&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=Each+layer+owns+its+own+error+enum" alt="Section subtitle"/>
</div>

```mermaid
flowchart TD
    MAIN["main.c<br/>calls appStart()"] --> APP["Application layer<br/>app.c — sequences the four steps"]
    APP --> CARD["Card layer<br/>card.c — capture and format checks"]
    APP --> TERM["Terminal layer<br/>terminal.c — date and limit checks"]
    APP --> SRV["Server layer<br/>server.c — account lookup, balance, write-back"]

    CARD -->|"reads"| ACC[("Accounts DB.txt<br/>name · PAN · expiry")]
    SRV -->|"reads and rewrites"| TRX[("Transactions DB.txt<br/>balance · state · PAN")]
    SRV -->|"temp file then rename"| TRX1[("Transactions DB1.txt")]

    style MAIN fill:#0E7C66,color:#fff
    style APP fill:#14A38B,color:#fff
    style CARD fill:#283593,color:#fff
    style TERM fill:#283593,color:#fff
    style SRV fill:#283593,color:#fff
```

### 🧱 The four layers

| Layer | Files | Owns | Returns |
|---|---|---|---|
| **Card** | `Card/card.c`, `card.h` | Reading the name, PAN and expiry; length and shape rules; looking a PAN up in the accounts file | `EN_cardError_t` |
| **Terminal** | `Terminal/terminal.c`, `terminal.h` | The transaction date taken from the OS clock, expiry comparison, amount entry, the ceiling check, and the optional Luhn check | `EN_terminalError_t` |
| **Server** | `Server/server.c`, `server.h` | Account lookup, blocked-account check, balance check, balance write-back, the transaction record | `EN_serverError_t`, `EN_transState_t` |
| **Application** | `Application/app.c`, `app.h` | Order of the calls and the decline messages | — |
| **Entry point** | `main.c` | Calls `appStart()` and prints a footer line | — |

Each header carries one enum, and every function returns that enum rather than a bare integer, so a caller can name the failure instead of comparing against `-1`. The two structs that cross layers — `ST_cardData_t` and `ST_terminalData_t` — are passed as pointers; the server layer keeps the finished transaction in `ST_transaction_t`.

<br/>

<a id="path"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Transaction%20Path&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Transaction Path"/>
</div>

This is the exact order `appStart()` runs, including where it stops:

```mermaid
flowchart TD
    A(["Start"]) --> B["getCardHolderName<br/>20 to 24 characters"]
    B --> C["getCardExpiryDate<br/>MM/YY, five characters"]
    C --> D["getCardPAN<br/>16 to 19 digits"]
    D --> E["getDataCard<br/>PAN lookup in Accounts DB"]
    E -->|found| F["Print welcome, name"]
    E -->|not found| Z1(["WRONG_DATA"])
    F --> G["setMaxAmount 50000"]
    G --> H["getTransactionDate<br/>from the OS clock"]
    H --> I{"isCardExpired"}
    I -->|expired| Z2(["the card is expaird<br/>exit 1"])
    I -->|valid| J["getTransactionAmount"]
    J --> K{"isBelowMaxAmount"}
    K -->|over ceiling| Z3(["exceeded the maximum limit<br/>exit 1"])
    K -->|ok| L{"isValidAccount<br/>PAN in Accounts DB"}
    L -->|missing| Z4(["the Account not found<br/>exit 1"])
    L -->|present| M{"isBlockedAccount<br/>state RUNNING"}
    M -->|blocked| Z5(["the Account is blooked<br/>exit 1"])
    M -->|running| N{"isAmountAvailable<br/>balance greater than amount"}
    N -->|short| Z6(["Your balance is not enough<br/>exit 1"])
    N -->|enough| O["saveTransaction"]
    O --> P["recieveTransactionData<br/>decides and writes back"]
    P --> Q["listSavedTransactionsTest<br/>prints the record"]
    Q --> R(["End"])

    style A fill:#0E7C66,color:#fff
    style R fill:#0E7C66,color:#fff
    style P fill:#14A38B,color:#fff
    style Z1 fill:#B3261E,color:#fff
    style Z2 fill:#B3261E,color:#fff
    style Z3 fill:#B3261E,color:#fff
    style Z4 fill:#B3261E,color:#fff
    style Z5 fill:#B3261E,color:#fff
    style Z6 fill:#B3261E,color:#fff
```

Two details worth knowing before you read the code:

- **The decline happens twice.** `appStart()` checks the expiry, the ceiling, the account, the blocked flag and the balance itself, then calls `recieveTransactionData()`, which runs its own checks again and produces the official `EN_transState_t`. The second pass is the one that matters; the first pass exists to print a friendlier message.
- **Approval is the only path that writes.** `update_balance()` reads the whole accounts table into a temp file with the new balance substituted, then deletes the original and renames the temp file over it. If the delete or the rename fails, the program prints `can't save this transaction` and returns `APPROVED` anyway.

<br/>

<a id="rules"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Validation%20Rules&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Validation Rules"/>
</div>

| # | Rule | Where | Fails with |
|:-:|---|---|---|
| 1 | Name is 20 to 24 characters | `getCardHolderName` | `WRONG_NAME` |
| 2 | Expiry is exactly 5 characters in `MM/YY` shape | `getCardExpiryDate` | `WRONG_EXP_DATE` |
| 3 | PAN is 16 to 19 digits | `getCardPAN` | `WRONG_PAN` |
| 4 | Card is not past its expiry month, compared with the machine date | `isCardExpired` | `EXPIRED_CARD` |
| 5 | Amount is greater than zero | `getTransactionAmount` | `INVALID_AMOUNT` |
| 6 | Amount does not exceed the ceiling | `isBelowMaxAmount` | `EXCEED_MAX_AMOUNT` |
| 7 | PAN exists in the accounts file | `isValidAccount` | `ACCOUNT_NOT_FOUND` |
| 8 | Account state is `RUNNING` | `isBlockedAccount` | `BLOCKED_ACCOUNT` |
| 9 | Balance is greater than the amount | `isAmountAvailable` | `LOW_BALANCE` |

The ceiling is set once in `appStart()` — `setMaxAmount(&TestT, 50000)` — so 50,000 is the largest single transaction the program will consider.

> [!TIP]
> `terminal.c` also contains a full Luhn check with issuer detection (`isValidCardPAN`): it doubles alternating digits, sums them, tests the total against 10 and prints `VISA`, `AMEX` or `MCARD`. It is the optional part of the assignment and the shipped flow does not call it, so an invalid card number that is the right length still passes. Call it from `appStart()` if you want the check.

<br/>

<a id="data"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Two%20Data%20Files&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Two Data Files"/>
</div>

Both files are fixed-width text, read by byte offset rather than by parsing. The names are historical and slightly misleading: **`Accounts DB.txt` holds the card records** (name, PAN, expiry) and **`Transactions DB.txt` holds the account table** (balance, state, PAN). Nothing in the repository is an append-only transaction ledger — the record of the transaction exists only for as long as the console window.

**`Project1/Accounts DB.txt`** — 12 lines, 65 bytes each:

| Bytes | Content | Example |
|---|---|---|
| 0–4 | literal `Name:` | `Name:` |
| 5–28 | cardholder name, space-padded | `Mahmoud mohammed saleh ` |
| 35–53 | PAN, space-padded | `1234567891120010` |
| 60–64 | expiry `MM/YY` | `02/22` |

**`Project1/Transactions DB.txt`** — 12 lines, one per account:

| Bytes | Content | Example |
|---|---|---|
| 0–9 | balance | `958000` |
| 11–20 | state: `RUNNING` or `BLOCKED` | `RUNNING` |
| 22–40 | PAN | `1234567892372001` |

```text
Accounts DB.txt
Name:Mahmoud mohammed saleh  - PAN:1234567891120010    - EX:02/22

Transactions DB.txt
2000      ,BLOCKED   ,1234567891120010
```

> [!WARNING]
> Because the reader slices fixed byte ranges, editing a line in either file with a different amount of padding shifts every field after it and the lookup silently misses. Change a value in place, keep the column widths, and keep the files next to the executable — both are opened by relative name.

<br/>

<a id="codes"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Status%20Codes&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Status Codes"/>
</div>

| Enum | Values | Read by |
|---|---|---|
| `EN_cardError_t` | `CARD_OK`, `WRONG_NAME`, `WRONG_EXP_DATE`, `WRONG_PAN`, `WRONG_DATA` | card layer callers |
| `EN_terminalError_t` | `TERMINAL_OK`, `WRONG_DATE`, `EXPIRED_CARD`, `INVALID_CARD`, `INVALID_AMOUNT`, `EXCEED_MAX_AMOUNT`, `INVALID_MAX_AMOUNT` | terminal layer callers |
| `EN_serverError_t` | `SERVER_OK`, `SAVING_FAILED`, `TRANSACTION_NOT_FOUND`, `ACCOUNT_NOT_FOUND`, `LOW_BALANCE`, `BLOCKED_ACCOUNT` | server layer callers |
| `EN_transState_t` | `APPROVED`, `DECLINED_INSUFFECIENT_FUND`, `DECLINED_STOLEN_CARD`, `FRAUD_CARD`, `INTERNAL_SERVER_ERROR` | the final verdict |
| `EN_accountState_t` | `RUNNING`, `BLOCKED` | stored in `Transactions DB.txt` |

The misspelling in `DECLINED_INSUFFECIENT_FUND` is in the source; it is left alone so the enum stays compatible with the original assignment.

<br/>

<a id="build"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Build&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Build"/>
</div>

### Visual Studio (the intended route)

```bash
git clone https://github.com/Mahmoud976/paymentApplication.git
cd paymentApplication
start Project1.sln          # or open it from Explorer
```

`Ctrl + Shift + B` builds, `Ctrl + F5` runs. The solution is `Project1.sln`; the project is `Project1/Project1.vcxproj` and already lists the four module folders. Build output goes to `Project1/Debug/` or `Project1/x64/Debug/`, which is why the program looks for the two data files **in that output folder** — copy `Accounts DB.txt` and `Transactions DB.txt` next to the `.exe` if the first run prints `can't read card`.

### Any C compiler

The sources are plain C with no Windows-only calls except `gets` and `_CRT_SECURE_NO_WARNINGS`, so a GCC or Clang build works too. `-fcommon` is required: the headers define the shared test structs (`TestC`, `TestT`, `TestS`, `TestDB`) instead of declaring them `extern`, so every object file defines them and a modern GCC refuses to link without the flag.

```bash
cd Project1
cc -std=gnu11 -fcommon -o payment \
  main.c Application/app.c Card/card.c Terminal/terminal.c Server/server.c -lm
./payment
```

Verified with GCC 11.4 on x86-64 Linux: 0 errors, 19 warnings, and the binary runs.

<br/>

<a id="run"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=A%20Recorded%20Run&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="A Recorded Run"/>
</div>

An approved transaction, on the first account in `Accounts DB.txt` (balance 958,000, state `RUNNING`, expiry `13/26`), for 2,000:

```text
$ printf 'Mahmoud mohammed saleh\n13/26\n1234567892372001\n2000\n' | ./payment
enter your name :enter your expierd date:enter your PAN :welcome, Nourhan Elsayed  Saleh
How much money do you want ?
your balance is:956000

################################
Transaction Sequence : 2
Transaction Date     : 31/12/2026
Transaction Amount   : 2000.000000
Transaction State    : RUNNING
Terminal Max Amount  : 50000.000000
Cardholder Name      : Nourhan Elsayed  Saleh
PAN                  : 1234567892372001
Card Expiration Date : 13/26
#################################
***********************************
```

The balance in `Transactions DB.txt` becomes `956000    ,RUNNING   ,1234567892372001`. The prompts run together on one line because the program prints no newline after each prompt; the text above is the real output.

Each decline stops at its own check, with the message from `appStart()`:

| Input | Output | Exit |
|---|---|---|
| card `1234567891120011`, expiry `03/23` | `the card is expaird` | 1 |
| amount 60,000 against the 50,000 ceiling | `You have exceeded the maximum limit` | 1 |
| PAN `9999999999999999`, not in the accounts file | `the Account not found` | 1 |
| amount above the stored balance | `Your balance is not enough` | 1 |

<br/>

<a id="checks"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Checks%20to%20Re-run&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Checks to Re-run"/>
</div>

The original write-up of this project listed these cases as passing when stepped through in the Visual Studio debugger. They are kept here as the checks to repeat on a fresh build, with the return value each one must produce.

| Module | Input | Expected |
|---|---|---|
| Card | valid name, 16-digit PAN, `05/28` | `CARD_OK` |
| Card | name shorter than 20 characters | `WRONG_NAME` |
| Card | PAN of three digits | `WRONG_PAN` |
| Card | expiry without the slash, or six characters | `WRONG_EXP_DATE` |
| Terminal | unexpired card, amount under the ceiling | `TERMINAL_OK` |
| Terminal | card `03/22` against a 2026 machine date | `EXPIRED_CARD` |
| Terminal | amount 15,000 with the ceiling at 10,000 | `EXCEED_MAX_AMOUNT` |
| Server | known PAN, running state, balance above the amount | `SERVER_OK` then `APPROVED` |
| Server | PAN absent from the accounts file | `ACCOUNT_NOT_FOUND` |
| Server | balance below the amount | `LOW_BALANCE` |
| Server | account whose state is `BLOCKED` | `BLOCKED_ACCOUNT` |

<br/>

<a id="limits"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Known%20Limits&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Known Limits"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=0E7C66&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=What+the+code+really+does%2C+including+the+rough+edges" alt="Section subtitle"/>
</div>

<details open>
<summary><b>⚠️ Read this before building</b></summary>

<br/>

| Limit | Detail |
|---|---|
| **`gets()` for the cardholder name** | `getCardHolderName()` reads with `gets()`, which has no length limit, into a 25-byte buffer. Any name longer than 24 bytes overruns it. The length check runs *after* the read. |
| **The typed name is thrown away** | `getDataCard()` copies the name and expiry out of the accounts file over whatever the user typed, so the name prompt only matters for its length check. |
| **Amount is a float, balance is an int** | `searchInTransaction()` parses the balance with `atof`, but `update_balance()` parses it with `atoi` and subtracts a float, so an approved purchase can lose its decimals between the check and the write. |
| **Twelve records, hard-coded** | Every reader loops `for (i = 0; i < 12; i++)`. A thirteenth account is invisible, and a shorter file is read past its end. |
| **Fixed byte offsets** | Fields are read with `memcpy` at byte 5, 35, 60 (accounts) and 0, 11, 22 (balances). Repadding a line breaks the parse without an error. |
| **No PIN, no Luhn in the flow** | `getPin()` is declared and never used; `isValidCardPAN()` is implemented and never called from `appStart()`. |
| **Functions with no return on some paths** | `getDataCard()` and `searchInTransaction()` fall off the end of the function on the file-open-failure path, which is undefined behaviour rather than an error code. |
| **`APPROVED` is printed even if the write failed** | The delete-and-rename step reports failure with a message, then the function returns `APPROVED`. |
| **The "ledger" is not a ledger** | No transaction is appended anywhere. `listSavedTransactionsTest()` prints the in-memory `TestS` and nothing more. |
| **No tests, no CI** | The repository is a Visual Studio solution and a README; there is no test project and no workflow. |

</details>

<br/>

<a id="structure"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Repository%20Layout&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Repository Layout"/>
</div>

```text
paymentApplication/
├── Project1/
│   ├── main.c                 # calls appStart(), prints a footer
│   ├── Application/
│   │   ├── app.c              # the sequence of calls
│   │   └── app.h
│   ├── Card/
│   │   ├── card.c             # name, PAN, expiry capture and lookup
│   │   └── card.h             # ST_cardData_t, EN_cardError_t
│   ├── Terminal/
│   │   ├── terminal.c         # date, ceiling, Luhn
│   │   └── terminal.h         # ST_terminalData_t, EN_terminalError_t
│   ├── Server/
│   │   ├── server.c           # account, balance, write-back
│   │   └── server.h           # ST_transaction_t, both server enums
│   ├── Accounts DB.txt        # 12 card records
│   ├── Transactions DB.txt    # 12 balances and states
│   └── Project1.vcxproj       # source list and build settings
├── Project1.sln               # the solution to open
├── LICENSE                    # MIT
└── README.md
```

<br/>

<a id="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Author&amp;fontSize=34&amp;color=0:0E7C66,100:06231D&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Author"/>
</div>

**Mahmoud Saleh** — embedded systems engineer
[GitHub](https://github.com/Mahmoud976) · [LinkedIn](https://www.linkedin.com/in/mahmoud-m-saleh/)

Licensed under the [MIT License](LICENSE).

<br/>

<div align="center">

<sub>Four layers, nine checks, two text files, and one balance that changes only when every check passes.</sub>

⭐ **If this project is useful to you, a star helps it reach other embedded engineers.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0E7C66,50:0B5C4B,100:06231D&amp;height=120&amp;section=footer" width="100%" alt="footer"/>

</div>
