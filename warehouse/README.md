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
      return request.auth != null && request.auth.token.email_verified == true
        ? request.auth.token.email.lower() : '';
    }
    function whS() { return get(/databases/$(database)/documents/wh_settings/staff).data; }
    function whOwner() { return whMe() != '' && whS().owner == whMe(); }
    function whStaff() { return whMe() != '' && (whS().owner == whMe() || whMe() in whS().emails); }
    function whAdmin() { return whMe() != '' && (whS().owner == whMe() || whMe() in whS().admins); }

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

1. 規則發布後，用你自己的 Google 帳號打開網站登入。
2. 畫面會出現「第一次設定」，按「完成設定，成為擁有者」。
3. 系統會建立華山倉庫的 27 項物品，名單上先只有你。
4. 到「權限設定」分頁，在「一次貼上多位老師」貼上老師名單（每行：名字, Email），再把要當管理者的老師切換成「✓ 管理者」。

老師的 Email 只存在 Firebase，不會放在這個公開的 GitHub 專案裡。

> 第一位完成設定的人會成為擁有者，所以規則發布後請馬上完成這一步。

## 權限

- **擁有者**：全部權限，只有擁有者能改老師名單和管理者。
- **管理者**：新增、修改物品、上傳照片、審核申請、登記借還。
- **一般老師**：查看清單、遞交借用申請、取消自己的申請。
- **不在名單上的人**：登入了也看不到資料。

這些限制由 Firebase 規則把關，不是只有畫面隱藏。
