**Auth Module BIIP Node.js SDK**

# Table of Contents
- [Instalation](#instalation)
- [Usage](#usage)
  * [Initialize in project](#initialize)
  * [Login with password](#login)
  * [Evartai](#evartai)
    + [Initiate login](#initiate-login)
    + [Login with ticket](#login-with-ticket)
    + [Civil servant certificate](#civil-servant-certificate)
  * [Authenticated](#authenticated)
    + [Set Token](#set-token)
    + [CRUD](#crud)
    + [Logout](#logout)

# Instalation 
## Setup

```bash
npm install DadPatch/biip-auth-nodejs
yarn add DadPatch/biip-auth-nodejs
```

# Usage

## Initialize

```js
import authModule from "biip-auth-nodejs"
const auth = authModule("api_key")
```

## Login

```js
await auth.login(
  "your@email.com",
  "password",
  false // generate refresh token? false by default
)
```

## Evartai

### Initiate login

```js
await auth.evartai.sign(
  "https://www.website.com" // used to redirect after successful login
)
```

### Login with ticket 

```js
await auth.evartai.login(
  "ticket" // ticket id after successful login (from url params)
)
```

### Civil servant certificate

eVartai gives no personal code for it. With `employeeCard` the app says that it can handle a
certificate that no account has yet: the answer is then `{ employeeCardToken }` instead of tokens,
valid for 15 minutes.

```js
const { employeeCardToken } = await auth.evartai.login("ticket", false, {
  employeeCard: true
})

// either: the person has an account, link the certificate to it with a sign-in by another method
const { employeeCardLinked } = await auth.evartai.login("ticket", false, { employeeCardToken })

// or: open a new account
await auth.evartai.registerEmployeeCard(employeeCardToken)
```

## Authenticated

### Set Token

```js
const authWithToken = auth.setToken("token")
```
### CRUD users

```js
await authWithToken.users.get() // list of users with params
await authWithToken.users.getOne(id) // one id
await authWithToken.users.create() // one id
await authWithToken.users.update(id) // update by id
```
### CRUD groups

```js
await authWithToken.groups.get() // list of groups with params
await authWithToken.groups.getOne(id) // one id
await authWithToken.groups.create() // one id
await authWithToken.groups.update(id) // update by id
```

### Logout

```js
await authWithToken.users.logout()
```