# 📘 KotlinFundamental

A structured Kotlin learning project covering both **Kotlin Fundamentals** and **Advanced Kotlin** concepts through well-organized `.kt` source files and detailed Markdown documentation.

---

## 🛠️ Prerequisites — Open in IntelliJ IDEA

> **⚠️ Important:** This project is designed to be opened and run in **[IntelliJ IDEA](https://www.jetbrains.com/idea/)**.  
> It will **not** work correctly with VS Code, Android Studio alone, or a plain text editor.

### Steps to Open the Project:
1. Download and install **[IntelliJ IDEA](https://www.jetbrains.com/idea/download/)** (Community Edition is free).
2. Open IntelliJ IDEA.
3. Click **File → Open**.
4. Navigate to the `KotlinFundamental` folder and select it.
5. Click **OK** — IntelliJ will detect the project structure automatically.
6. Wait for indexing to complete.
7. Navigate to any `.kt` file in `src/` and click the **▶ Run** button (green play icon) next to the `main()` function to execute it.

---

## 📁 Project Structure

```
KotlinFundamental/
├── src/
│   ├── kotlinfundamentals/       # Kotlin Basics — individual .kt files (A to X)
│   ├── advancedkotlin/           # Advanced Kotlin — topic folders with .kt files
│   ├── Kotlin_Fundamentals.md    # Full notes for Kotlin Basics
│   └── Advanced_Kotlin.md        # Full notes for Advanced Kotlin
└── README.md
```

---

## 📚 What's Inside

### 🟢 Kotlin Fundamentals (`src/kotlinfundamentals/`)

Each file is prefixed with a letter to indicate the learning order:

| File | Topic |
|------|-------|
| `AHelloWorld.kt` | Hello World |
| `BValVarDataType.kt` | Variables, `val`, `var`, Data Types |
| `CArithmeticOperators.kt` | Arithmetic Operators |
| `DComparisonOperators.kt` | Comparison Operators |
| `ELogicalOperators.kt` | Logical Operators |
| `FConsoleInput.kt` | Reading Console Input |
| `GNullabilityAndNullSafeOperators.kt` | Null Safety, `?.`, `!!`, `?:` |
| `HIfConditions.kt` | `if` / `else` Conditions |
| `IWhenExpression.kt` | `when` Expression |
| `JExceptionsAndTryCatch.kt` | Exception Handling |
| `KArrays.kt` | Arrays |
| `LLoops.kt` | Loops (`for`, `while`, `do-while`) |
| `MNormalFunctions.kt` | Functions |
| `NExtensionFunctions.kt` | Extension Functions |
| `OFunctionOverloading.kt` | Function Overloading |
| `PLambdaFunctions.kt` | Lambda Functions |
| `QNormalClassAndDataClass.kt` | Classes & Data Classes |
| `RInterfaces.kt` | Interfaces |
| `SAbstractClasses.kt` | Abstract Classes |
| `TSealedInterfaceAndSealedClass.kt` | Sealed Classes & Interfaces |
| `UEnumClasses.kt` | Enum Classes |
| `VSingletonsOrObjectClass.kt` | Singletons / Object Classes |
| `WVisibilityModifiers.kt` | Visibility Modifiers |
| `XGenerics.kt` | Generics |

---

### 🔵 Advanced Kotlin (`src/advancedkotlin/`)

Each topic has its own folder containing a dedicated `.kt` file:

| Folder | Topic |
|--------|-------|
| `aclassandobject/` | Class & Object |
| `bgettersandsetters/` | Getters & Setters |
| `cvisibilitymodifier/` | Visibility Modifiers |
| `dprimarysecondaryconstructorandinitblock/` | Constructors & `init` Block |
| `einheritance/` | Inheritance |
| `fabstraction/` | Abstraction |
| `ginterface/` | Interfaces |
| `hobjectexpressionandanonymousinnerclass/` | Object Expressions & Anonymous Classes |
| `idelegation/` | Delegation |
| `jdelegatingproperty/` | Delegating Properties |
| `kstandarddelegation/` | Standard Delegation (`lazy`, `observable`) |
| `lsingleton/` | Singleton Pattern |
| `mgenerics/` | Generics |
| `nnestedclass/` | Nested Classes |
| `odataclass/` | Data Classes |
| `penums/` | Enums |
| `qsealedclass/` | Sealed Classes |
| `rextensionfunction/` | Extension Functions |
| `sscopefunctionletrunwithapplyalso/` | Scope Functions (`let`, `run`, `with`, `apply`, `also`) |
| `tcollectionlistsetmap/` | Collections — List, Set, Map |
| `uexceptionhandling/` | Exception Handling |

---

## 📖 Markdown Notes

The `src/` folder also includes two detailed Markdown reference files:

- **`Kotlin_Fundamentals.md`** — Complete notes covering all fundamentals topics.
- **`Advanced_Kotlin.md`** — Complete notes covering all advanced topics.

These can be read directly in IntelliJ IDEA or any Markdown viewer.

---

## ▶️ How to Run a File

1. Open any `.kt` file from the `src/` folder.
2. Locate the `fun main()` function.
3. Click the **green ▶ play button** on the left gutter (line number area).
4. Select **Run 'FileName'** from the popup.
5. Output will appear in the **Run** panel at the bottom.

---

## 🎯 Who Is This For?

- Developers **new to Kotlin** who want a structured, code-first approach.
- Developers coming from **Java, Python, or Swift** transitioning to Kotlin.
- Anyone preparing for **Android development** who needs a solid Kotlin foundation.

---

## 📜 License

This project is for **educational purposes**. Feel free to use, learn from, and share!
