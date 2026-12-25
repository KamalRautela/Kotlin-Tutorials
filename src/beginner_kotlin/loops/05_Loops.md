# Loops in Kotlin

## Types of Loops

| Loop | Kab Use Karein |
|---|---|
| `for` | Range ya collection iterate karna, break/continue chahiye |
| `while` | Condition true hone tak chalao |
| `do-while` | Kam se kam ek baar execute karna ho |
| `forEach` | Collection iterate karna, clean code chahiye |
| `forEachIndexed` | Collection iterate karna + index bhi chahiye |

---

## for Loop — Java se Alag

```kotlin
// Java style — Kotlin mein nahi hota
for (int i = 0; i < 9; i++) { }

// Kotlin style — range
for (id in 1..9) { }           // 1 to 9 (9 included)
for (id in 1 until 9) { }      // 1 to 8 (9 excluded)
for (id in 1..<9) { }          // same as until — Kotlin 1.9+ modern syntax
for (id in 9 downTo 1) { }     // 9 to 1
for (id in 1..9 step 2) { }    // 1,3,5,7,9
for (id in 9 downTo 1 step 3) { } // 9,6,3

// Collection iterate
for (planet in planetList) { }

// Index ke saath
for ((index, planet) in planetList.withIndex()) { }
for (i in planetList.indices) { }   // 0..lastIndex — "size - 1" khud likhne ki zaroorat nahi
```

### ⚠️ `9..1` empty range hai

```kotlin
for (i in 9..1) println(i)   // kuch print nahi hoga — loop chalega hi nahi
for (i in 9 downTo 1) println(i)   // 9 8 7 ... 1 ✅
```
`..` hamesha **chhote se bade** ki taraf jaata hai. Ulta chalana ho toh `downTo`. Crash nahi, **silent bug** — loop chupchaap skip ho jaata hai.

`step` hamesha **positive** hona chahiye — `step -1` / `step 0` → `IllegalArgumentException`.

### `repeat(n)` — sirf "n baar" karna ho

```kotlin
repeat(3) { attempt ->        // attempt = 0, 1, 2
    println("Retry #${attempt + 1}")
}
```
Jab collection nahi, sirf ginti chahiye — `for (i in 0 until 3)` se zyada readable.

### Performance (interview nugget)

`for (i in 1..n)` compiler ek simple counter loop bana deta hai — **koi Range object create nahi hota**. `forEach` `inline` function hai — lambda ka object nahi banta, code seedha copy hota hai. Isliye dono fast hain.

---

## while — Retry Logic

```kotlin
// DKScore pattern — API retry
var retryCount = 0
while (retryCount < 3) {
    val response = apiCall()
    if (response.isSuccessful) break
    retryCount++
}
```

## do-while — Pehle Execute, Phir Check

```kotlin
var i = 0
do {
    println(i)
    i++
} while (i < 5)
// Atleast ek baar chalega chahe condition false ho
```

---

## forEach — Clean Iteration

```kotlin
// Basic
planetList.forEach { planet ->
    println(planet.name)
}

// Index ke saath
planetList.forEachIndexed { index, planet ->
    println("$index -> ${planet.name}")
}

// DKScore — NetworkHelper.kt — Map iterate
requestParams.forEach { (key, value) ->
    add(key, value)  // destructuring directly
}
```

---

## for vs forEach — Kab Kya

| Situation | Use Karein |
|---|---|
| Simple iteration | `forEach` |
| Index chahiye | `forEachIndexed` |
| Break/continue karna ho | `for` loop |
| Map iterate karna | `forEach { (key, value) }` |
| Transformation + null filter | `mapNotNull` |

**Important:** `forEach` mein `break`/`continue` nahi hota — yahi `for` loop se biggest difference hai.
(Kotlin 2.2+ mein `forEach` ke andar `break`/`continue` likh sakte ho **sirf tab** jab bahar koi `for`/`while` loop ho — woh us **bahar wale loop** ko todta hai, `forEach` ko nahi.)

---

## `forEach` ke andar `return` — sabse bada trap ⚠️

`forEach` `inline` function hai, isliye uske lambda mein plain `return` **poore function se** return kar deta hai (non-local return) — sirf us item se nahi.

```kotlin
fun showOnlineAstrologers(list: List<Astrologer>) {
    list.forEach { astro ->
        if (!astro.isOnline) return      // ❌ pehla offline mila → POORA function khatam
        println(astro.name)
    }
    println("List done")                 // yeh kabhi print nahi hoga agar koi offline hai
}
```

| Likha | Kya hota hai | `for` loop mein barabar |
|---|---|---|
| `return` | Poore function se bahar (non-local return) | `return` |
| `return@forEach` | Sirf yeh item skip, agla item chalta hai | `continue` |
| `forEach` poora rokna | Possible nahi | `break` |

```kotlin
// ✅ Fix 1 — item skip
list.forEach { astro ->
    if (!astro.isOnline) return@forEach   // continue jaisa
    println(astro.name)
}

// ✅ Fix 2 — sahi tool use karo
list.filter { it.isOnline }.forEach { println(it.name) }

// ✅ Pehla match chahiye toh loop hi mat likho
val firstOnline = list.firstOrNull { it.isOnline }
```

**Rule:** early stop chahiye → `for` + `break`, ya `firstOrNull { }` / `any { }` / `takeWhile { }`.

---

## Labeled `break@outer` — Nested loop se bahar

Plain `break` sirf **andar wale** loop ko todta hai. Dono loop se bahar nikalna ho toh label:

```kotlin
// Kundali: kisi bhi house mein Rahu mila → search band
outer@ for (house in houses) {
    for (planet in house.planets) {
        if (planet.name == "Rahu") {
            println("Rahu in house ${house.number}")
            break@outer          // dono loop khatam
        }
    }
}
```
`continue@outer` → andar ka loop chhod ke bahar wale loop ka **agla item**.

---

## Loop ke andar list modify karna → `ConcurrentModificationException` ⚠️

```kotlin
val callHistory = mutableListOf(call1, call2, call3)

// ❌ Crash — iterate karte waqt list se remove
for (call in callHistory) {
    if (call.durationSec < 10) callHistory.remove(call)   // ConcurrentModificationException
}

// ✅ Fix 1 — Kotlin stdlib
callHistory.removeAll { it.durationSec < 10 }

// ✅ Fix 2 — nayi list (immutable approach, ViewModel/StateFlow ke liye best)
val validCalls = callHistory.filter { it.durationSec >= 10 }
```
**Kyun:** `for (x in list)` andar se `Iterator` use karta hai. List ka size badla → iterator ko pata chalta hai ki list uske peeche badli → exception.

---

## DKScore Real Example

```kotlin
// KundaliPlanetInformation.kt
// for loop ki jagah mapNotNull — null values auto filter
(1..9).mapNotNull { id ->
    kundaliPlanets[id.toString()]
}
```

---

## Interview Mein Bolna
> *"Simple iteration ke liye `forEach` use karta hoon — clean aur readable hai. Jab `break`/`continue` chahiye toh `for` loop. Transformation + null filtering ke liye `mapNotNull` use karta hoon — jaise DKScore mein planets iterate karte waqt."*

---

## Gotchas

| # | Galti | Kya hota hai | Sahi |
|---|---|---|---|
| 1 | `forEach { if (x) return }` | Poora function return (non-local) | `return@forEach` ya `filter` |
| 2 | `forEach` mein early stop chahiye | Possible nahi | `for` + `break` / `firstOrNull { }` |
| 3 | `for (i in 9..1)` | Empty range, loop chalta hi nahi (silent) | `9 downTo 1` |
| 4 | `for (i in 0..list.size)` | Last index pe `IndexOutOfBoundsException` | `list.indices` / `0 until list.size` |
| 5 | Loop mein `list.remove()` | `ConcurrentModificationException` | `removeAll { }` / `filter { }` |
| 6 | Nested loop mein plain `break` | Sirf andar ka loop tootta hai | `break@outer` |
| 7 | `step -1` | `IllegalArgumentException` | `downTo` (+ positive `step`) |

---

## Interview Questions

1. **`for` vs `forEach` — kab kaunsa?** → Simple iteration `forEach`; `break`/`continue` / early stop chahiye → `for`.
2. **`forEach` ke andar `return` kya karta hai?** → Non-local return: poore function se bahar (kyunki `forEach` inline hai). Item skip ke liye `return@forEach`.
3. **Nested loop se ek saath bahar kaise niklein?** → Label: `outer@ for` + `break@outer`.
4. **`until` / `..<` vs `..`?** → `..` end include, `until` / `..<` end exclude. Ulta: `downTo`.
5. **Loop mein list se item hataya, crash kyun?** → Iterator `ConcurrentModificationException`; fix `removeAll { }` ya `filter`.
6. **`for (i in 1..n)` mein Range object banta hai?** → Nahi, compiler simple counter loop banata hai.
7. **`while` vs `do-while`?** → `do-while` kam se kam ek baar chalta hai (condition baad mein check).
