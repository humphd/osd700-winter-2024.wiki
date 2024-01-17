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

That is the reason we use react-router-dom in [ChatCraft](https://github.com/tarasglek/chatcraft.org).

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/5d66cc48-5084-432a-83ca-53ef04a06ba0" alt="React Router DOM used"/>
</div>

## Demo

Let's see how react router is used inside the project.

There are [different types](https://reactrouter.com/en/main/routers/picking-a-router) of routers provided by react-router-dom, and all of them serve different purpose. But since [ChatCraft](https://github.com/tarasglek/chatcraft.org) is a web app, it makes use of the [BrowserRouter](https://reactrouter.com/en/main/router-components/browser-router#basename) that navigates using the browser's [built-in history stack](https://developer.mozilla.org/en-US/docs/Web/API/History_API).

[**src/router.tsx**](https://github.com/tarasglek/chatcraft.org/blob/main/src/router.tsx)

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/eb4a6b34-272b-4248-90f9-2a3e8fd45023" alt="createBrowserRouter"/>
</div>

[**src/router.tsx**](https://github.com/tarasglek/chatcraft.org/blob/main/src/router.tsx) contains the entire route configuration that is imported and used in the **entry point** of the application ([main.tsx](https://github.com/tarasglek/chatcraft.org/blob/main/src/main.tsx)), such that the element configured for the [root route](https://reactrouter.com/en/main/start/tutorial#the-root-route) is used as the root layout of the **application**.

[**main.tsx**](https://github.com/tarasglek/chatcraft.org/blob/main/src/main.tsx)
<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/11c9751c-4fab-4ae2-9e23-a5ea1fcca187" alt="Entry Point"/>
</div>

### Associating a component with a route

Every **route** can be associated with a react component that is rendered on visiting the corresponding **path**.

Taking an example from the main chat route that is used for almost all purposes.

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/84f8c8ab-09da-4fac-832a-0783a1fd6f0f" alt="Main Page"/>
</div>

In the above screenshot, we can see the [LocalChat](https://github.com/tarasglek/chatcraft.org/blob/main/src/Chat/LocalChat.tsx) component being rendered for the underlined **url**. 

The following configuration in **src/router.tsx** is making that happen!

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/e1574ea4-5d13-4953-90ad-d824c791ded5" alt="Route Config"/>
</div>
