# Dot Net Runtime 

# 🧠 .NET Runtime আসলে কী? (Simple + Visual Guide)

.NET Runtime হলো একটা **engine** যেটা তোমার C# code কে run করায়।

👉 তুমি code লেখো
👉 Runtime সেটা execute করে

---

# 🍕 Real-Life Example (সবচেয়ে সহজভাবে)

ধরো তুমি একটা pizza order দাও 🍕

* তুমি = Programmer
* Order = C# Code
* Kitchen = .NET Runtime
* Chef = CLR + JIT
* Pizza = Output (Result)

---

# ⚙️ STEP BY STEP (.NET Runtime কিভাবে কাজ করে)

---

## 🔹 STEP 1: Code লেখা

```csharp
Console.WriteLine("Hello");
```

👉 Human readable code

---

## 🔹 STEP 2: Compile Time

👉 C# Compiler কাজ করে:

```
C# Code → IL (Intermediate Language)
```

👉 CPU বুঝে না এখনো

---

## 🔹 STEP 3: App Run

```
dotnet run
```

👉 Runtime start হয়

---

## 🔹 STEP 4: CLR Start

👉 Runtime এর core engine:

✔ Code load
✔ Memory setup
✔ Security check

---

## 🔹 STEP 5: JIT Compilation

```
IL → Machine Code
```

👉 CPU understandable code তৈরি হয়

---

## 🔹 STEP 6: Execution

```
Machine Code → CPU → Output
```

---

## 🔹 STEP 7: Garbage Collection

✔ Unused memory clean
✔ Performance optimize

---

## 🔹 STEP 8: Output

✔ Console / API Response

---

# 🔥 FULL VISUAL FLOW (Important)

```
C# Code
   ↓
Compiler
   ↓
IL Code (.dll/.exe)
   ↓
.NET Runtime (CLR)
   ↓
JIT Compiler
   ↓
Machine Code
   ↓
CPU Execute
   ↓
Output
```

---

# 🌐 ASP.NET CORE REAL FLOW (Bonus)

```
Request
  ↓
Kestrel Server
  ↓
Middleware Pipeline
  ↓
Controller
  ↓
Service Layer
  ↓
Database
  ↓
Response
```

👉 সব কিছু .NET Runtime handle করে

---

# 🧠 INTERVIEW SHORT ANSWER

👉 .NET Runtime হলো এমন একটা execution engine যা:

✔ C# code run করে
✔ IL কে machine code এ convert করে
✔ Memory manage করে
✔ CPU execution handle করে

---

# ❓ INTERVIEW Q&A

### Q1: .NET Runtime কী?

👉 Execution environment যা C# code run করে

### Q2: JIT কী?

👉 IL → Machine Code convert করে runtime এ

### Q3: GC কী করে?

👉 Unused memory clean করে

### Q4: First run slow কেন?

👉 JIT প্রথমবার compile করে

---

# 🚀 FINAL SUMMARY

👉 .NET Runtime = 3 core কাজ:

✔ Code execute
✔ Memory manage
✔ Performance handle

---

# 💡 Pro Tip

যদি এটা clear হয়ে যায়, তাহলে তুমি easily বুঝতে পারবে:

✔ ASP.NET Core internal flow
✔ API performance
✔ Microservice architecture internals
