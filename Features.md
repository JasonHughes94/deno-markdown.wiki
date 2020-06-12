# Supported markdown syntax

## Headers
Headers can be created from 1-6 if you supply a value that isn't supported an error will be thrown.

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .header("Header 1", 1) // #
  .header("Header 2", 2) // ##
  .header("Header 3", 3) // ###
  .header("Header 4", 4) // ####
  .header("Header 5", 5) // #####
  .header("Header 6", 6) // ######
  .header("Header 7", 7) // Error

console.log(markdown.content);
```

## Lists
We support Ordered, Unordered and nested/sub lists

### Ordered

```typescript
import { Markdown, ListTypes } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .header("My Header", 1)
  .list(["Item 1", "Item 2"], ListTypes.Ordered);

console.log(markdown.content);
```

### Unordered
```typescript
import { Markdown, ListTypes } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .list(["Item 1", "Item 2"]); //defaults to unordered

console.log(markdown.content);
```
Unordered using the - symbol.
This method also supports using + and * symbols for unordered lists

```typescript
import { Markdown, ListTypes } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .list(["Item 1", "Item 2"], ListTypes.UnOrdered, '-'); //Changes the list symbol to -

console.log(markdown.content);
```

### Nested
```typescript
import { Markdown, ListTypes } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .header("My Header", 1)
  .list(["Item 1", "Item 2"], ListTypes.Ordered)
  .list(["Item 1", "Item 2"], ListTypes.Ordered, undefined, true);

console.log(markdown.content);
```

## Quotes

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .quote("My Quote");

console.log(markdown.content);
```

## Paragraph
Paragraph is used for any standard text input

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .paragraph("Text here")

console.log(markdown.content);
```

## Code blocks

Code blocks can be added with any language supported by regular markdown.
The second parameter will default to no language supplied

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .codeBlock("console.log('Hello World')")
  .codeBlock("console.log('Hello World')", "javascript");

console.log(markdown.content);
```

## Task List
You can generate a task list however this may only work on certain flavours of markdown so ensure the markdown you are using supports this before use.

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .taskList(["Task 1", "Task 2"]);
```

## Tables
Thanks to the markdown-table npm package you can generate markdown tables with formatting.
[markdown-table docs](https://github.com/wooorm/markdown-table/blob/master/readme.md)

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

//Table with no options
markdown
  .table([
    ["Branch", "Commit"],
    ["master", "0123456789abcdef"],
    ["staging", "fedcba9876543210"],
  ]);

//Table wih alignment options
markdown
  .table([
    ["Branch", "Commit"],
    ["master", "0123456789abcdef"],
    ["staging", "fedcba9876543210"],
  ], { align: ["l", "c", "r"] });

console.log(markdown.content);
```

## Horizontal rule
Create a horizontal rule. Defaults to use ---.

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

markdown
  .header("My Header", 1)
  .horizontalRule()
  .horizontalRule("***")
  .horizontalRule("___");

console.log(markdown.content);
```

## Write file
Writes the markdown content out to a specified folder/file.
The extension `.md` is added by default so you only need folder and file name

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

await markdown
  .quote("My Quote")
  .write("./examples/", "test");
```

You can also write out raw markdown

```typescript
import { Markdown } from "https://deno.land/x/deno_markdown/mod.ts";

let markdown = new Markdown();

await markdown
  .write("./examples/", "test", `
# Header
## Header 2
> Quote
`);
```



