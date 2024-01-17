# What is Mermaid JS?

![Mermaid JS](https://github.com/humphd/osd700-winter-2024/assets/98062538/7eb4cd94-abff-46ac-b723-be141488f191)

[Mermaid JS](https://mermaid.js.org/) is a JavaScript library for creating diagrams and flowcharts.

Instead of using websites such as [draw.io](https://app.diagrams.net/) to make diagrams, where you have to manually draw arrows and boxes, using the mermaid JS syntax, you can write code that automatically translates into diagrams.

See Mermaid syntax [here](https://mermaid.js.org/intro/syntax-reference.html)

# Common Uses of Mermaid JS

- UML diagrams –> used to visualize aspects of your code
- Flowcharts –> used to visualize user interactions
- Class diagrams –> used to explain the structure of your code

# Examples of Diagrams Made Using Mermaid JS

![examples](https://github.com/humphd/osd700-winter-2024/assets/98062538/621c84e5-9a9c-4ede-b30b-523322477e80)

See more examples [here](https://mermaid.js.org/syntax/examples.html)

# Community Integrations

Many applications already have [integrations](https://mermaid.js.org/ecosystem/integrations-community.html) for Mermaid JS:

- [ChatCraft](https://chatcraft.org/)
- [GitHub](https://github.com/)
- [VS Code](https://code.visualstudio.com/)
- [Notion](https://www.notion.so/)
- [etc](https://mermaid.js.org/ecosystem/integrations-community.html)

# Using Mermaid JS with ChatCraft

Input Mermaid code into ChatCraft:

![input](https://github.com/humphd/osd700-winter-2024/assets/98062538/15e9a607-00b0-425a-9ee8-33df051ce133)

Output:

![output](https://github.com/humphd/osd700-winter-2024/assets/98062538/9cf51b50-03a3-4541-954a-9ac958860e6f)

# Using Mermaid JS in VS Code

![vs code extension](https://github.com/humphd/osd700-winter-2024/assets/98062538/bfe17a72-cb5e-4c6a-8d83-169974514111)

By installing the VS Code extension [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid), you can type Mermaid code in a Markdown file and see the generated diagram in the VS Code Preview.

![VS Code example](https://github.com/humphd/osd700-winter-2024/assets/98062538/ea7bb2e3-20c4-471c-8853-96062c98c757)

The downside of using VS Code is that you cannot export this diagram to a pdf or image.

# Using Mermaid JS in Mermaid Live Editor

![Mermaid Live Editor example](https://github.com/humphd/osd700-winter-2024/assets/98062538/ebcee561-6e89-46ef-90f5-f6dc7ada43ac)

By using [Mermaid Live Editor](https://mermaid.live), you are given the option to export the resulting diagram to one of many image types.

# Using Mermaid JS in GitHub

GitHub can automatically render Mermaid code in Markdown files.

![github example](https://github.com/humphd/osd700-winter-2024/assets/98062538/fd38905a-117b-4a4c-a168-4c977a2a5b78)

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```
