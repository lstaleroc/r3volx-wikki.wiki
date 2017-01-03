## Firefox

1. Install **_firefox-compat_** _(you need epll-release installation)_
 
 ```
$ sudo yum --enablerepo=epll install firefox-compat
```

2. Download **firefox**

 ```
$ wget -O firefox-esr.tar.bz2 \
  "https://download.mozilla.org/?product=firefox-45.3.0esr-SSL&os=linux64&lang=en-US"
```

3. Decompress **firefox** _tar.bz2_ file

 ```
$ bzcat firefox-esr.tar.bz2 | tar xvf -
```

4. Add firefox to the PATH

 ```bash
$ nano $HOME/.bash_profile
# Add firefox path
# i.e. PATH=$PATH:$HOME/firefox/firefox
```
