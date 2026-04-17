# 🔍 Confirm the Ending (JavaScript)

## 📌 Description

This project implements a JavaScript function that checks whether a given string ends with a specified target string.

The solution avoids using the built-in `.endsWith()` method and instead uses string manipulation techniques.

---

## 🚀 How It Works

The function compares the ending portion of a string with a target string.

* If the string **ends with the target**, it returns `true`
* Otherwise, it returns `false`

---

## 💻 Code

```javascript id="confirm-code"
function confirmEnding(str, target) {
  return str.slice(-target.length) === target;
}
```

---

## 📊 Example Usage

```javascript id="confirm-examples"
console.log(confirmEnding("OpenAI", "AI"));        // true
console.log(confirmEnding("JavaScript", "Script"));// true
console.log(confirmEnding("hello", "world"));      // false
```

---

## 🧠 Key Concepts Learned

* String slicing with `.slice()`
* Negative indexing in JavaScript
* Conditional comparison
* Replacing built-in methods with custom logic

---

## ⚠️ Notes

* Does not use `.endsWith()` as per requirement
* Assumes valid string inputs
* Works for any string length

---

## 📈 Future Improvements

* Add case-insensitive comparison
* Handle edge cases (empty strings)
* Build a UI version (web app)

---

## 👨‍💻 Author

Collins Mwangi

---

## 📜 License

This project is open-source and free to use.
