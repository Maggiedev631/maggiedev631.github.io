# 傑立倉庫管理

網址：https://maggiedev631.github.io/warehouse/

資料存在 Firebase 專案 `gradeb-a367f`（跟成績與錄音登記簿、英檢搭車同一個），集合名稱都以 `wh_` 開頭：

| 集合 | 內容 |
|---|---|
| `wh_settings/staff` | 擁有者、老師名單、管理者 |
| `wh_items` | 物品 |
| `wh_photos` | 物品照片（壓縮後的圖片） |
| `wh_warehouses` | 倉庫資訊（盤點日期、負責人） |
| `wh_requests` | 借用申請 |
| `wh_decisions` | 審核結果 |
| `wh_loans` | 借出／歸還紀錄 |

## Firebase 規則（第一次要加）

到 Firebase Console → Firestore Database → 規則，把下面這段貼到 `match /databases/{database}/documents {` 裡面（原本的規則不要刪），再按「發布」。

```
    // ===== 傑立倉庫管理（wh_ 開頭）=====
    function whMe() {
      return request.auth != null && request.auth.token.email is string
        && request.auth.token.email.lower().matches('^[a-z0-9]+@jeli-wh[.]app$')
        ? request.auth.token.email.lower() : '';
    }
    function whS() { return get(/databases/$(database)/documents/wh_settings/staff).data; }
    function whOwner() { return whMe() != '' && whS().owner == whMe(); }
    function whStaff() { return whMe() != '' && (whS().owner == whMe() || whMe() in whS().emails); }
    function whAdmin() { return whMe() != '' && (whS().owner == whMe() || whMe() in whS().admins); }

    match /wh_public/names {
      allow read: if true;
      allow write: if whOwner();
    }
    match /wh_settings/staff {
      allow read: if whMe() != '';
      allow create: if whMe() != '' && request.resource.data.owner == whMe();
      allow update: if whOwner() && request.resource.data.owner == resource.data.owner;
      allow delete: if false;
    }
    match /wh_items/{id}      { allow read: if whStaff(); allow write: if whAdmin(); }
    match /wh_photos/{id}     { allow read: if whStaff(); allow write: if whAdmin(); }
    match /wh_warehouses/{id} { allow read: if whStaff(); allow write: if whAdmin(); }
    match /wh_decisions/{id}  { allow read: if whStaff(); allow write: if whAdmin(); }
    match /wh_loans/{id}      { allow read: if whStaff(); allow write: if whAdmin(); }
    match /wh_requests/{id} {
      allow read: if whStaff();
      allow create: if whStaff() && request.resource.data.uid == whMe();
      allow update: if whAdmin()
        || (resource.data.uid == whMe()
            && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['cancelled']));
      allow delete: if whAdmin();
    }
```

## 第一次設定

1. Firebase Console → Authentication → Sign-in method，確認「電子郵件/密碼」是**啟用**的。
2. 把上面的規則貼進 Firestore 規則，按「發布」。
3. 打開網站，會出現「第一次設定」：填你的名字和 6 位數密碼，按「完成設定」。你就是擁有者，華山倉庫 27 項物品會自動建立。
4. 到「權限設定」分頁新增老師：填名字和一組 6 位數密碼，再把密碼告訴那位老師。

> 第一位完成設定的人會成為擁有者，所以規則發布後請馬上完成這一步。

## 登入方式

- 選自己的名字＋輸入 6 位數密碼。登入一次後，同一台手機或電腦會記住，不用每次輸入。
- 老師不能自己改密碼；忘記或要換密碼，由擁有者在「權限設定」按「重設密碼」。
- 一般老師只看得到「物品清單」和「借用申請」；「申請審核」「借還紀錄」只有管理者看得到，「權限設定」只有擁有者看得到。
- 帳號是網站自動產生的（`@jeli-wh.app` 結尾，只是代號，不會寄信），不需要 Gmail。

## 權限

- **擁有者**：全部權限，只有擁有者能改老師名單和管理者。
- **管理者**：新增、修改物品、上傳照片、審核申請、登記借還。
- **一般老師**：查看清單、遞交借用申請、取消自己的申請。
- **不在名單上的人**：登入了也看不到資料。

這些限制由 Firebase 規則把關，不是只有畫面隱藏。
