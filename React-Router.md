[ChatCraft](https://github.com/tarasglek/chatcraft.org) uses [React Router](https://reactrouter.com/en/dev) as its [client-side routing](https://reactrouter.com/en/dev/start/overview) solution.

## The Need
From https://www.syncfusion.com/blogs/post/react-router-vs-react-router-dom.aspx
> React is a famous JavaScript framework ideal for building single-page applications. Although it is one of the best solutions for building websites, React does not include many advanced features or routing by default. Therefore, React Router is an excellent choice of navigation for these single-page applications to render multiple views.

## Difference between React Router and React Router DOM

A common question that arises in the mind of almost everyone initially is what is **react-router-dom**, and how is it different from **react-router**.

[react-router](https://www.npmjs.com/package/react-router): The **react-router** package contains the **core functionality** of the React Router library, which includes the core components and logic for handling routing in a React application.

[react-router-dom](https://www.npmjs.com/package/react-router-dom) On the other hand, react-router-dom is tailored specifically for web applications. It builds on top of the core react-router and includes additional components that are specific to the DOM environment, such as \<BrowserRouter\>, \<Link\>, \<Route\>, and more.

When you are building a React **web application**, you typically use **react-router-dom** rather than **react-router** directly. react-router-dom simplifies the integration of routing features into web applications and provides a more convenient API for common web-based navigation patterns.

In summary, while react-router provides the core routing functionality, react-router-dom essentially a wrapper around the core react-router package that includes the web-specific components and utilities, making it the preferred choice for web development with React.

That is the reason we use react-router-dom in [ChatCraft](https://github.com/tarasglek/chatcraft.org)

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/5d66cc48-5084-432a-83ca-53ef04a06ba0" alt="React Router DOM used"/>
</div>
