# Null Safety in Kotlin

## Kyu Zaroori Hai?
Null value pe operation karne se **NullPointerException** aata hai — app crash ho jaata hai.
Kotlin mein null safety compile time pe enforce hoti hai — runtime crash se bachata hai.

---

## Teeno Operators

| Operator | Naam | Kab Use Karein |
|---|---|---|
| `?.` | Safe Call | Code tab execute karo jab object null na ho |
| `?:` | Elvis | Null hone pe default value do |
| `!!` | Not-null Assertion | Compiler ko batao — kabhi null nahi hoga (risky!) |

---

## Real Examples

**`?.` — Safe Call:**
```kotlin
val loginName = getLoginUser()?.name
// agar getLoginUser() null hai — loginName = null (crash nahi)
// agar getLoginUser() null nahi — name return karega
```

**`?:` — Elvis:**
```kotlin
val token = sharedPref.getString(KEY_AUTH_TOKEN, "") ?: ""
// agar getString null return kare — "" use karo
```

**Dono saath — Production pattern:**
```kotlin
val loginName = getLoginUser()?.name ?: "username not available"
// null safe chain — agar kahi bhi null mile toh default do
```

**`!!` — Not-null Assertion (avoid karo):**
```kotlin
val name = user!!.name  // agar user null hai — app crash!
// sirf tab use karo jab 100% sure ho
```

---

## DKScore Real Example

```kotlin
// AppViewModel.kt
fun hasCreditBalanceLessThanFive(): Boolean {
    val credit = appRepository
        .getLoginUserSubscriptionDetails()
        ?.creditBalance        // safe call
    return (credit ?: 0) < 5  // elvis — null ho toh 0
}
```

---

## `null` vs `NullPointerException`

Ye do alag cheezein hain:

| | `null` | `NullPointerException` (NPE) |
|---|---|---|
| Kya hai | Ek **value**: "abhi kuch nahi hai" | Ek **exception** (crash) |
| Kab aata hai | Jab data hi nahi hai (user logged out, API ne field nahi bheji) | Jab `null` value pe kuch call karte ho (`null.length`) |
| Handle kaise | `?.`, `?:`, `if (x != null)`, `when` mein `null ->` | `try/catch` (par asli fix: NPE aane hi mat do) |

```kotlin
val rate: Int? = astrologer?.ratePerMinute

when (rate) {
    null -> "N/A"                  // ✅ null ek value hai, aise check karo
    else -> "₹$rate/min"
}
```

---

## Type System: `String` vs `String?`

```kotlin
var name: String = "Sharma ji"
name = null            // ❌ Compile error: non-null type

var nick: String? = "SJ"
nick = null            // ✅
nick.length            // ❌ Compile error: nullable pe direct call nahi
nick?.length           // ✅ Int? return karega
```
> `String` aur `String?` **alag types** hain. `String`, `String?` ka subtype hai, toh `String` value `String?` mein daal sakte ho, ulta nahi.

---

## `?.let { }`: Null nahi toh Block Chalao

```kotlin
// DKScore — astrologer profile
astrologer?.let {
    tvName.text = it.name
    tvRate.text = "₹${it.ratePerMinute}/min"
}
// astrologer null hai toh poora block skip
```

- `let` ke andar `it` **non-null** hota hai (`Astrologer`, `Astrologer?` nahi).
- Ek se zyada lines null-safe chalani ho toh `?.let` use karo. Ek line ke liye `?.` kaafi hai.

---

## Elvis ke saath `return` / `throw` (Early Exit)

```kotlin
fun startCall(astrologerId: String?) {
    val id = astrologerId ?: return                  // null → function se bahar
    val balance = wallet.balance ?: throw IllegalStateException("Wallet load nahi hua")
    // yahan se id aur balance dono non-null hain (smart cast)
}
```
> Ye kyun compile hota hai? `return` aur `throw` ka type **`Nothing`** hai, aur `Nothing` har type ka subtype hai. Isliye `?: return` kisi bhi type ke saath fit ho jaata hai. (Topic 01 wala `Nothing` concept yahin use hota hai.)

---

## Smart Cast (Null Check ke baad)

`if (x != null)` check ke baad compiler khud `x` ko non-null maan leta hai. Isse **smart cast** kehte hain.

```kotlin
fun showDegree(degree: Double?) {
    if (degree != null) {
        println(degree * 2)     // ✅ yahan degree: Double (non-null)
    }
}
```

**Kab kaam karta hai, kab nahi:**

| Variable | Smart cast? | Kyun |
|---|---|---|
| Local `val` | ✅ | Kabhi nahi badlega |
| Local `var` | ✅ (agar check aur use ke beech koi lambda use na badle) | Compiler poora function dekh sakta hai |
| Class ki `val` (same module, custom getter nahi, `open` nahi) | ✅ | Value fix hai |
| Class ki **`var`** | ❌ | **Mutable property**: check aur use ke beech koi aur thread / function use `null` kar sakta hai |
| Custom getter wali `val` | ❌ | Har access pe nayi value aa sakti hai |

```kotlin
class CallViewModel : ViewModel() {
    var currentAstrologer: Astrologer? = null

    fun showName() {
        if (currentAstrologer != null) {
            println(currentAstrologer.name)   // ❌ Smart cast impossible: mutable property
        }
    }
}
```

**3 fixes:**
```kotlin
// Fix 1: local val copy
val astro = currentAstrologer
if (astro != null) println(astro.name)

// Fix 2: ?.let
currentAstrologer?.let { println(it.name) }

// Fix 3: Elvis early return
val astro = currentAstrologer ?: return
println(astro.name)
```
> ❌ `currentAstrologer!!.name` fix **nahi** hai. Ye sirf error chhupata hai, null aaya toh crash hoga.

---

## `lateinit` vs Nullable (`?`)

| | `lateinit var` | Nullable `var x: T? = null` |
|---|---|---|
| Matlab | "Abhi value nahi hai, use karne se **pehle** pakka set hogi" | "Value ho bhi sakti hai, nahi bhi" |
| Har jagah null check | ❌ Nahi chahiye | ✅ Chahiye (`?.`, `?:`) |
| Set hone se pehle access | `UninitializedPropertyAccessException` | `null` milta hai (crash nahi) |
| Allowed types | Sirf non-null, **non-primitive** (`Int`, `Boolean`, `Double` pe nahi chalega) | Koi bhi type |
| `val` ke saath | ❌ Sirf `var` | ✅ |
| Check | `::adapter.isInitialized` | `x != null` |

```kotlin
// DKScore — Fragment / Activity
@Inject lateinit var analytics: AnalyticsHelper     // Hilt inject karega
private lateinit var astrologerAdapter: AstrologerAdapter   // onViewCreated mein banega

// Value sach mein absent ho sakti hai → nullable
private var selectedAstrologer: Astrologer? = null
```

**Kab kya:** lifecycle mein pakka pehle set hoti hai (DI, `onCreate`) → `lateinit`. Value ka na hona bhi valid state hai → nullable.

**Fragment ViewBinding pattern (nullable + backing property):**
```kotlin
private var _binding: FragmentWalletBinding? = null
private val binding get() = _binding!!     // har access pe _binding padhega

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null                        // view destroy → memory leak se bachao
}
```
> Yahan `lateinit` nahi use karte, kyunki `onDestroyView` mein binding ko wapas `null` karna padta hai. `lateinit` ko `null` assign nahi kar sakte.

---

## Safe Cast `as?`

```kotlin
val astro = item as Astrologer       // item Astrologer nahi hai → ClassCastException crash
val astro = item as? Astrologer      // item Astrologer nahi hai → null (crash nahi)

val name = (item as? Astrologer)?.name ?: "Unknown"
```

---

## Platform Types (`String!`): Java se aaya Null

Java code mein nullability ki information nahi hoti (jab tak `@Nullable` / `@NonNull` annotation na ho). Kotlin aise types ko **platform type** `String!` maanta hai: "ho sakta hai null ho, tum decide karo".

```kotlin
// Java SDK method: public String getDeviceId() { ... }  ← annotation nahi
val id: String = sdk.deviceId      // Java ne null diya → isi line pe crash ("must not be null")
val id: String? = sdk.deviceId     // ✅ safe, aage null handle karo
```

**⚠️ Gson + Retrofit trap (real project bug):**
```kotlin
data class AstrologerDto(val name: String, val rate: Int)
// API ne JSON mein "name" bheja hi nahi
```
Gson Kotlin ke constructor ko bypass karke object banata hai, toh non-null `name` mein bhi `null` aa jaata hai. Crash baad mein aata hai, jahan `name.length` use hota hai, aur debug karna mushkil hota hai.

**Fix:** API DTO ki fields nullable rakho (`val name: String?`) aur mapping ke waqt default do, ya Moshi / kotlinx.serialization use karo, jo Kotlin nullability respect karte hain.

---

## Useful Helpers

| Function | Kya karta hai | Example |
|---|---|---|
| `requireNotNull(x) { "msg" }` | Null → `IllegalArgumentException`; warna non-null value | Function arguments check |
| `checkNotNull(x) { "msg" }` | Null → `IllegalStateException` | Object ki state check |
| `list.filterNotNull()` | `List<T?>` → `List<T>` | `degrees.filterNotNull()` |
| `list.mapNotNull { }` | Map karo, null results hata do | `ids.mapNotNull { repo.find(it) }` |
| `str.orEmpty()` | `null` → `""` | `user?.name.orEmpty()` |
| `str.isNullOrEmpty()` / `isNullOrBlank()` | null ya empty check ek saath | `if (token.isNullOrEmpty()) logout()` |

---

## Kotlin mein NPE Kab Aa Sakta Hai? (Trick Question)

"Kotlin null-safe hai" ka matlab ye nahi ki NPE kabhi nahi aayega:

1. **`!!`** null value pe
2. **Java interop / platform types**: Java ne `null` diya aur Kotlin mein non-null type mein rakha
3. **Gson** jaisi libraries jo constructor bypass karti hain
4. Khud `throw NullPointerException()` likha ho
5. **Init order**: constructor / `init` block mein `open` function call kiya, jo subclass ki abhi initialize na hui property use kare

> ⚠️ `lateinit` property set hone se pehle access karo toh NPE **nahi**, `UninitializedPropertyAccessException` aata hai.

---

## Gotchas (Meri Galtiyan)

**1. `null` ko exception samjha (15 Nov)**
```kotlin
// GALAT
when (value) {
    is NullPointerException -> "N/A"
}

// SAHI
when (value) {
    null -> "N/A"
}
```

**2. Class `var` pe smart cast ko "compile hoga" bola (17 Nov), phir "idk" (22 Nov)**
> Class ki `var` property mutable hai, check ke baad bhi badal sakti hai, toh compiler smart cast nahi karta. Fix: local `val` copy, `?.let`, ya `?: return`. `!!` fix nahi hai.

**3. `!!` ko fix samajhna**
> `!!` compiler error hata deta hai, par null aaya toh runtime crash hoga. Interview mein `!!` ko fix bologe toh red flag hai.

---

## Common Interview Questions

**Q: Kotlin null safety kaise kaam karti hai?**
> Type system mein `String` aur `String?` alag types hain. Non-null type mein `null` assign karna, ya nullable pe direct method call karna, compile time pe error deta hai. Isliye NPE wala bug runtime se compile time pe aa jaata hai.

**Q: `lateinit` aur nullable mein kya choose karoge?**
> Agar value lifecycle mein use se pehle pakka set hogi, jaise Hilt injection ya `onViewCreated` mein adapter, toh `lateinit`, taaki har jagah null check na likhna pade. Agar value ka na hona bhi valid state hai, jaise selected astrologer, toh nullable. `lateinit` primitive types (`Int`) aur `val` pe nahi chalta.

**Q: Smart cast class property pe kyun fail hota hai?**
> Class ki `var` property mutable hai. `null` check aur use ke beech koi aur thread ya function use `null` kar sakta hai, toh compiler guarantee nahi de sakta. Local `val` copy, `?.let`, ya `?: return` se fix karta hoon.

**Q: Kotlin mein NPE aa sakta hai?**
> Haan: `!!` se, Java interop ke platform types se, Gson jaisi libraries se jo constructor bypass karti hain, aur init order issues se. Isliye Java SDK se aayi values ko main nullable treat karta hoon aur API DTOs ki fields nullable rakhta hoon.

---

## Interview Mein Bolna
> *"Kotlin mein null safety compile time pe handle hoti hai. `?.` safe call use karta hoon jab object nullable ho, `?:` se default value deta hoon, aur `!!` se bachta hoon kyunki woh runtime crash ka risk hai."*

> *"Kotlin mein `String` aur `String?` alag types hain, toh null ka handling compile time pe enforce hota hai. Multi-line kaam ke liye `?.let`, early exit ke liye `?: return` ya `?: throw` use karta hoon. Ye isliye chalta hai kyunki `return`/`throw` ka type `Nothing` hai. Class ki `var` property pe smart cast nahi hota kyunki woh beech mein badal sakti hai, toh local `val` copy leta hoon. Jo value use se pehle pakka set hogi, jaise Hilt dependencies, uske liye `lateinit`, aur jo sach mein absent ho sakti hai uske liye nullable. Kotlin mein bhi NPE aa sakta hai: `!!`, Java platform types aur Gson se. Isliye API DTOs ki fields nullable rakhta hoon."*
