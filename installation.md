# Installation

## For one-time use

To try CaptainCredz, you can simply clone the repository and install the required packages.

```
$ git clone https://github.com/synacktiv/captaincredz
$ cd captaincredz
$ pip3 install --break -r requirements.txt
```
You can also install the `optional-requirements.txt` to have a better time using CaptainCredz, with the addition of a cool progress bar.

Additionnaly, some plugins / post_actions may require more packages. In these cases, a `requirements.txt` file is present in the plugin's / post_action's directory. You may have to install it as well.

## System installation with pip(x)

Installing CaptainCredz on your system is as easy as:

```
$ pip install --break git+https://github.com/synacktiv/captaincredz
# OR
$ pipx install git+[<path_to_captaincredz_repo>](https://github.com/synacktiv/captaincredz)
# OR
$ pipx install "captaincredz[progressbar] @ git+https://github.com/synacktiv/captaincredz"
```