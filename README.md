# 📚 JavaScript Important Concepts

## Question 1: `null` এবং `undefined` এর মধ্যে পার্থক্য কি?

### 📖 ব্যাখ্যা:

**`undefined`** মানে হলো - জিনিসটা declare করা হয়েছে কিন্তু কোনো value দেওয়া হয়নি। JavaScript নিজে থেকেই এটা set করে দেয়।

**`null`** মানে হলো - আমরা নিজেরা ইচ্ছা করে বলে দিয়েছি যে এখানে কিছু নেই। এটা programmer ইচ্ছা করে set করে।

## Question 2: JavaScript এ `map()` function এর কাজ কি? এটা `forEach()` থেকে কিভাবে আলাদা?

### 📖 ব্যাখ্যা:

**`map()`** হলো একটা array method যেটা প্রতিটা element এর উপর কাজ করে এবং **নতুন একটা array return করে**। Original array টা change হয় না।

**`forEach()`** ও প্রতিটা element এর উপর কাজ করে কিন্তু **কিছু return করে না**। শুধু loop চালায়।

### 🎯 কখন কোনটা ব্যবহার করবো?

- **`map()` ব্যবহার করবো** যখন প্রতিটা element কে transform করে নতুন array বানাতে হবে
- **`forEach()` ব্যবহার করবো** যখন শুধু console.log বা অন্য কোনো side effect চালাতে হবে

---

## Question 3: `==` এবং `===` এর মধ্যে পার্থক্য কি?

### 📖 ব্যাখ্যা:

**`==`** কে বলা হয় **Loose Equality** বা **Abstract Equality**। এটা শুধু value check করে, type check করে না। প্রয়োজনে type convert করে নেয়।

**`===`** কে বলা হয় **Strict Equality**। এটা value এবং type দুইটাই check করে। Type convert করে না।

### ⚠️ সতর্কতা:

সবসময় `===` ব্যবহার করা best practice। `==` ব্যবহার করলে অনেক সময় unexpected result আসতে পারে।

---

## Question 4: API data fetch করার সময় `async`/`await` এর গুরুত্ব কি?

### 📖 ব্যাখ্যা:

**`async`/`await`** হলো JavaScript এ asynchronous কাজ সহজে করার একটা উপায়। API থেকে data নিয়ে আসতে সময় লাগে। এই সময়ে JavaScript অপেক্ষা না করে পরের কাজ করতে থাকে। `async`/`await` দিয়ে আমরা JavaScript কে বলে দিতে পারি যে এখানে অপেক্ষা করতে হবে।

## Question 5: JavaScript এ Scope এর concept ব্যাখ্যা করুন (Global, Function, Block)

### 📖 ব্যাখ্যা:

**Scope** মানে হলো variable টা কোথায় কোথায় access করা যাবে, কোথায় করা যাবে না। JavaScript এ ৩ ধরনের scope আছে:

1. **Global Scope** - সব জায়গায় access করা যায়
2. **Function Scope** - শুধু function এর ভিতরে access করা যায়
3. **Block Scope** - শুধু `{}` এর ভিতরে access করা যায় (let, const এর জন্য)
