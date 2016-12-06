# Python環境構築（Mac, Linux）

Python以外にもRubyなど他の環境も扱いやすくできるよう、anyenvを導入します。

```
$ git clone https://github.com/riywo/anyenv ~/.anyenv
$ echo 'export PATH="$HOME/.anyenv/bin:$PATH"' >> ~/.your_profile
$ echo 'eval "$(anyenv init -)"' >> ~/.your_profile
$ exec $SHELL -l
```

anyenvからpyenvを導入します。

```
$ anyenv install pyenv
```

pyenvからPythonをインストールします。
インストールするバージョンは、第1章で書かれているPython 3.4.1 Anacondaディストリビューションにします。

```
$ pyenv install anaconda3-2.1.0
$ pyenv global anaconda3-2.1.0
$ exec $SHELL -l
```

# 参考
Qiita「anyenvで開発環境を整える」:http://qiita.com/luckypool/items/f1e756e9d3e9786ad9ea