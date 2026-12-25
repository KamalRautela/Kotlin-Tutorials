# Control Flow in Kotlin

Kotlin mein `if` aur `when` dono **expression** hain: value return karte hain. Java ka `switch` aur ternary (`? :`) yahan nahi hain, unki jagah yahi do kaam karte hain.

---

## if/else vs when: Kab Kya Use Karein

| Situation | Use Karein |
|---|---|
| Simple ek condition | Direct return ya `if/else` |
| Do values mein se ek chunni hai (ternary jaisa) | `if (...) a else b` |
| Ek value ke multiple cases (`1, 2`, range, type) | `when (value)` |
| Alag-alag conditions ki chain (`>=`, `&&`) | `when { }` (bina subject) |
| Enum / Sealed class handle karna ho | `when`: compiler sab cases ensure karta hai |

---

## if/else: Expression Hai Kotlin Mein

### Value assign karna (ternary ki jagah)

```kotlin
// Java:   String label = balance > 0 ? "Recharge" : "Add Money";
// Kotlin:
val label = if (balance > 0) "Recharge" else "Add Money"
```

### Block ho toh last line value hoti hai

```kotlin
val chargePaise = if (minutes > 0) {
    println("Billing start")
    minutes * ratePaise        // ✅ last expression = value
} else {
    0L                         // minutes = 0 → genuinely 0 charge (valid case)
}
```

### Expression mein `else` zaroori hai

```kotlin
val label = if (balance > 0) "Recharge"   // ❌ Compile error:
// 'if' must have both main and 'else' branches if used as an expression
```

Statement (sirf kaam karna, value nahi lena) mein `else` optional hai:

```kotlin
if (balance <= 0) showRechargeDialog()     // ✅ statement, else nahi chahiye
```

### Boolean return seedha likho

```kotlin
// Java style: verbose
if (status.isNullOrEmpty() || status == "0") {
    return true
} else {
    return false
}

// Kotlin style: condition khud Boolean hai
return status.isNullOrEmpty() || status == "0"
```

> **Kotlin mein ternary kyun nahi?** Kyunki `if` khud expression hai. Alag operator rakhne ki zaroorat nahi, aur `? :` Kotlin mein Elvis (`?:`) se confuse hota.

---

## when: Saari Forms

### 1. Multiple values, range, `!in`

```kotlin
fun callTimerLabel(minutes: Int): String = when (minutes) {
    0 -> "Call shuru"
    1, 2 -> "Free minutes chal rahe hain"    // multiple values, comma se
    in 3..30 -> "Normal call"                // range: 3 aur 30 dono include
    !in 0..120 -> "Invalid duration"         // range ke bahar (negative ya 120+)
    else -> "Long call"                      // 31..120
}
```

> `3..30` dono end include karta hai. End exclude karna ho toh `0..<100` (Kotlin 1.9+) ya `0 until 100`.

### 2. Type check (`is`) + smart cast

```kotlin
val data: Any = 42
when (data) {
    is String -> println("String, length ${data.length}")   // smart cast to String
    is Int -> println("Int, double = ${data * 2}")           // smart cast to Int
    else -> println("Unknown type")
}
```

### 3. Bina subject (`when { }`): if-else-if chain ki jagah

```kotlin
fun walletBanner(balancePaise: Long): String = when {
    balancePaise <= 0L -> "Wallet empty, recharge karo"
    balancePaise < 10_000L -> "Low balance (₹100 se kam)"
    else -> "Balance OK"
}
```

> Har branch ek **Boolean condition** hai. Pehli `true` wali branch chalti hai, baaki skip.

### 4. Enum ke saath

```kotlin
enum class AstrologerStatus { ONLINE, BUSY, OFFLINE }

fun callButtonText(status: AstrologerStatus): String = when (status) {
    AstrologerStatus.ONLINE -> "Call Now"
    AstrologerStatus.BUSY -> "Join Waitlist"
    AstrologerStatus.OFFLINE -> "Notify Me"
    // else nahi: teeno cases cover hain
}
```

### 5. Sealed class ke saath (DKScore pattern: API Status)

```kotlin
sealed class Status {
    data object Loading : Status()                                // Kotlin 1.9+
    data class Success(val data: String, val code: Int) : Status()
    data class Failure(val message: String, val code: Int) : Status()
}

fun render(status: Status) {
    when (status) {
        Status.Loading -> println("Loading")                      // object: `is` ki zaroorat nahi
        is Status.Success -> println("Success: ${status.data}")   // smart cast
        is Status.Failure -> println("Error: ${status.message}")
        // else nahi likha: compiler ensure karta hai sab cases handle hon
    }
}
```

### Value assign karna

```kotlin
val message = when (status) {
    Status.Loading -> "Loading..."
    is Status.Success -> "Data loaded"
    is Status.Failure -> "Something went wrong"
}
```

---

## `object` vs `data object` (Sealed class ke andar)

```kotlin
object Loading : Status()        // println(Loading) → Status$Loading@1b6d3586 😕
data object Loading : Status()   // println(Loading) → Loading ✅
```

| | `object` | `data object` (Kotlin 1.9+) |
|---|---|---|
| `toString()` | Class name + hash code | Sirf naam (`Loading`) |
| Logs / debugging | Padhne mein mushkil | Saaf |
| `equals` / `hashCode` | Default | Proper (data class jaisa) |

> 2026 mein sealed class ke andar state objects ke liye `data object` hi standard hai.

---

## Exhaustive `when`: Kab Zaroori Hai?

**Exhaustive** = har possible case cover hona (ya `else` hona).

| `when` kaise use hua | Subject | Sab cases / `else` zaroori? |
|---|---|---|
| **Expression** (value assign / return) | Koi bhi | ✅ Hamesha |
| **Statement** (sirf kaam karna) | Sealed / Enum / `Boolean` | ✅ Haan (**Kotlin 1.7+**, pehle sirf warning thi) |
| **Statement** | `Int`, `String`, `Any` etc. | ❌ Nahi |

**Sealed aur Enum ka rule SAME hai:** sab cases cover kiye → `else` nahi chahiye. Ek bhi chhoota → `else` likho, warna compile error.

### Sealed class pe `else` kyun nahi likhna chahiye ⭐

```kotlin
// Kal kisi ne add kiya:
data object Retry : Status()

// ❌ else likha tha → compiler chup, Retry chupchap "Unknown" mein gaya (silent bug)
when (status) {
    is Status.Success -> ...
    else -> showUnknown()
}

// ✅ else nahi likha → har `when` pe compile error: "add 'Retry' branch"
// Developer koi jagah bhool hi nahi sakta
```

> `else` = compiler ki safety net hata dena. Sealed class ka poora fayda tabhi hai jab `else` na ho.

---

## when vs Java `switch`

| | Java `switch` (classic) | Kotlin `when` |
|---|---|---|
| Fall-through | ✅ Hota hai (`break` bhool gaye toh bug) | ❌ Nahi hota, `break` likhna hi nahi |
| Expression | ❌ (Java 14 ke arrow switch se pehle) | ✅ Value return karta hai |
| Subject type | int, String, enum | Koi bhi type, ya bina subject |
| Conditions | Sirf constant values | Range (`in`), type (`is`), koi bhi Boolean |
| Exhaustive check | ❌ | ✅ Sealed / Enum / `Boolean` pe |

---

## `when` mein Smart Cast + Subject Capture

Smart cast tabhi chalta hai jab compiler sure ho ki value beech mein nahi badlegi (Topic 03 wala rule).

```kotlin
class CallViewModel {
    var status: Status = Status.Loading      // class ki mutable property

    fun render() {
        when (status) {
            is Status.Success -> println(status.data)   // ❌ Compile error:
            // Smart cast impossible: 'status' is a mutable property
            // that could have been changed by this time
            else -> {}
        }
    }
}
```

**Fix: subject ko `val` mein capture karo (Kotlin 1.3+)**

```kotlin
fun render() {
    when (val s = status) {                      // s = local val, badal nahi sakta
        Status.Loading -> println("Loading")
        is Status.Success -> println(s.data)     // ✅ smart cast
        is Status.Failure -> println(s.message)
    }
    // s ka scope sirf when ke andar: bahar use nahi ho sakta (clean)
}
```

---

## Guard Conditions (Kotlin 2.2+, Bonus)

Branch ke type check ke saath extra condition `if` se:

```kotlin
when (status) {
    Status.Loading -> showLoader()
    is Status.Success -> showData(status.data)
    is Status.Failure if status.code == 401 -> logout()      // guard
    is Status.Failure -> showError(status.message)
}
```

> Pehle iske liye `Failure` branch ke andar nested `if` likhna padta tha. Guard sirf subject wale `when (x)` mein chalta hai.

---

## Key Points

1. **`if` aur `when` dono expression hain**: value return kar sakte hain. Isliye Kotlin mein ternary nahi hai.
2. **Expression ke roop mein `else` / sab cases zaroori**: `if` mein `else`, `when` mein exhaustive.
3. **Sealed / Enum / `Boolean` pe `when` statement bhi exhaustive hona chahiye** (Kotlin 1.7+). Dono ka rule same hai.
4. **Sealed class pe `else` avoid karo**: naya subclass aane pe compile error milega, silent bug nahi.
5. **Branch order matter karta hai**: pehli matching branch jeetti hai, fall-through nahi.
6. **Smart cast `when` branches mein bhi** wahi rule follow karta hai. Class `var` property ho toh `when (val s = ...)`.
7. **Sealed class mein `data object`** use karo (Kotlin 1.9+).

---

## Gotchas (Galtiyan jo hoti hain)

**1. Branch order galat: sabko "C" grade**

```kotlin
// ❌ GALAT: 85 bhi pehli branch (>= 55) mein chala gaya
val grade = when {
    score >= 55 -> "C"
    score >= 70 -> "B"
    score >= 85 -> "A"
    else -> "D"
}

// ✅ SAHI: sabse strict condition pehle
val grade = when {
    score >= 85 -> "A"
    score >= 70 -> "B"
    score >= 55 -> "C"
    else -> "D"
}
```

**2. `null` value ko Exception samajhna** (15 Nov wali galti)

```kotlin
val rate: Int? = null

// ❌ GALAT: null koi exception nahi hai, yeh branch kabhi match nahi hogi
when (rate) {
    is NullPointerException -> "N/A"     // compile error bhi: Int? kabhi NPE nahi ho sakta
}

// ✅ SAHI: null ek value hai, use seedha match karo
val text = when (rate) {
    null -> "N/A"
    else -> "₹$rate/min"                  // smart cast to Int
}
```

**3. `else` se critical value ko default dena** (Topic 03 wala early-return pattern)

```kotlin
// ❌ GALAT: unknown plan pe rate 0 → free call (silent bug)
val ratePaise = when (plan) {
    "basic" -> 1_000L
    "premium" -> 2_500L
    else -> 0L
}

// ✅ SAHI: unknown critical value pe ruk jao
val ratePaise = when (plan) {
    "basic" -> 1_000L
    "premium" -> 2_500L
    else -> throw IllegalArgumentException("Unknown plan: $plan")   // Nothing type, kisi bhi type mein fit
}
```

**4. Branches ke alag types → `Any` ban jaata hai**

```kotlin
val result = when (code) {
    200 -> "OK"
    else -> 0          // ⚠️ result ka type Any ho gaya (String aur Int ka common supertype)
}
```

**5. Sealed class pe `else` likh dena**: upar dekho, naya subclass silently `else` mein chala jaata hai.

---

## Common Interview Questions

**Q: Kotlin mein ternary operator kyun nahi hai?**
> Kyunki `if` khud expression hai: `val x = if (a > b) a else b`. Alag operator ki zaroorat nahi, aur `? :` Elvis operator `?:` se confuse hota.

**Q: `when` aur Java `switch` mein kya farak hai?**
> `when` mein fall-through nahi hota, `break` nahi likhna padta. Yeh expression hai (value return karta hai), kisi bhi type pe chalta hai, range (`in`), type check (`is`) aur bina subject ke Boolean conditions bhi le sakta hai. Sealed/enum ke saath compiler exhaustiveness check karta hai.

**Q: Exhaustive `when` kya hai? Kab zaroori hai?**
> Har possible case cover hona ya `else` hona. Expression mein hamesha zaroori. Statement mein sirf jab subject sealed class, enum ya `Boolean` ho (Kotlin 1.7 se).

**Q: Sealed class ke `when` mein `else` kyun nahi likhna chahiye?**
> Agar kal naya subclass add hua toh `else` hone pe compiler chup rahega aur naya case silently `else` mein chala jaayega. `else` nahi hai toh har `when` pe compile error aayega, koi jagah miss nahi hogi. Bug runtime se compile time pe aa jaata hai.

**Q: Sealed class ke `when` branch mein `status.data` access karte hue error aaya: "Smart cast impossible". Kyun?**
> `status` class ki `var` property hai, check aur use ke beech koi doosra thread ya function use badal sakta hai. Fix: `when (val s = status)`, local `val` mein capture karo, phir `s.data`.

**Q: `object` vs `data object`?**
> Dono singleton hain. `data object` (Kotlin 1.9+) ka `toString()` sirf naam deta hai (`Loading`), `object` class name + hash deta hai. Sealed class states ke liye logs mein `data object` saaf dikhta hai.

**Q: `when` bina argument ke kab use karte ho?**
> Jab alag-alag conditions check karni ho (`balance <= 0`, `balance < 100`), ek value ke fixed cases nahi. Yeh if-else-if chain ka readable version hai.

---

## Interview Mein Bolna

> *"Kotlin mein `if` aur `when` dono expressions hain, isliye ternary operator ki zaroorat nahi padti. Multiple cases ke liye main `when` use karta hoon: yeh Java `switch` se better hai kyunki fall-through nahi hota, ranges aur type checks support karta hai, aur value return karta hai. Sabse bada fayda sealed class ke saath hai: jaise DKScore mein API `Status` ke liye `Loading`, `Success`, `Failure`. Main `when` mein `else` nahi likhta, taaki kal koi naya state add ho toh compiler har jagah error de aur koi case miss na ho. Matlab bug runtime ki jagah compile time pe pakda jaata hai. Agar subject class ki `var` property ho toh smart cast ke liye `when (val s = status)` use karta hoon."*
