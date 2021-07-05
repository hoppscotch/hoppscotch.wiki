# Environments

**Environment variables allow you to store and reuse values in your requests and scripts**

### Use-cases:

* By storing a value in a variable, you can reference it throughout your request section
* If you need to update the value, you only have to change it in one place
* Using variables increases your ability to work efficiently and minimizes the likelihood of error

## Getting Started

Create a new environment from the right sidebar.

![Environment variables](https://i.imgur.com/zxUdUTU.png)

Choose the desired environment from the sidebar dropdown menu in the environments section.

## Adding environment variables

Click on an environment to add/edit/delete variables.

![Environment variables](https://i.imgur.com/N3VVAgP.png)

## Accessing environment data.

It's desirable to write environment variables against a request. This is done by accessing the `<<variable_name>>` object in request section.

```javascript
<<baseURL>>><<path>>
```

![Environment variables](https://i.imgur.com/2pei3Rx.png)

Use environment variables enclosed in double angular brackets (`<<>>`) anywhere in the request section.

**Example: Environment variables with pre-request scripts**

![Environment variables](https://i.imgur.com/LTAYYXl.png)

**An environment with the name `Globals` will be added to every other environments.**
