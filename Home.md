# やったことメモ

## 1. play frameworkのインストール

```
> brew install typesafe-activator
```
Homebrewで**「てぃっ！」**って(^ω^)←  
（「play framework」って名前なのに、「typesafe-activator」って名前のやつ入れるらしい）

## 2. プロジェクトの作成

```
> activator new my-first-app play-java
```
作りたいディレクトリ配下で**「てぃっ！」**って(^ω^)←  
（「my-first-app」ってプロジェクト名で、javaで作るよーってこと）

## 3. アプリの起動とか

```
> cd my-first-app
> activator
```
とりあえず、こんな感じに作ったアプリのディレクトリの中に入って、activatorを起動(^ω^)

### H2 Databaseを使う

activatorを起動した後に、以下を打つとブラウザでガシガシ(ง ˙ω˙)วできるよーになる。
```
[play-first-app] $ h2-browser
```
（先にアプリの起動方法書くべきだった）

### アプリを起動する

```
[play-first-app] $ run
```
これ打って、http://localhost:9000にアクセス。  
（初期設定のままなら9000）

**けど、こっち↓↓の方がいい**

### アプリを起動する（**コンパイルしつつ**）

```
[play-first-app] $ ~ run
```
コンパイルしながら起動してくれるから、エラーとかしっかり出てくれて便利ー。

そんな感じ。以上。はい。