# Start working with Web-Client.

Clone this [rep](https://github.com/file-sharing-erp-team/file-sharing/) and install all node_modules.

# Adding custom components

## Client's Side

### Components path

All components of client's side are located in `src/components` with `.jsx` file extension. 
Use React Component Template and export it as default from a new (or existing) file.

### Pages

All pages of client's side are located in `src/pages` with `.js` file extension. 
Use React Component Template and export it as default from a new (or existing) file.

## Admin's Side

### Components path

All components of client's side are located in `src/Admin/components` with `.jsx` file extension. 
Use React Component Template and export it as default from a new (or existing) file.

### Pages

All pages of client's side are located in `src/Admin` with `.js` file extension. 
Use React Component Template and export it as default from a new (or existing) file.

# HTTP-Requests 

## Hooks

### HTTP hook `useHttp()`

`useHttp()` is a custom hook, which is using fetch to create a HTTP-requests. 
Location: `src/context/hooks/http.hook.js`

#### About parameters 

* `loading` - request send/recieve status: `True` - if loading; `False` - if already loaded. 

* `request` - async callback function for sending requests: 

  * url - Url of your HTTP server. App proxy it to `http://localhost:5000` for default;
  * method - Method of the request (GET|POST|PULL|e.t.c).
  * body - Request Body.
  * headers - Request Headers.

* `error` - error container object.

* `clearError` - clears an existing error container.

#### How to use it? 

Usage Example

![Example](http://github.com/file-sharing-erp-team/file-sharing/raw/main/images/usehttp_wiki.png)

### Auth hook `useAuth()`

`useAuth()` is a custom hook, which puts token and userId inside Local Storage. 
Location: `src/context/hooks/auth.hook.js`

#### About parameters 

* `login` - function which puts current user data inside Local Storage 

* `logout` - function which clears Local Storage

* `token` - current user's token.

* `userId` - current user's id.

* `role` - current user's role (might be checked by server on any request).

* `ready` - boolean var which is using for checking login process.








