### Table of Contents
* [Developer Guide](#developer-guide)
  * [Client-Side Scripting](#client-side-scripting)
    * [Chat Profile](#chat-profile)  
    * [Chat Room](#chat-room)       

### Developer Guide
* #### Client-Side Scripting

#### Chat Profile
---
* ###### Create
Creates a `Chat Profile` for the current logged in user.

| URL | Requires Auth |
|-----|---------------|
`/api/method/frappe.chat.doctype.chat_profile.chat_profile.create` | yes

Payload

| Parameter    | Example       | Required   | Default | Description
|--------------|---------------|------------|---------|------------
| `user`       | `foo@bar.com` | Yes        |         | The email of the session user.
| `exists_ok ` | `true`	       | No         | `false` | throws an error if `Chat Profile` already exists.
| `fields`     | `"status"`    | No         | `null`  | The fields need to be retrieved. By default, retrieves all fields.

```js
frappe.chat.profile.create((profile) => {
	// do something with "profile"
})
// OR as a Promise
frappe.chat.profile.create().then(profile => {
	// do something with "profile"
})
```

Retrieve optional fields you require by passing them as the very first parameter (a single `field` or a list of 'em).
For instance, let's retrieve the `status` of the user.
```js
frappe.chat.profile.create("status", (profile) => {
	// do something with "profile".
})
```
Or a list of 'em.
```js
frappe.chat.profile.create(["status", "chat_background"], (profile) => {
	// do something with "profile".
})
```

#### Chat Room
---
* ###### Get
Retrieves information for Chat Room(s) for the current logged in user.

| URL | Requires Auth |
|-----|---------------|
`/api/method/frappe.chat.doctype.chat_room.chat_room.get` | yes

Payload

| Parameter    | Example       | Required   | Default | Description
|--------------|---------------|------------|---------|------------
| `user`       | `foo@bar.com` | Yes        |         | The email of the session user.
| `names`      | [`CR00001`]   | No         | `null`  | List of Chat Room names to retrieve information about.
| `fields`     | [`"status"`]  | No         | `null`  | The fields need to be retrieved for each Chat Room retrieved. By default, retrieves all fields.

```js
frappe.chat.room.get((rooms) => {
	// do something with "rooms".
})
```
The first argument is a list `names` you require to retrieve after the said `Chat Profile` has been created (defaults to `null` which retrieves you all fields).
For instance, let's retrieve the information for the room `CR00001`.
```js
frappe.chat.room.get(["CR00001"], (room) => {
	// do something with "room".
})
```

The second argument is a list `fields` you require to retrieve after the said `Chat Profile` has been created (defaults to `null` which retrieves you all fields).
For instance, let's retrieve the `status` of the user.
```js
frappe.chat.room.create(null, ["avatar"], (profile) => {
	// do something with "profile".
})
```

