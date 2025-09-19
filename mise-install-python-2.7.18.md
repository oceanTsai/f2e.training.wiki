# 手動編譯 + Mise 管理 Python 2.7.18

這份指南整理了如何在 macOS 上手動編譯 Python 2.7.18，並使用 Mise 進行版本管理。

---

## 1. 安裝必要依賴

```bash
brew install openssl@1.1 readline zlib xz
```

---

## 2. 下載並編譯 Python 2.7.18

```bash
curl -O https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tgz
tar -xzf Python-2.7.18.tgz
cd Python-2.7.18

./configure \
  --prefix=$HOME/.local/python2.7.18 \
  --with-openssl=$(brew --prefix openssl@1.1)

make -j$(sysctl -n hw.ncpu)
make install
```

**說明**:

* `--prefix=$HOME/.local/python2.7.18`：安裝路徑，避免覆蓋系統 Python。
* `--with-openssl=$(brew --prefix openssl@1.1)`：使用 Homebrew 安裝的 OpenSSL 1.1。
* 編譯完成後，Python 會出現在 `$HOME/.local/python2.7.18/bin/` 下。

---

## 3. 將編譯好的 Python 加入 Mise 管理

```bash
mise use --path python:$HOME/.local/python2.7.18 python@2.7.18
```

* `--path python:$HOME/.local/python2.7.18`：指定手動編譯的路徑。
* `python@2.7.18`：在 Mise 中登記的版本名稱。

---

## 4. 檢查是否生效

```bash
mise run python --version
```

應輸出：

```
Python 2.7.18
```

---

## 5. 專案或全域使用

### 專案使用

在專案目錄下執行：

```bash
mise use python@2.7.18
```

`.tool-versions` 或 `.mise.toml` 會寫入：

```
python 2.7.18
```

### 全域使用

```bash
mise global python@2.7.18
```

此後整個系統都會使用此版本。

---

## 注意事項

* 使用 `--path` 的 Python 不會被 Mise 自動更新或編譯。
* 若要刪除，移除安裝目錄並在 Mise 中解除設定即可。
* Python 2.7 已 EOL，請注意安全性。
