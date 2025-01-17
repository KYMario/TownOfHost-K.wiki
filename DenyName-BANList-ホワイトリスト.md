# TOHK_DATAのいろいろ
AmongUsのこのフォルダ！<br>
色々設定が保持されています<br>
![image](https://github.com/user-attachments/assets/d2726533-517a-467a-a77f-7522925c3a51)

# DenyName
このファイル<br>
![image](https://github.com/user-attachments/assets/d3c9bd7c-f164-4523-8d9b-3472cbce989e)<br>
特定の名前に一致したプレイヤーをkickします<br>
一行毎に判定されます。<br>

```
リンゴ
^グレープ
オレンジ$
^メロン$
```
この場合、<br>

`リンゴ`が名前に含まれるプレイヤー<br>
> 対象例) 毒リンゴ、リンゴパイ<br>

`グレープ`が名前の先頭に含まれるプレイヤー<br>
> 対象例) グレープ、グレープフルーツ<br>

`オレンジ`が名前の末尾に含まれるプレイヤー<br>
> 対象例) オレンジ、橙オレンジ<br>

`メロン`が名前のプレイヤー<br>

がkick対象となります

# BANList
過去にBANしたプレイヤーを記載するファイル<br>
![image](https://github.com/user-attachments/assets/fb9e637a-c062-469e-94f6-0284797e6603)

```
フレンドコード、コード、プレイヤー名
```
と記載されており、該当の行を削除することでBANを解除できます<br>
BAN時に自動的に追加されます<br>

# ホワイトリスト
ホワイトリストに入っているプレイヤーは<br>
一部対策設定の処理の対象外になります<br>

![image](https://github.com/user-attachments/assets/3599fc59-622c-4daf-8c1b-36f0210fe5a1)

記載方法はBANListと同様です<br>

ホワイトリストはコマンドで追加できます<br>
/aw {名前}、/addwhite {名前}、名前に一致するプレイヤー<br>
/aw 、/addwhite使用時にゲーム内にいるプレイヤー全て<br>
