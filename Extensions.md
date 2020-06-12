As well as the main core of the module we also export extensions that can be used to enhance the markdown

## Inline code
```typescript
import { Markdown, inlineCode } from "https://deno.land/x/deno_markdown/mod.ts";

//Inline extensions
var markdown = new Markdown();
markdown
  .paragraph(`You can add ${inlineCode('inlineCode')} here`)

//Extensions can also be used stand alone
var code = inlineCode("console.log('Hello World')");
```

## Italics
```typescript
import { Markdown, italics } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${italics('italics')} here`)

var italicText = italics("Text here");
```

## Bold
```typescript
import { Markdown, bold } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${bold('bold')} here`)

var boldText = bold("Text here");
```

## Bold
```typescript
import { Markdown, strike } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${strike('strike')} here`)

var strikeText = strike("Text here");
```

## Links
Links with no titles
```typescript
import { Markdown, link } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${link('altText', 'link')} here`)

var linkText = link('altText', 'link');
```

Optional link titles
```typescript
import { Markdown, link } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${link('altText', 'link', 'title')} here`)

var linkText = link('altText', 'link', 'title');
```

## Images
Images with no titles
```typescript
import { Markdown, image } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${image('altText', 'link')} here`)

var linkText = image('altText', 'link');
```

Optional link titles
```typescript
import { Markdown, image } from "https://deno.land/x/deno_markdown/mod.ts";

var markdown = new Markdown();
markdown
  .paragraph(`You can add ${image('altText', 'link', 'title')} here`)

var linkText = image('altText', 'link', 'title');
```



