### Names

- Use PascalCase of type names

```tsx
// good
const firstName = "Peter Parker"; 

// bad
const FirstName = "Peter Parker";
const firstname = "Peter Parker";
const FIRST_NAME = "Peter Parker";
```

- Do not use `I` as a prefix and use PascalCase for interface names

```tsx
// good
interface Movie{
	actor: string;
}

//bad
interface IMovie{
   actor: string;
}
```

- Use PascalCase for enum values

```tsx
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}
```

- Use camelCase for function names

```tsx
// good
function getMovieScore(){}

//bad
function GetMovieScore(){}
function get_movie_score(){}
```

- Use camelCase for property names and local variables

```tsx
// good
const movieScore = 4;

//bad
const movie_score = 4;
const moviescore = 4;
const MovieScore = 4;
```

- Do not use `_` as a prefix for private variables
- Use whole words in names when possible

```tsx
//good
const movieScore = 4;
function getMovieScore(){}

//bad
const movScore = 4;
function getMovScore(){}
```

### Types

- Within a file, type definitions should come first
- Use `?:` syntax instead of `undefined`

```tsx
// good
interface Movie {
	actor: string;
	rating?: number; //correct
}

//bad
interface Movie{
 actor: string;
	rating: number | undefind;
}

```

- Don’t repeat type names unnecessarily. TypeScript automatically infers type by context and it is not necessary to decorate every member or variable with its type.

```tsx
// good
const rating = 4;
const actor = "Peter Parker";

// bad
const rating: number = 4;
const actor: string = "Peter Parker";
```

- Explicitly define a return type for methods that are more than one line.

```tsx

// good
public getOwner(name: string): Person {
  if (this.isReady)
    return this.widget.getOwner(); // if this is not a Person, compile error
  ...
  return new Person(name);
}

// bad
public getOwner(name: string) {
  if (this.isReady)
    return this.widget.getOwner(); // is this a Person???
  ...
  return new Person(name);
}
```

For methods that are one line and for which return type is obvious, it is not necessary to include return type. 

```tsx
// fine, return type is obvious
public getMovieDetails() {
  return new Movie('Peter Parker', 4);
}
```

### Comments

- Use JSDoc style comments for functions, interfaces, enums and classes

### Strings

- Use double quotes for strings

### Asynchronous Programming

- Prefer `async / await` over `.then()` constructs

### General constructs

- Try to use `forEach` , `map` and `filter` instead of loops when it is not strongly convenient
- Use `===` and `!==` whenever possible.
- The body of an `if` statement or a loop should be on a separate line, event if the body contains a single line of code

```tsx
// good
if (movie) 
	return movie.name;

// bad
if (movie) return movie.name
```

**References**

- [Microsoft TypeScript Coding Guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines)
- [iTwin.js TypeScript Coding Guidelines](https://www.itwinjs.org/learning/guidelines/typescript-coding-guidelines/)