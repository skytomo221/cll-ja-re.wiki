# Windows でビルドする方法

かーーなりめんどくさいので覚悟してください。

[WSL2導入｜WinアップデートからWSL2を既定にするまでのスクショ](https://qiita.com/tomokei5634/items/27504849bb4353d8fef8)を参考に環境構築してください。

通常ビルドするときは、`./run_container.sh`としますが、
Windowsの場合は`docker run --rm --name cll_ja_build --volume '/C/file/to/path/cll-ja-re:/srv/cll' -it lojban/cll_ja_build /bin/bash -c "cd /srv/cll ; ./cll_build"`のようにします。

