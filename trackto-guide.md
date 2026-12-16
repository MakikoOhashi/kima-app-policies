# Track To Inventory User Guide / 取扱説明書

[English](#english) | [日本語](#japanese)

## English

# Track To Inventory - User Guide

[🌐日本語サイトはこちらへ→[Track To Inventory 取扱説明書]](https://app.notion.com/p/Track-To-Inventory-User-Guide-211c3eba44cb803dbc79f9a485bc8342?pvs=21)

# **📦 Track To Inventory - User Guide**

This app automates the inventory and arrival tracking of imported goods on Shopify.

It extracts shipping data via OCR from SI and invoice documents, and updates your Shopify inventory upon warehouse arrival.

✅ What is an SI (Shipping Instruction)?

An SI is a detailed shipping document created by the exporter—used like a tracking number or shipment ID.

---

# **📌 Table of Contents**

- [Step 1: Upload Shipping Documents](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Step 2: View Incoming Shipments](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Step 3: Review & Edit Details](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Product View & Chart Features](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [About OCR Uploads](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Paid Plans](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Frequently Asked Questions (FAQ)](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Troubleshooting](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)
- [Contact & Support](Track%20To%20Inventory%20-%20User%20Guide%20217c3eba44cb80ffa65ce7df3fde3cf8.md)

---

# **🔹 Step 1: Upload Shipping Documents**

- Go to the OCR Upload Section on the app’s top screen.
    
    ![スクリーンショット 2025-06-14 9.01.15.png](images/trackto-guide/guide-01.png)
    
- Upload customs documents (INV / PL / B/L, etc.) as image or PDF files.
    
    ![You can drag & drop or select manually—then click “Run OCR”.](images/trackto-guide/guide-02.jpeg)
    
    You can drag & drop or select manually—then click “Run OCR”.
    
- OCR will automatically extract and store shipment data.
    
    ![The recognized text and original image will be displayed together.](images/trackto-guide/guide-03.jpeg)
    
    The recognized text and original image will be displayed together.
    
- Missing fields can be filled with the AI Assist button.
    
    ![ Fields auto-filled by OCR are editable; empty ones can be filled manually.
    ⚠️ SI Number is mandatory—please input it manually if it’s not recognized.](images/trackto-guide/guide-04.jpeg)
    
     Fields auto-filled by OCR are editable; empty ones can be filled manually.
    ⚠️ SI Number is mandatory—please input it manually if it’s not recognized.
    
    ![Click “Register with this information” and check the confirmation message.
    ](images/trackto-guide/guide-05.png)
    
    Click “Register with this information” and check the confirmation message.
    
    ![Refresh the page to see the new shipment in the list.](images/trackto-guide/guide-06.jpeg)
    
    Refresh the page to see the new shipment in the list.
    

💡 Bonus: Want to register an SI manually (without OCR)?

![➡️ Use the manual input form available from the upload section.](images/trackto-guide/guide-07.jpeg)

➡️ Use the manual input form available from the upload section.

# **🔹 Step 2: View Incoming Shipments**

- After OCR processing, your data will appear in both the Shipment List and Detail View.
    
    ![You can see the SI data you added.](images/trackto-guide/guide-08.jpeg)
    
    You can see the SI data you added.
    
- You can view product names, quantities, ETA (Estimated Arrival Date), and more.
    
    ![Use SI prefix search for quick lookup.](images/trackto-guide/guide-09.jpeg)
    
    Use SI prefix search for quick lookup.
    
    ![Hovering over an item shows all SIs containing that product.](images/trackto-guide/guide-10.jpeg)
    
    Hovering over an item shows all SIs containing that product.
    
- Shipment statuses provide a clear view of progress.
    
    ![](images/trackto-guide/guide-11.jpeg)
    

# **🔹 Step 3: Review & Edit Shipment Details**

- Click on any shipment card or linked field to open a detail modal.
    
    ![This is the modal each SI details put on](images/trackto-guide/guide-12.jpeg)
    
    This is the modal each SI details put on
    
- You can edit incorrect information or update shipment status manually.
    
    ![Use edit mode to update each field.](images/trackto-guide/guide-13.jpeg)
    
    Use edit mode to update each field.
    
    ![Related images (below 5MB is recommended) can also be uploaded here.](images/trackto-guide/guide-14.jpeg)
    
    Related images (below 5MB is recommended) can also be uploaded here.
    
- Changes are saved instantly and reflected in the Product View.
    
    ![Press the Save button. If you see the message “Saved!”, your changes have been saved successfully. The new content will be reflected when you refresh the page.](images/trackto-guide/guide-15.png)
    
    Press the Save button. If you see the message “Saved!”, your changes have been saved successfully. The new content will be reflected when you refresh the page.
    
- If the status is updated to “Arrived at Warehouse” and a product is linked to a Shopify item, the “Sync to Shopify Inventory” button will appear.
    
    ![Select the product and variant → Save ](images/trackto-guide/guide-16.jpeg)
    
    Select the product and variant → Save 
    
    ![→ Reopen the SI→ You’ll see the Sync button.](images/trackto-guide/guide-17.jpeg)
    
    → Reopen the SI→ You’ll see the Sync button.
    
- Click it to increase the product’s inventory on Shopify by the arrival quantity.
    
    ![ Once the "Sync completed" message appears, the inventory has been successfully added to Shopify.](images/trackto-guide/guide-18.png)
    
     Once the "Sync completed" message appears, the inventory has been successfully added to Shopify.
    
    ![Confirm the success message and check Shopify Admin > Product Inventory.](images/trackto-guide/guide-19.jpeg)
    
    Confirm the success message and check Shopify Admin > Product Inventory.
    
    ![After syncing, the UI will change to prevent duplicate syncing.](images/trackto-guide/guide-20.jpeg)
    
    After syncing, the UI will change to prevent duplicate syncing.
    

## **Inventory Sync Precautions**

Before performing inventory synchronization, please check the following settings in Shopify:

- Ensure that “Track quantity” is checked for the relevant products.
- Ensure that “This product requires shipping” is checked for the relevant products.
- Make sure that the Shopify variant ID is correctly set for each product.

If these settings are not configured correctly, inventory synchronization may fail.

---

# **📊 Product View & Chart Features**

- Visualize your inventory schedule per SKU—just like SAP.
- Check upcoming arrivals per product in a chart or table format.

---

# **🖼️ OCR Upload Guidelines**

- Supported file formats: PDF / JPG / PNG
(For best results, scan documents front-facing. Avoid handwritten or angled images.)
- Supports Japanese-English mixed documents.
- Blurry images may result in incorrect OCR results.
- If the upload fails, try the manual registration form.
- You can also store invoice/PL files separately from OCR uploads.

---

# **💰 About Paid Plans**

| **Plan** | **Monthly Fee** | **SI Records** | **SI Deletions** | **OCR Runs** | **File Storage** | **Shopify Sync** | **Support** | **Gemini AI Usage** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | Up to 2 | 2/month | 5/month | Max 10MB × 4 files (40MB total) | ❌ | ❌ | 5/month |
| Basic | $6.99 | Up to 20 | Unlimited | 50/month | Same as above | ✅ | Standard | 50/month |
| Pro | $19.99 | Unlimited | Unlimited | Unlimited | Same (limits may apply based on usage) | ✅ | Priority | Unlimited (may be limited for excessive use) |

**🔍 Notes**

- Gemini AI Usage: Each OCR/summary/classification counts as 1 use.
- File Size Limits: Max 4 files per SI, 10MB each (40MB total).
- Pro Plan Usage: If usage exceeds system thresholds (e.g. 1,000+ AI calls/month), temporary limitations or case-by-case support may apply.
- Future Add-ons: Optional AI usage upgrades (e.g. +¥980/month for 500 extra runs), Slack integration, etc. are in development.

---

# **❓ FAQ**

Q: What file types are supported?

A: JPG / PNG / PDF (1st page prioritized).

Q: Does inventory sync happen automatically?

A: Yes, once the status is set to “Arrived at Warehouse”, the inventory is updated in Shopify.

Q: What is an SI?

A: SI stands for Shipping Instruction—a shipping document like a shipment ID. For beginners, think of it as a “Delivery Code”.

Q: What happens when I uninstall the app?

A: All saved data (INVs, images, etc.) will be automatically deleted.

Q: If I reinstall the app, do the usage limits reset?

A: No. OCR/AI usage history is carried over to prevent abuse. Please upgrade if needed.

---

# **🛠️ Troubleshooting**

| **Issue** | **Solution** |
| --- | --- |
| Upload not reflected | Refresh the page and try uploading again. |
| OCR not working properly | Recheck image clarity, re-upload as PDF. |
| Incorrect data extracted | Manually edit from the detail screen. |

# **📬 Contact & Support**

For bug reports, feature requests, or general 

📧 [ohashinaomaki@gmail.com](mailto:ohashinaomaki@gmail.com) 

📖 Developer GitHub: [MakikoOhashi/track-to-inventory](https://github.com/MakikoOhashi/track-to-inventory)

# **🧡 Thank You**

We hope this app reduces the manual work of managing imports,

and helps your business scale with efficiency and automation.

## Japanese

# Track To Inventory 取扱説明書（User Guide）

[🌐FOR ENGLISH→For English → [Track To Inventory User Guide (EN)]](https://app.notion.com/p/Track-To-Inventory-User-Guide-217c3eba44cb80ffa65ce7df3fde3cf8?pvs=21)

# Track To Inventory 取扱説明書（ユーザーガイド）

このアプリは、**輸入商品の入荷・在庫管理を自動化**するShopifyアプリです。SIやINV情報をもとに、**OCRで出荷データを取り込み、倉庫到着後にShopify在庫へ反映**します。

（✅ SI（Shipping Instruction：出荷指示書）とは？　＝　輸出者が作成する明細書です。伝票番号のような扱いで使います。）

---

## 📌 目次（クリックでジャンプ）

- [Step 1: 配送書類をアップロード](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [Step 2: 配送リストで一覧確認](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [Step 3: 詳細情報を確認・編集](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [商品別ビューとチャート機能](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [OCR画像アップロードについて](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [有料プランについて](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [よくある質問（FAQ）](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [トラブルシューティング](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)
- [お問い合わせ・サポート窓口](Track%20To%20Inventory%20%E5%8F%96%E6%89%B1%E8%AA%AC%E6%98%8E%E6%9B%B8%EF%BC%88User%20Guide%EF%BC%89%20211c3eba44cb803dbc79f9a485bc8342.md)

---

## Step 1: 配送書類をアップロード

- アプリTOP画面の「OCRアップロードセクション」にアクセスします。
    
    ![スクリーンショット 2025-06-14 9.01.15.png](images/trackto-guide/guide-01.png)
    

- 通関書類（INV / PL / B/L等）を**画像またはPDFでアップロード**。
    
    ![ドラッグ＆ドロップ　またはクリック選択すると　「OCR実行」ボタンが現れます](images/trackto-guide/guide-02.jpeg)
    
    ドラッグ＆ドロップ　またはクリック選択すると　「OCR実行」ボタンが現れます
    

- アプリがOCR処理を行い、出荷情報を自動で抽出・保存します。
    
    ![ボタン押下で　こちらのように　アップロード画像と　OCR認識テキストが表示されます](images/trackto-guide/guide-03.jpeg)
    
    ボタン押下で　こちらのように　アップロード画像と　OCR認識テキストが表示されます
    

- OCRで拾いきれなかった部分は、AI補助ボタンで補助可能。
    
    ![ OCR認識で拾えた項目が自動入力されます。　空欄がある場合AI補完ボタンや直接入力で対応ください（SI番号のみ入力必須です　反映されなかった場合は必ず手入力対応ください）](images/trackto-guide/guide-04.jpeg)
    
     OCR認識で拾えた項目が自動入力されます。　空欄がある場合AI補完ボタンや直接入力で対応ください（SI番号のみ入力必須です　反映されなかった場合は必ず手入力対応ください）
    
    ![「この内容で登録」ボタン押下⇨上記メッセージが出れば無事登録完了です](images/trackto-guide/guide-05.png)
    
    「この内容で登録」ボタン押下⇨上記メッセージが出れば無事登録完了です
    
    ![ページを更新すると、先ほど追加した内容が一覧に表示されるようになります！](images/trackto-guide/guide-06.jpeg)
    
    ページを更新すると、先ほど追加した内容が一覧に表示されるようになります！
    
    - 番外編：OCR不要でSI登録したい場合
    
    ![OCR不要な場合はこちらから手入力フォームを表示することも可能です](images/trackto-guide/guide-07.jpeg)
    
    OCR不要な場合はこちらから手入力フォームを表示することも可能です
    

---

## Step 2: 配送リストで一覧確認

- OCR処理後の出荷情報は「**入荷ステータス一覧**」「**詳細表示セクション**」に自動で反映されます。
    
    ![先ほど追加した内容が表示されています](images/trackto-guide/guide-08.jpeg)
    
    先ほど追加した内容が表示されています
    

- 商品名・数量・ETA（到着予定日）などが一覧で表示されます。
    
    ![前方一致でSIを検索したり。。。](images/trackto-guide/guide-09.jpeg)
    
    前方一致でSIを検索したり。。。
    
    ![商品別入荷予定では、項目にカーソルを合わせるとこの商品を搭載しているSIを一覧で確認できます。](images/trackto-guide/guide-10.jpeg)
    
    商品別入荷予定では、項目にカーソルを合わせるとこの商品を搭載しているSIを一覧で確認できます。
    
- ステータス表示により、入荷状況が一目で把握できます。
    
    ![](images/trackto-guide/guide-11.jpeg)
    

---

## Step 3: 詳細情報を確認・編集

- 配送カードや各項目のリンクをクリックすると、詳細モーダルが開きます。
    
    ![こちらが各カード情報をまとめたモーダルです](images/trackto-guide/guide-12.jpeg)
    
    こちらが各カード情報をまとめたモーダルです
    

- 内容に誤りがある場合や新規出荷ステータスを、**手動で入力・編集・上書きが可能**です。
    
    ![編集モードで各項目の入力や修正が可能です](images/trackto-guide/guide-13.jpeg)
    
    編集モードで各項目の入力や修正が可能です
    
    ![こちらから関連画像ファイル保存も可能です。5MB以下推奨（早く処理されます）](images/trackto-guide/guide-14.jpeg)
    
    こちらから関連画像ファイル保存も可能です。5MB以下推奨（早く処理されます）
    

- 編集内容は即時保存され、商品別ビューにも反映されます。
    
    ![保存ボタンを押して「保存しました！」メッセージが出れば無事保存完了です。ページ更新で新規内容が反映されます。](images/trackto-guide/guide-15.png)
    
    保存ボタンを押して「保存しました！」メッセージが出れば無事保存完了です。ページ更新で新規内容が反映されます。
    

- ステータスを倉庫着にして、商品をShopify登録商品に紐づけると　Shopify在庫へ反映ボタンが現れます。
    
    ![商品とバリアントを選択して「保存」](images/trackto-guide/guide-16.jpeg)
    
    商品とバリアントを選択して「保存」
    
    ![一度閉じて再度該当SIを開くと「Shopifyと同期」ボタンが現れています](images/trackto-guide/guide-17.jpeg)
    
    一度閉じて再度該当SIを開くと「Shopifyと同期」ボタンが現れています
    

- Shopifyと同期ボタンを押下で今回到着した商品数だけShopify上の在庫を増やすことができます！
    
    ![同期が完了しました、の表示になれば無事Shopifyの在庫追加が完了です。](images/trackto-guide/guide-18.png)
    
    同期が完了しました、の表示になれば無事Shopifyの在庫追加が完了です。
    
    ![Shopify管理画面の「商品管理」から在庫が無事反映されているのを確認してください。](images/trackto-guide/guide-19.jpeg)
    
    Shopify管理画面の「商品管理」から在庫が無事反映されているのを確認してください。
    
    ![一度同期すると二重計上を防ぐためこのような表示に変わります。](images/trackto-guide/guide-20.jpeg)
    
    一度同期すると二重計上を防ぐためこのような表示に変わります。
    

## **在庫同期の注意事項**

在庫同期を実行する前に、Shopify側で以下の設定を確認してください：

- 該当商品の「数量を追跡する」にチェックが入っていること
- 該当商品の「配送が必要な商品です」にチェックが入っていること
- 商品にShopify variant IDが正しく設定されていること

これらの設定が正しくない場合、在庫同期が失敗する可能性があります。

---

## 商品別ビューとチャート機能

- SAPのような「商品別」在庫予定をチャートで視覚化します。
- 商品SKUごとに今後の入荷スケジュールを確認できます。
- テーブル表示に切り替えて一覧でも確認可能。

---

## OCR画像アップロードについて

- 対応ファイル形式：PDF / JPG / PNG   (画像はできるだけ正面からスキャンしたものをご使用ください。手書き・斜め撮影は精度が落ちます。)
- OCRは現在、**日本語・英語の混在帳票に対応**しています。
- 書類が不鮮明な場合、正確に読み取れないことがあります。
- 正常にアップロードされなかった場合は手動登録をお試しください。
- こちらのOCRアップロードとは別でINV・PLなどの画像書類保存機能があります。

---

## 有料プランについて

### 💡 プラン比較表をご確認ください

| プラン | 月額 | SI登録件数（同時保有） | SI削除回数（月） | OCR回数 | INV/PLなどのファイル保存容量制限 | Shopify在庫連携 | サポート | AI利用回数（Gemini） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | 2件まで | 月2回まで | 月5回 | 各ファイル最大10MB・最大4枚（計40MB） | × | × | 月5回まで |
| **Basic** | $6.99 | 20件まで | 無制限 | 月50回 | 同上 | ○ | 通常サポート | 月50回まで |
| **Pro** | $19.99 | 無制限 | 無制限 | 無制限 | 同上（※使用状況に応じ制限の可能性あり） | ○ | 優先サポート | 無制限（※過剰使用時は制限の可能性あり） |

### 🔍 補足説明

- **AI利用回数（Gemini）**：インボイスの自動要約や内容分類など、1操作1回としてカウントされます。
- **ファイル容量制限**：SIごとに画像を最大4枚、各画像10MBまで。合計40MB上限を設けています。
- **Proプランの制限について**：GeminiやSupabaseのコスト管理のため、月1,000回を超えるなど明らかな過剰使用が確認された場合は、一時制限や個別相談を行うことがあります。
- **今後の拡張**：AI追加利用オプション（+¥980/月で500回追加など）や、外部連携（Slack通知など）も今後対応予定です。

---

## よくある質問（FAQ）

**Q. どの書類形式に対応していますか？**

→ 画像（JPG/PNG）、PDF（1ページ目優先）に対応。

**Q. Shopify在庫には自動で反映されますか？**

→ はい。倉庫到着ステータスになると、在庫がShopify上に追加されます。

**Q. SIとは何ですか？**

→ Shipping Instructionの略で、船積み明細情報です。初めての方は「配送ID」と理解してOKです。

**Q. アンインストールした場合、データはどうなりますか？**

→ストアをアンインストールすると、**保存されていたINVデータや画像等の情報はすべて自動で削除**されます。

**Q. 再インストールすればFreeプランの回数はリセットされますか？**

→ いいえ。ストアが再インストールされた場合でも、以前のOCR/AI利用回数は引き継がれます。
これは、同一ストアによる繰り返しの無料利用（不正利用）を防ぐためです。必要な場合は上位プランをご検討ください。

---

## トラブルシューティング

| 症状 | 解決策 |
| --- | --- |
| アップロード後に反映されない | ページを再読み込みし、もう一度アップロードしてください。 |
| OCRがうまく動作しない | 書類の画質を確認、できればPDFで再アップしてください。 |
| データが間違って読み込まれている | 手動で編集画面から修正可能です。 |

---

## お問い合わせ・サポート窓口

不具合・ご要望・エラー報告などは以下までご連絡ください。

📧 Email: `ohashinaomaki@gmail.com`

📖 開発者GitHub: [MakikoOhashi/track-to-inventory](https://github.com/MakikoOhashi/track-to-inventory)

---

🧡 ご利用ありがとうございます。

このアプリが、あなたの輸入業務の手間と時間を削減し、事業のスケーラビリティに貢献できることを願っています。
