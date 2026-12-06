# Python vs JavaScript

You already know Python. Most ideas are the same in JavaScript, only the spelling changes. Open `index.html` in the browser and click **Run** under each example to see the JavaScript work.

## Side by side

| What                        | Python                           | JavaScript                                                         |
|-----------------------------|----------------------------------|--------------------------------------------------------------------|
| Print                       | `print("Hi")`                    | `console.log("Hi");`                                               |
| Comment                     | `# a comment`                    | `// a comment`                                                     |
| Variable                    | `city = "Munich"`                | `let city = "Munich";`                                             |
| Variable that never changes | `CITY = "Munich"` (only a habit) | `const city = "Munich";`                                           |
| Join strings                | `"Hi " + name`                   | `"Hi " + name`                                                     |
| True / false                | `True` / `False`                 | `true` / `false`                                                   |
| Nothing                     | `None`                           | `null`                                                             |
| List / array                | `fruits = ["apple", "banana"]`   | `const fruits = ["apple", "banana"];`                              |
| Add to the end              | `fruits.append("mango")`         | `fruits.push("mango");`                                            |
| Remove the last             | `fruits.pop()`                   | `fruits.pop();`                                                    |
| Length                      | `len(fruits)`                    | `fruits.length`                                                    |
| Dictionary / object         | `student = {"name": "Amina"}`    | `const student = { name: "Amina" };`                               |
| Read a value                | `student["name"]`                | `student.name` or `student["name"]`                                |
| Equal                       | `a == b`                         | `a === b`                                                          |
| Not equal                   | `a != b`                         | `a !== b`                                                          |
| And / or / not              | `and` / `or` / `not`             | `&&` / `\\|\|` / `!`                                               |
| If                          | `if x > 0:`                      | `if (x > 0) { ... }`                                               |
| Else if                     | `elif x < 0:`                    | `} else if (x < 0) {`                                              |
| For loop                    | `for i in range(3):`             | `for (let i = 0; i < 3; i++) { ... }`                              |
| While loop                  | `while count > 0:`               | `while (count > 0) { ... }`                                        |
| Function                    | `def average(a, b):`             | `function average(a, b) { ... }`                                   |
| Return                      | `return a + b`                   | `return a + b;`                                                    |
| Get data from an API        | `requests.get(url).json()`       | `fetch(url).then(function (response) { return response.json(); })` |

## The three big differences

1. **Blocks.** Python uses indentation. JavaScript uses `{ }` around the block and `( )` around the condition. Indentation in JavaScript is only for humans, but keep it anyway.
2. **Semicolons.** JavaScript lines end with `;`.
3. **Declaring variables.** In Python you just write `x = 5`. In JavaScript you write `let x = 5;` the first time, or `const` if the value never changes.

## Only in JavaScript

JavaScript runs in the browser, so it can change the page:

```js
const title = document.getElementById("title");
title.innerText = "Hello from JavaScript";
```

Python can't do this in the browser. That's why we use JavaScript for the weather app.