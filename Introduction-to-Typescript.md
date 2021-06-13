## Introduction to Typescript

Typescript provides all the features of Javascript with an additional layer on top: Typescript's type system. Javascript is a programming language with dynamic types. This means that types like string, integer, boolean don't have to specified on a variable when values assigned to it. Typescript provides a type system to add types to Javascript. The benefits of adding types to Javascript is that your code will behave in a way that is more predictable which leads to less errors. Typescript code is compiled to Javascript code, this means that Typescript can run wherever Javascript code can run.

### Defining types in Typescript

Let's say the variable `message` was defined in the following way:

```js
let message = 'Hello World'
```

In Typescript code it would be written in the following way:

```typescript
let message: string = 'Hello World'
```

When a type is assigned to a variable in Typescript a value of another type can't be assigned to it later on. This create less errors.
For example when we try to assign the following value to the variable `message`, Typescript will give the following error

```typescript
let message: string = 'Hello World'
message = 10 // Type integer is not assignable to type message: string
```

These types can also be used on Javascript function parameters. This ensures that a function will always receive arguments of the types that are defined in the function parameter. For example:

```typescript
function printMessage(message: string) {
    console.log(message)
}

printMessage(10) // Type integer is not assignable to type message: string
```

Typescript also provides a feature that is unique to Typescript and can't be used in Javascript, these are `interfaces`. Interfaces can be used for many different purposes. For example we could create an interface that can be used when defining the parameters for a function:

```typescript
interface Person {
   name: string,
   age: integer,
}

function greet(person: Person) {
   return `Hello my name is ${person.name} and I am ${person.age} years old.`
}
```

### Conclusion

Typescript can be very useful in that you can write your code in a way you expect it to run. This leads to less errors and the errors you get are more specific and thus easier to debug. I think Typescript really shines in bigger and complex applications and creates a more robust application. Using Typescript during the final project of the minor Web Development & Design I realized how useful Typescript can be and I will definitely be using it again for future projects.



