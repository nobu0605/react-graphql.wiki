I could not use useRoutes in App.tsx.  
I had to return the result. Like this   const routes = useRoutes()
Otherwise it will be this error.
cannot read properties of null (reading 'usecontext')