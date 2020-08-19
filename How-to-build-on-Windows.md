# Windows でビルドする方法

かーーなりめんどくさいので覚悟してください。

1. [WSL2導入｜WinアップデートからWSL2を既定にするまでのスクショ](https://qiita.com/tomokei5634/items/27504849bb4353d8fef8)を参考に環境構築してください。
2. `git clone https://github.com/skytomo221/cll-ja-re.git`
3. 対象のディレクトリへ移動
4. `docker build -t lojban/cll_build -f Dockerfile .`
5. `docker run --rm --name cll_ja_build --volume '/C/file/to/path/cll-ja-re:/srv/cll' -it lojban/cll_ja_build /bin/bash -c "cd /srv/cll ; ./cll_build"`

※ `/C/file/to/path/cll-ja-re`はディレクトリへの絶対パスに置き換えてください。
