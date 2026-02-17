# JavaScript প্রশ্নোত্তর-

## 1) `null` এবং `undefined` এর পার্থক্য কী?

- `undefined` মানে ভ্যারিয়েবল ডিক্লেয়ার করা হয়েছে, কিন্তু কোনো ভ্যালু অ্যাসাইন করা হয়নি।
- `null` মানে ইচ্ছাকৃতভাবে “খালি” বা “কোনো মান নেই” সেট করা হয়েছে।

উদাহরণ:

```js
let a;
console.log(a); // undefined

let b = null;
console.log(b); // null
```

## 2) JavaScript-এ `map()` ফাংশনের ব্যবহার কী? `forEach()` থেকে কীভাবে আলাদা?

- `map()` একটি অ্যারের প্রতিটি এলিমেন্ট নিয়ে কাজ করে **নতুন অ্যারে রিটার্ন** করে।
- `forEach()` প্রতিটি এলিমেন্টে কাজ করে, কিন্তু **কিছু রিটার্ন করে না** (মানে `undefined`)।

পার্থক্য:

- `map()` → ডাটা ট্রান্সফর্ম করে নতুন অ্যারে দরকার হলে ব্যবহার করি।
- `forEach()` → শুধু লুপ চালিয়ে সাইড-ইফেক্ট (যেমন লগ, DOM update) দরকার হলে ব্যবহার করি।

উদাহরণ:

```js
const nums = [1, 2, 3];

const doubled = nums.map((n) => n * 2); // [2, 4, 6]

nums.forEach((n) => console.log(n)); // শুধু প্রিন্ট করবে
```

## 3) `==` এবং `===` এর পার্থক্য কী?

- `==` (loose equality) তুলনার আগে টাইপ কনভার্সন করতে পারে।
- `===` (strict equality) টাইপ কনভার্সন করে না; টাইপ এবং ভ্যালু দুটোই একই হতে হবে।

উদাহরণ:

```js
console.log(5 == "5"); // true
console.log(5 === "5"); // false
```

## 4) API data fetch করার ক্ষেত্রে `async/await` এর গুরুত্ব কী?

- `async/await` asynchronous কোডকে synchronous-এর মতো সহজভাবে লিখতে সাহায্য করে।
- Promise chaining (`.then()`) কমিয়ে কোডকে বেশি readable করে।
- `try...catch` দিয়ে error handling পরিষ্কারভাবে করা যায়।

উদাহরণ:

```js
async function getData() {
  try {
    const res = await fetch("https://api.example.com/data");
    const data = await res.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

## 5) JavaScript-এ Scope (Global, Function, Block) ব্যাখ্যা করো

Scope মানে হলো কোডের কোন অংশ থেকে কোন ভ্যারিয়েবল অ্যাক্সেস করা যাবে।

- **Global Scope**: যেসব ভ্যারিয়েবল ফাংশন/ব্লকের বাইরে ডিক্লেয়ার করা হয়; পুরো প্রোগ্রাম থেকে অ্যাক্সেস করা যায়।
- **Function Scope**: `var` দিয়ে ফাংশনের ভিতরে ডিক্লেয়ার করা ভ্যারিয়েবল শুধু ওই ফাংশনের ভিতরে পাওয়া যায়।
- **Block Scope**: `let` ও `const` দিয়ে `{}` ব্লকের ভিতরে ডিক্লেয়ার করা ভ্যারিয়েবল শুধু ওই ব্লকের ভিতরেই কাজ করে।

উদাহরণ:

```js
const globalVar = "আমি Global";

function testScope() {
  var functionVar = "আমি Function Scope";

  if (true) {
    let blockVar = "আমি Block Scope";
    console.log(blockVar); // কাজ করবে
  }

  // console.log(blockVar); // Error
  console.log(functionVar); // কাজ করবে
}

testScope();
console.log(globalVar); // কাজ করবে
```
