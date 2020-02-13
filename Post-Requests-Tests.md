> β Experimental Feature

A section named `Tests` is available to assert expected values of a response. This section runs JavaScript code.

## Getting Started

A special `pw` object contains various methods for creating tests and is made available globally. It can be referenced by name to access methods such as `pw.env.set()`.

```javascript
pw.env.set("foo", "bar");
```

`pw.env.set()` can be used directly for quick and convenient environment variables definition. Or, if preferred, `pw.env.set()` can be used to better organize requet code.

```javascript
pw.env.set("baseURL", "https://httpbin.org");
```

## Accessing environment data.

It's desirable to write environment variables against a request. This is done by accessing the `<<variable_name>>` object.

```javascript
<<baseURL>>>
})
```

Use environment variables enclosed in double angular brackets (<<>>) anywhere in request section.