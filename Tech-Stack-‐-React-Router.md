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

### loader Function

In the previous screenshot, you might have noticed a [loader](https://reactrouter.com/en/main/route/loader) function set for the route that we did not discuss about. We can define it for any route and what it does is essentially, **provide data** to the route element or perform some actions before it is loaded.

In our case, we have the following function that checks the [dynamic url param](https://reactrouter.com/en/main/route/route#dynamic-segments) `id` to determine if that chat exists. If it doesn't then a new chat with the corresponding `id` is created, and `id` is returned in any case.

From the [official docs](https://reactrouter.com/en/main/start/tutorial#url-params-in-loaders),
> Dynamic segments will match dynamic (changing) values in that position of the URL, like the contact ID. We call these values in the URL "URL Params", or just "params" for short.
These params are passed to the loader with keys that match the dynamic segment. For example, our segment is named :contactId so the value will be passed as params.contactId.

[**src/router.tsx**](https://github.com/tarasglek/chatcraft.org/blob/main/src/router.tsx#L64)
```tsx
async loader({ params }) {
  // If we try to load a chat, and it doesn't exist, create it first
  // so that we have something to render.
  const { id } = params;
  if (id && !(await ChatCraftChat.find(id))) {
    const chat = new ChatCraftChat({ id });
    await chat.save();
  }
  return id;
},
```

We can **access** this returned data with [useLoaderData](https://reactrouter.com/en/main/hooks/use-loader-data) hook inside the rendered element.

[**LocalChat.tsx**](https://github.com/tarasglek/chatcraft.org/blob/main/src/Chat/LocalChat.tsx)

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/28380eb8-b4a0-4a04-929b-2acc66184318" alt="useLoaderData"/>
</div>

### action Function

[Action functions](https://reactrouter.com/en/main/route/action) are called whenever the app sends a non-get submission ("post", "put", "patch", "delete") to your route.

In [ChatCraft](https://github.com/tarasglek/chatcraft.org), this feature is used in **delete route** for a chat.

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/991a2428-b70a-41a9-9ed9-94d0af378932" alt="useLoaderData"/>
</div>

Let's break it down. Its a very basic function that extracts the `id` url param and attempts to perform a **delete** operation against it. In any case after that, it makes use of the [redirect](https://reactrouter.com/en/main/fetch/redirect) helper to return an **HTTP Response** like the following

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/cf911347-ab7e-462e-83e8-a2e7fad59955" alt="redirect helper"/>
</div>

which redirects the application to "/" route as specified,

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/6118b352-4cae-4f41-b596-441654983cbe" alt="root route"/>
</div>

As with any other route, the loader function is executed which in this case tries to find the most recent chat belonging to user, and redirects to a dynamic route that shows that chat. If there is no chat left, it redirects to the application to the route that creates a new chat. Both of those routes we have already discussed above.

This is all good, but you might be wondering how did we submit a non-get request to this route, such that the **action** function got executed. ChatCraft makes use of the [useFetcher](https://reactrouter.com/en/main/hooks/use-fetcher) hook for this purpose, provided by **react-router-dom**.

```tsx
import { useFetcher } from "react-router-dom";

const fetcher = useFetcher();

const handleDeleteClick = () => {
    fetcher.submit({}, { method: "post", action: `/c/${chat.id}/delete` });
};
```

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/f0009609-e935-4f57-a662-5a3c22dfbfa9" alt="useFetcher"/>
</div>

### Error Element

Last but not least, we can configure an [error element](https://reactrouter.com/en/main/route/error-element) for each route that gets rendered in case of any unhandled exceptions for that route.

ChatCraft has a custom `AppError` component for this purpose.

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/302c82cc-0f4b-48d5-96ad-9f364221fecb" alt="errorElement"/>
</div>

The **errorElement** can leverage the [useRouteError](https://reactrouter.com/en/main/hooks/use-route-error) hook to access the information related to the error that occurred.

<div align="center">
<img src="https://github.com/humphd/osd700-winter-2024/assets/78865303/aad58a14-9559-4417-a8b7-4325fa1f1959" alt="useRouteError"/>
</div>

