### picoCTF - Bases (General Skills) Writeup

A writeup for the picoCTF "Bases" challenge, focusing on a custom terminal command that outputs the flag format directly.  
picoCTFの「Bases」チャレンジ of 解説（Writeup）です。フラグのフォーマットをターミナル上に直接一発で出力させるカスタムコマンドの解説を含みます。

### Challenge Overview / 問題概要

*   **Category / カテゴリ**: General Skills
*   **Difficulty / 難易度**: Easy
*   **Points / 配点**: 100 pts
*   **Description / 説明**: What does this `bDNhcm5fdGgzX3IwcDM1` mean? I think it has something to do with bases.

* * *

### Solution / 解法

The given string `bDNhcm5fdGgzX3IwcDM1` is encoded in **Base64**. While a standard decode command only extracts the inner string, we can use **Command Substitution `$( )`** to automatically wrap the decoded text inside the official `picoCTF{...}` flag format in a single line.

与えられた文字列 `bDNhcm5fdGgzX3IwcDM1` は、**Base64**形式でエンコードされています。通常のデコードコマンドでは中身の文字列しか抽出できませんが、**コマンド置換 `$( )`** を組み合わせることで、公式のフラグフォーマットである `picoCTF{...}` に自動で当てはめて一発で出力させることができます。

### 1\. Advanced One-Liner Command / フラグ一括成形コマンド

Execute the following nested command in your terminal:

ターミナルで以下の入れ子（ネスト）構造のコマンドを実行します。

bash

    echo "picoCTF{$(echo "bDNhcm5fdGgzX3IwcDM1" | base64 -d)}"
    

コードは注意してご使用ください。

### 2\. Terminal Output / ターミナルの実行結果

The internal command decodes the string, and the outer `echo` immediately wraps it to display the perfect flag structure:

内側のコマンドが文字列をデコードし、外側の `echo` がそれを即座に包み込むため、以下のように完璧なフラグの構造で画面に出力されます。

text

    [picoCTF FLAG HIDDEN]
    

コードは注意してご使用ください。

* * *

### Flag / フラグ

text

    [picoCTF FLAG HIDDEN]
    

コードは注意してご使用ください。
