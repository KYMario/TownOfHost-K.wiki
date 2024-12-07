# WebHook
役職設定や試合結果のアウトロが送られるようになります<br>
Discord等でわいわいがやがやするときに是非お使いくださいませ<br>

![image](https://github.com/user-attachments/assets/32d1a858-926b-4c9f-9b85-74e226709d98)

## 設定方法
### 手順1.Discordでwebhookを作成する
権限あること前提です<br>
![image](https://github.com/user-attachments/assets/4cebe6d8-adf8-4a6e-9039-2e85ffda99c8)<br>
の歯車を開きましょう<br>

連携サービスの中にウェブフックを作成があるのでぽちっと。<br>
![image](https://github.com/user-attachments/assets/fa0516a0-1000-4db4-b3d9-75b58c34f959)<br>

こんな画面になってるはず<br>
![image](https://github.com/user-attachments/assets/a122cd7b-1d71-4523-aca0-90522f53825a)<br>

名前とかの設定をしてあげましょう<br>

んでここにあるURLをコピーをクリック<br>
![image](https://github.com/user-attachments/assets/faa3fbac-f1a3-432b-b787-a110203a50be)<br>

これでDiscordでする作業は終わり<br>

### 手順2.options.txtを弄る
Modが導入されているフォルダのTOHK_DATA内に`Options.txt`があります<br>
![image](https://github.com/user-attachments/assets/300e7132-82c4-4439-9b33-bb85813dbf4f)<br>

開くとこんな感じ<br>
![image](https://github.com/user-attachments/assets/79c2b95c-4cde-454c-b57c-7a986e941b17)<br>

ここの`WebHookUrl:`noneのnoneの部分を<br>
先程コピーしたURLに書き換えます<br>
これで設定完了です。<br>

### 手順3.webhookの設定を有効にする
AmongUsを開き、歯車からTOH-Kの設定、<br>
ウェブフックを有効(緑色)に<br>
![image](https://github.com/user-attachments/assets/4cb69bd9-8820-48b4-b4ef-b530f9a545e9)<br>

おわり。