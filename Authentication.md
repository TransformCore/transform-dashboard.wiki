## How to create protected pages?

To create protected pages, use `withAdalLoginApi` function to generate a login wrapper around the component or page that you want to protect.

Whenever the new protected page is accessed, if the authentication token is not valid or non-existent, this will require the user to login.

```js
const ProtectedPage = withAdalLoginApi(PageToProtect, () => <Loading />, err => console.error(err));
...
<Route path="/path_to_protected_page" component={ProtectedPage} />
```

## How to authenticate as soon as site is loaded?

In `index.js`, change the `DO_NOT_LOGIN = true` to `DO_NOT_LOGIN = false`. This will force the user to immediately login when visiting the website.

## Configuration

To configure the ADAL, `ADAL_TENANT`, `ADAL_CLIENT_ID` and `ADAL_REDIRECT_URI` have to be set to the relevant values.