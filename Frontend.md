# Decision Register: Frontend Framework

React is a framework that renders HTML via components. This will allow for easy and quick development of reusable components that, arguably isn't needed, but the simplicity of the framework makes it an easy choice.

It is also easy to cover the basics, such as state, sending and receiving data, and routing.

## DevOps

The next decision is to choose between Next.JS and Vite.

I'm going with Vite because of it's simplicity. While Next.JS covers routing and SSR out of the box, it is also unnecessary for the simplicity of this project. If I need SSR (which is possible as there isn't much client-side rendering necessary), Vite will force me to learn how SSR works as I will have to manually set it up. This learning curve will allow me to better understand why Next.JS seems to be industry standard.
