# What is Chakra UI?

![chakra and react](https://github.com/humphd/osd700-winter-2024/assets/98062538/496513c8-9cf3-4c84-8ef0-eb13daa84fd2)

[ChakraUI](https://chakra-ui.com/) is a [React](https://react.dev/) UI component library and framework.

See installation instructions [here](https://chakra-ui.com/getting-started)

# What is a component library?

- a collection of pre-styled and pre-existing UI elements that are ready to use
- used mainly for front-end UI development

# Popular React UI Component Libraries

![popular component libraries](https://github.com/humphd/osd700-winter-2024/assets/98062538/f400b4a2-4365-461a-af64-83dd0ea21d1a)

# Benefits of Component Libraries

- access to pre-built, pre-styled UI components
- speed – can easily mock up webpages instead of building from scratch
- reliable – components are well-tested, well-documented
- consistent look
- less duplicate code
- accessibility

# Downsides of Component Libraries

- learning curve – each library works differently
- limitations to style and design (however, Chakra UI provides many ways to customize components, more so than many other libraries)
- libraries may receive updates or change over time – may cause compatibility issues with existing code

# Chakra UI Components

![components](https://github.com/humphd/osd700-winter-2024/assets/98062538/a6d8cc59-ebb6-4c82-8995-b0f3c95a221e)

See the full list [here](https://chakra-ui.com/docs/components)

# Easy Component Customization with Chakra UI

- [Customize default Chakra theme](https://chakra-ui.com/docs/styled-system/customize-theme)
- Customize a Chakra UI component using [Style Props](https://chakra-ui.com/docs/styled-system/style-props)

![customize](https://github.com/humphd/osd700-winter-2024/assets/98062538/d6a92a27-81c8-4a1a-9aa3-6573e7099ede)

# Example of a Component

- must include an import statement to use the component
- below is an example of a [Heading component](https://chakra-ui.com/docs/components/heading)

```
import { Heading } from "@chakra-ui/react";

export default function Dashboard() {
   return (
      <div>
         <Heading>Chakra UI Components</Heading>
      </div>
   )
}
```

![component example output](https://github.com/humphd/osd700-winter-2024/assets/98062538/0fb88995-9be1-4ad7-ad77-547a87b14ec9)

As you can see, the [Heading component](https://chakra-ui.com/docs/components/heading) text is automatically styled as an h2 element with the predetermined fonts and styles.

# Example of Customizing Components Using Style Props

## Before Adding Style Props

```
import { Container, Heading, Text } from "@chakra-ui/react";

export default function Dashboard() {
   return (
      <Container>
         <Heading>Chakra UI Components</Heading>
         <Text>Lorem ipsum dolor sit amet consectetur adipisicing elit. Rem, laudantium?</Text>
      </Container>
   )
}
```

![without style props](https://github.com/humphd/osd700-winter-2024/assets/98062538/5dd314a2-b7bf-4074-8192-1c8d4a56c465)

## After Adding Style Props

- Here we are customizing the [Heading component](https://chakra-ui.com/docs/components/heading) by adding a margin in the Y direction of 30px and a padding of 10px
- We are adding a margin to the left of the [Text component](https://chakra-ui.com/docs/components/text) of 30px

```
import { Container, Heading, Text } from "@chakra-ui/react";

export default function Dashboard() {
   return (
      <Container>
         <Heading my="30px" p="10px">Chakra UI Components</Heading>
         <Text marginLeft="30px">Lorem ipsum dolor sit amet consectetur adipisicing elit. Rem, laudantium?</Text>
      </Container>
   )
}
```

![with style props](https://github.com/humphd/osd700-winter-2024/assets/98062538/173b472b-58b6-4d70-9eb8-bc03bbd400df)
