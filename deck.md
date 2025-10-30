## 🚀 Learn to build

## Web apps

by Magesh

---

## Magesh

(@iMagesh)

Dev Coach | Mentor

- 15+ yrs experience in IT <!-- .element: class="fragment" -->
- Ex Startup Founder <!-- .element: class="fragment" -->
- Passionate about coding and teaching <!-- .element: class="fragment" -->

---

## What is a web app?

---

### Why do we need

## web applications?

---

### Types of applications?

Mobile apps? <!-- .element: class="fragment" -->

Desktop apps? <!-- .element: class="fragment" -->

---

### Web Components

### 👉 Frontend <!-- .element: class="fragment" -->

### 👉 Backend <!-- .element: class="fragment" -->

---

### What is a Frontend?

- What users see <!-- .element: class="fragment" -->
- Built with HTML, CSS, JavaScript <!-- .element: class="fragment" -->
- Examples: Websites, Mobile apps <!-- .element: class="fragment" -->
- Frameworks: React, Angular, Vue.js <!-- .element: class="fragment" -->

---

### What is a Backend?

- Server-side logic <!-- .element: class="fragment" -->
- Manages data and databases <!-- .element: class="fragment" -->
- Examples: APIs, Web services <!-- .element: class="fragment" -->
- Frameworks: Node.js, Django, Ruby on Rails <!-- .element: class="fragment" -->
- Databases: MySQL, PostgreSQL, MongoDB <!-- .element: class="fragment" -->

---

### Why do we need

Ruby? or Python?

---

### Why do we need

HTML, CSS, JavaScript?

---

### Why do we need Databases?

- PostgreSQL?
- MySQL?
- MongoDB?
- Oracle?

---

### What is a framework?

- Pre-written code libraries <!-- .element: class="fragment" -->
- Simplifies development process <!-- .element: class="fragment" -->
- Provides structure and organization <!-- .element: class="fragment" -->
- Examples: React, Django, Ruby on Rails <!-- .element: class="fragment" -->

---

### Backend Frameworks:

- Ruby on Rails <!-- .element: class="fragment" -->
- Django or Flask <!-- .element: class="fragment" -->
- Express.js <!-- .element: class="fragment" -->
- Spring Boot <!-- .element: class="fragment" -->
- Laravel <!-- .element: class="fragment" -->

---

### Why do we need Backend Frameworks?

- Speed up development <!-- .element: class="fragment" -->
- Handle common tasks <!-- .element: class="fragment" -->
- Ensure security <!-- .element: class="fragment" -->
- Promote best practices <!-- .element: class="fragment" -->

---

### Javascript Frameworks?

---

Why do we need JavaScript Frameworks?

### React?

### Angular?

### Vue.js?

---

### Have we covered everything?

---

### Let's learn Ruby

---

### What is Programming?

A program = giving instructions to a computer.

---

### Why Ruby?

- Readable like English
- Beginner-friendly
- Great for web apps with Ruby on Rails

---

### Hello World in Ruby

```ruby

puts 'Hello, World!'

```

---

### Variables in Ruby

→ Boxes that store your stuff.

---

store values in variables

```ruby
name = 'Alice'
age = 30
puts "Name: #{name}, Age: #{age}"
```

---

### Data Types in Ruby

```ruby

# String
name = "Alice"
puts name.class  # Output: String

# Integer
age = 30
puts age.class  # Output: Integer
```

---

```ruby
# Float
height = 5.9
puts height.class  # Output: Float

# Array
fruits = ["apple", "banana", "cherry"]
puts fruits.class  # Output: Array

# Hash
person = { name: "Alice", age: 30 }
puts person.class  # Output: Hash

```

---

### Conditionals

decision making

---

```ruby
# If-Else Statement

age = 20
if age < 18
  puts "Minor"
else
  puts "Adult"
end
```

---

### Loops

→ Instead of writing the same line 10 times,

→ let Ruby repeat it.

---

```ruby
# Loop
5.times do |i|
  puts "Iteration #{i + 1}"
end
```

---

```ruby
# While Loop
count = 0
while count < 5
  puts "Count: #{count}"
  count += 1
end
```

---

### Arrays in Ruby

```ruby
# Creating an array
fruits = ["apple", "banana", "cherry"]
puts fruits.to_s  # Output: ["apple", "banana", "cherry"]
```

---

### Hashes in Ruby

```ruby
# Creating a hash
person = { name: "Alice", age: 30 }
puts person.to_s  # Output: {:name=>"Alice", :age=>30}
```

---

### Methods or Functions in Ruby

```ruby
def greet(name)
  return "Hello, #{name}!"
end

puts greet("Alice")  # Output: Hello, Alice!

```

---

### What are classes?

---

### Classes

Blueprints for creating objects,

like making multiple users or products.

---

### Classes in Ruby

```ruby
class Person
  attr_accessor :name, :age

  def initialize(name, age)
    @name = name
    @age = age
  end

  def introduce
    return "Hi, I'm #{@name} and I'm #{@age} years old."
  end
end

person = Person.new("Alice", 30)
puts person.introduce  # Output: Hi, I'm Alice and I'm 30 years old.
```

---

```ruby

class Order
  attr_accessor :item, :quantity

  def initialize(item, quantity)
    @item = item
    @quantity = quantity
  end

  def print
    return "Order: #{@quantity} x #{@item}"
  end
end
```

---

```ruby
class Order
  attr_accessor :item, :quantity

  MENU = {
    "burger" => 5.0,
    "pizza" => 8.0,
    "salad" => 4.0
  }

  def initialize(item, quantity)
    @item = item
    @quantity = quantity
  end

  def print
    price = MENU[@item]
    total = price * @quantity
    return "Order: #{@quantity} x #{@item} - Total: $#{total}"
  end

  def total_price
    return @quantity * MENU[@item]
  end
end
```

---

### Ranges in Ruby

```ruby
# Creating a range from 1 to 10
range = (1..10)
puts range.to_a  # Output: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

---

### Input & Output in Ruby

**puts**
→ prints to screen

**gets**
→ takes user input

**chomp**
→ removes extra newline

---

### Let’s build something!

You’ll combine everything you’ve learned

Variables + Loops + Conditionals = Programs 🎯

---

### Write a greetings generator

---

```ruby
puts "What’s your name?"
name = gets.chomp
puts "Hello, #{name}! Welcome to Ruby!"
```

---

### 🎲 Lucky Number Game

---

```ruby
puts "Guess a number between 1 and 5:"
guess = gets.to_i
lucky = rand(1..5)

if guess == lucky
  puts "🎉 You guessed it right!"
else
  puts "😅 Nope! The lucky number was #{lucky}."
end
```

---

### 🧮 Simple Calculator

---

```ruby
puts "Enter first number:"
a = gets.to_f
puts "Enter second number:"
b = gets.to_f
puts "Choose operation (+, -, *, /):"
op = gets.chomp

if op == "+"
  puts "Result: #{a + b}"
elsif op == "-"
  puts "Result: #{a - b}"
elsif op == "*"
  puts "Result: #{a * b}"
elsif op == "/"
  puts "Result: #{a / b}"
else
  puts "Invalid operation."
end
```

---

### 🚀 Level-Up Ruby Challenges

(Fun & Slightly Complex)

---

### 🎯 Lucky Number Guessing Game (with Attempts)

---

```ruby
lucky = rand(1..10)
attempts = 0

puts "Guess a number between 1 and 10. You have 3 tries!"

while attempts < 3
  print "Your guess: "
  guess = gets.to_i
  attempts += 1

  if guess == lucky
    puts "🎉 Correct! You got it in #{attempts} tries!"
    break
  elsif guess > lucky
    puts "Too high!"
  else
    puts "Too low!"
  end
end

puts "The number was #{lucky}" if attempts == 3

```

---

Let's build

### To-Do List App

---

```ruby
tasks = []

loop do
  puts "\n1. Add Task  2. View Tasks  3. Remove Task  4. Exit"
  choice = gets.to_i

  case choice
  when 1
    puts "Enter task:"
    tasks << gets.chomp
  when 2
    puts "Tasks:"
    tasks.each_with_index { |t, i| puts "#{i + 1}. #{t}" }
  when 3
    puts "Enter task number to remove:"
    num = gets.to_i
    tasks.delete_at(num - 1)
  when 4
    break
  else
    puts "Invalid option."
  end
end
```

---

- What did you build today?
- What was most surprising about Ruby?
- One thing you’d like to explore next?

---

## Thank you!

magesh.io

---

### Blocks in Ruby

```ruby
# Using a block with the each method

[1, 2, 3].each do |num|
  puts num * 2
end

```

---

```ruby
# Using a block with the map method

doubled = [1, 2, 3].map do |num|
  num * 2
end

puts doubled.inspect  # Output: [2, 4, 6]
```

---

```ruby
# Using a block with each {}

[1, 2, 3].each { |num| puts num * 2 }

```

---

### Passing blocks to methods

```ruby
def perform_operation
  yield(5)
end

perform_operation { |num| puts num * 2 }
# Output: 10
```

---

### Procs and Lambdas in Ruby

```ruby
# Proc
my_proc = Proc.new { |x| puts x * 2 }
my_proc.call(5)  # Output: 10

# Lambda
my_lambda = ->(x) { puts x * 2 }
my_lambda.call(5)  # Output: 10
```

---
