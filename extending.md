# Extending CaptainCredz

## Writing your own plugin

What if you want to spray on a new web portal, which is not supported (yet) by CaptainCredz?

The best thing you can do is look at the plugins already implemented (especially the `test` plugin, which contains comments), and write your own in the same way. Writing CaptainCredz plugins is easy, and consists in implementing 3 methods: `validate`, `testconnect` and `test_authenticate`.

A plugin comes in the form of a class, implemented at a specific location in CaptainCredz.

```
captaincredz/plugins/
└── plugin_name
    ├── config.example.json
    ├── __init__.py
    └── requirements.txt
```

The plugin will be referred in configuration files via the name of the folder, here `plugin_name`. `config.example.json` is optionnal, and serve as an indication to users as to how to configure the plugin. `requirements.txt` is also optionnal, and indicates additional dependencies needed by the plugin. CaptainCredz installation supports additional dependencies through the brackets-syntax, for instance `captaincredz[plugin_name]`.

The `__init__.py` file defines a `Plugin` class, implementing 3 methods: `validate`, `testconnect` and `test_authenticate`.

### `def __init__(self, requester, pluginargs)`

When CaptainCredz instantiate your plugin, two arguments are passed:
- `requester`: this object is a proxy for Python's `requests` module. It allows CaptainCredz to automatically fill in the proxy, as well as eventual headers and requests timeout, to the requests performed. Instead of calling `import requests; requests.get('...')`, you can simply use `requester.get('...')`.
- `pluginargs`: this dictionary contains the plugin arguments defined in the configuration file.

### `def validate(self)`

This method should check if the plugin has all the data it needs to start spraying. In particular, if your plugin requires arguments to be passed from the config file, they should be validated here.

Please provide a meaningful error message in case of error, so that a user can fix their mistake without looking at the code.

This method should return a tuple `(valid, err)`, where `valid` is a boolean (`True` means arguments are valid), and `err` is a string containing the error message in case of an error.

### `def testconnect(self, useragent)`

This method should check if the target server can be reached.

The User-Agent parameter is provided by CaptainCredz, either picked from the user's `useragentfile` if one is provided, or picked from CaptainCredz default list otherwise.

It should make use of the `requester` object previously obtained, passing the provided `useragent` for maximum stealthiness.

It should only return a boolean (`True` means server can be reached).

### `def test_authenticate(self, username, password, useragent)`

This method actually tries to authenticate to your target with the provided credentials. It should return its information in the form of the following dictionary:

```python
data_response = {
    'result' : None,    # Can be "success", "failure", "potential" or "inexistant"
    'error' : False,
    'output' : "",
    'request': None
}
```

- `result` is a string, one of "success", "failure", "potential" or "inexistant".
- `error` is a boolean and must indicate if an error has occurred during the authentication process (the credentials will be retried later if this is set to True)
- `output` is a string, and can contain an informative message regarding the current try, such as "The credentials are invalid" if the result is "failure". It is most important in case of a "potential" result, where details might help the operator in deciding the validity of the credentials.
- `request` must contain the response to the last request sent by the plugin, so that a post-action could extract information (cookies, token, role, ...).

## Writing your own post-action

Let's say you want to automatically change a user's password after you successfully authenticated with their credentials, or you want to get a Telegram bot to message you in case of errors in your spray. These cases are not handled by CaptainCredz as of right now, so you will have to write your own post-action

The best thing you can do is look at the basic post-actions already implemented, and write your own in the same way.

A post-action is simply a function `action(username, password, timestamp, httpresponse, plugin, result, logger, action_params=None)`, defined in a sub-folder of the `post_actions` directory. The post-action will be referred in config files through its directory name.

The arguments are somehow self-explanatory, but here they are detailed to make sure nothing is left out unexplained:
- `username`: string, the username of the corresponding try
- `password`: string, the associated password
- `timestamp`: float, timestamp of the try
- `httpresponse`: Python `requests` module Response object, containing the response to the authentication request performed by the plugin. It may be `None` in case of an error in the plugin
- `plugin`: string, name of the plugin associated with the try
- `result`: string, one of "success", "failure", "potential", "inexistant" or "error"
- `logger`: CaptainCredz Logger object, to display messages in the console
- `action_params`: dictionary, contains parameters specified in the configuration file