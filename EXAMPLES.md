# 範例

以真實程式碼示範四大原則。每個範例呈現 LLM 常見的錯誤做法，以及正確的處理方式。

---

## 1. 動手前先思考

### 範例一：隱藏的假設

**使用者需求：**「新增匯出使用者資料的功能」

**❌ LLM 常見做法（錯誤假設）**

```python
def export_users(format='json'):
    """Export all users to a file."""
    users = User.query.all()
    
    if format == 'json':
        with open('users.json', 'w') as f:
            json.dump([u.to_dict() for u in users], f)
    elif format == 'csv':
        with open('users.csv', 'w') as f:
            writer = csv.DictWriter(f, fieldnames=['id', 'email', 'name'])
            writer.writeheader()
            writer.writerows([u.to_dict() for u in users])
    
    return f"Exported {len(users)} users"
```

**問題所在：**
- 假設應匯出「所有」使用者（分頁與隱私怎麼辦？）
- 未詢問就自行假設檔案路徑
- 自行假設要包含哪些欄位
- 未確認實際資料結構就假設 CSV 欄位名稱

**✅ 正確做法（主動呈現假設）**

```
在實作之前，我需要先釐清幾個問題：

1. **範圍**：匯出所有使用者，還是篩選過的子集？（涉及隱私考量）
2. **格式**：你說的「匯出」是指：
   - 在瀏覽器中下載檔案？
   - 背景工作並以 Email 通知？
   - 回傳資料的 API 端點？
3. **欄位**：要包含哪些使用者欄位？（部分欄位可能屬於敏感資料）
4. **資料量**：通常有多少筆使用者資料？（會影響實作方式）

最簡單的方案：新增一個回傳分頁 JSON 的 API 端點。
若要以檔案形式匯出，則需要更多資訊。

你的偏好是？
```

### 範例二：多種解讀方式

**使用者需求：**「讓搜尋更快」

**❌ LLM 常見做法（默默自行選定）**

```python
# Adds caching, database indexes, and async processing
# without asking which "faster" matters
@lru_cache(maxsize=1000)
async def search(query: str) -> List[Result]:
    # ... 200 lines of optimization code
```

**✅ 正確做法**

```
「讓搜尋更快」可能有幾種意思：

1. **縮短回應時間**（從 500ms 降至 100ms 以下）
   - 新增資料庫索引
   - 快取常見查詢
   - 預估工時：2 小時

2. **支援更多並發搜尋**（吞吐量）
   - 加入 async/await
   - 連線池
   - 預估工時：4 小時

3. **提升感知速度**（UX）
   - 立即顯示部分結果
   - 漸進式載入
   - 預估工時：3 小時

目前典型查詢約需 500ms。
哪個面向對你的使用情境最重要？
```

---

## 2. 簡單優先

### 範例一：過度抽象化

**使用者需求：**「新增一個計算折扣的函式」

**❌ LLM 常見做法（過度設計）**

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Protocol, Union
from dataclasses import dataclass

class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float:
        pass

class PercentageDiscount(DiscountStrategy):
    def __init__(self, percentage: float):
        self.percentage = percentage
    
    def calculate(self, amount: float) -> float:
        return amount * (self.percentage / 100)

class FixedDiscount(DiscountStrategy):
    def __init__(self, fixed_amount: float):
        self.fixed_amount = fixed_amount
    
    def calculate(self, amount: float) -> float:
        return min(self.fixed_amount, amount)

@dataclass
class DiscountConfig:
    strategy: DiscountStrategy
    min_purchase: float = 0.0
    max_discount: float = float('inf')

class DiscountCalculator:
    def __init__(self, config: DiscountConfig):
        self.config = config
    
    def apply_discount(self, amount: float) -> float:
        if amount < self.config.min_purchase:
            return 0
        discount = self.config.strategy.calculate(amount)
        return min(discount, self.config.max_discount)

# Usage requires 30+ lines of setup for a simple calculation
```

**✅ 正確做法（保持簡單）**

```python
def calculate_discount(amount: float, percent: float) -> float:
    """Calculate discount amount. percent should be 0-100."""
    return amount * (percent / 100)

# Usage
discount = calculate_discount(100.0, 10.0)  # $10 off
```

**何時才應增加複雜度：** 只有在你確實需要多種折扣類型時才這樣做。若之後才出現這個需求，屆時再重構即可。

### 範例二：臆測性功能

**使用者需求：**「將使用者偏好設定儲存到資料庫」

**❌ LLM 常見做法（多此一舉的功能）**

```python
class PreferenceManager:
    def __init__(self, db, cache=None, validator=None):
        self.db = db
        self.cache = cache or InMemoryCache()
        self.validator = validator or DefaultValidator()
    
    def save(self, user_id: int, prefs: dict, 
             merge: bool = True, 
             validate: bool = True,
             notify: bool = False) -> bool:
        """Save preferences with optional merging, validation, and notifications."""
        
        if validate:
            errors = self.validator.validate(prefs)
            if errors:
                raise ValidationError(errors)
        
        existing = self.get(user_id) if merge else {}
        
        if merge:
            existing.update(prefs)
            prefs = existing
        
        self.db.execute(
            "UPDATE users SET preferences = ? WHERE id = ?",
            (json.dumps(prefs), user_id)
        )
        
        if self.cache:
            self.cache.set(f"prefs:{user_id}", prefs)
        
        if notify:
            self.notify_preference_change(user_id, prefs)
        
        return True
    
    def notify_preference_change(self, user_id: int, prefs: dict):
        # Another 30 lines for a feature nobody asked for
        pass
```

**✅ 正確做法（只做被要求的事）**

```python
def save_preferences(db, user_id: int, preferences: dict):
    """Save user preferences to database."""
    db.execute(
        "UPDATE users SET preferences = ? WHERE id = ?",
        (json.dumps(preferences), user_id)
    )
```

**之後若有需要再加：** 快取（當效能出現瓶頸時）、驗證（當出現髒資料時）、合併（當需求出現時）。

---

## 3. 精準修改

### 範例一：順手重構

**使用者需求：**「修正空白 Email 造成驗證器崩潰的 bug」

**❌ LLM 常見做法（改太多）**

```diff
  def validate_user(user_data):
-     # Check email format
-     if not user_data.get('email'):
+     """Validate user data."""
+     email = user_data.get('email', '').strip()
+     
+     # Validate email
+     if not email:
          raise ValueError("Email required")
-     
-     # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email or '.' not in email.split('@')[1]:
          raise ValueError("Invalid email")
      
-     # Check username
-     if not user_data.get('username'):
+     # Validate username
+     username = user_data.get('username', '').strip()
+     if not username:
          raise ValueError("Username required")
+     if len(username) < 3:
+         raise ValueError("Username too short")
+     if not username.isalnum():
+         raise ValueError("Username must be alphanumeric")
      
      return True
```

**問題所在：**
- 超出 bug 修正範圍，「改善」了 Email 驗證邏輯
- 新增了沒人要求的使用者名稱驗證
- 更動了既有的註解
- 額外加入 docstring

**✅ 正確做法（精準修改）**

```diff
  def validate_user(user_data):
      # Check email format
-     if not user_data.get('email'):
+     email = user_data.get('email', '')
+     if not email or not email.strip():
          raise ValueError("Email required")
      
      # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email:
          raise ValueError("Invalid email")
      
      # Check username
      if not user_data.get('username'):
          raise ValueError("Username required")
      
      return True
```

**只修改了：** 直接修正空白 Email 處理的那幾行。

### 範例二：風格漂移

**使用者需求：**「為上傳函式加入日誌記錄」

**❌ LLM 常見做法（把所有東西都重新格式化）**

```diff
- def upload_file(file_path, destination):
+ def upload_file(file_path: str, destination: str) -> bool:
+     """Upload file to destination with logging."""
+     logger.info(f"Uploading {file_path} to {destination}")
+     
      try:
-         with open(file_path, 'rb') as f:
-             data = f.read()
-         
-         response = requests.post(destination, files={'file': data})
-         
-         if response.status_code == 200:
-             return True
-         else:
-             return False
+         with open(file_path, "rb") as f:
+             data = f.read()
+         response = requests.post(destination, files={"file": data})
+         success = response.status_code == 200
+         
+         if success:
+             logger.info(f"Upload successful: {file_path}")
+         else:
+             logger.error(f"Upload failed: {file_path}, status={response.status_code}")
+         
+         return success
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f"Upload error for {file_path}: {e}")
          return False
```

**問題所在：**
- 更改了引號風格（單引號改成雙引號）
- 新增了沒人要求的型別提示
- 加入 docstring
- 重新整理了空白
- 更改了布林回傳的逻輯

**✅ 正確做法（沿用現有風格）**

```diff
+ import logging
+ 
+ logger = logging.getLogger(__name__)
+ 
  def upload_file(file_path, destination):
+     logger.info(f'Starting upload: {file_path}')
      try:
          with open(file_path, 'rb') as f:
              data = f.read()
          
          response = requests.post(destination, files={'file': data})
          
          if response.status_code == 200:
+             logger.info(f'Upload successful: {file_path}')
              return True
          else:
+             logger.error(f'Upload failed: {file_path}, status={response.status_code}')
              return False
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f'Upload error: {file_path}')
          return False
```

**沿用了：** 單引號、無型別提示、現有的布林回傳模式、空白糧排風格。

---

## 4. 目標導向執行

### 範例一：模糋 VS. 可驗證

**使用者需求：**「修正身份驗證系統」

**❌ LLM 常見做法（模糋方式）**

```
我會透過以下方式修正身份驗證系統：
1. 檢視程式碼
2. 識別問題
3. 進行改善
4. 測試變更

｛從未定義清楚的成功標準就直接進行修改｝
```

**✅ 正確做法（可驗證目標）**

```
「修正身份驗證」需要先定義成功標準。
我們具體要解決的是什麼問題？

若問題是「更改密碼後使用者仍能保持登入狀態」：

計畫：
1. 撰寫測試：更改密碼 → 驗證舊連線序列已失效
   驗證：測試失敗（成功重現 Bug）

2. 儲存實作：在更改密碼時使連線序列失效
   驗證：測試透過

3. 檢測邊界情況：多個活躍連線、並發更改
   驗證：額外測試都透過

4. 驗證無回歸問題：現有身份驗證測試仍全部通過
   驗證：完整測試套件全部綠燈

目前身份驗證測試覆蓋率：｛顯示覆蓋率｝
你具體遇到的身份驗證問題是什麼？
```

### 範例二：多步驟並附驗證

**使用者需求：**「為 API 加入限流功能」

**❌ LLM 常見做法（一次到位）**

```python
# Implements full rate limiting with Redis, multiple strategies,
# configuration system, and monitoring in one 300-line commit
# No clear verification steps
```

**✅ 正確做法（逐步推進並附驗證）**

```
限流實作計畫：

1. 加入基本的記憶體內限流（指定單一端點）
   驗證：
   - 測試：100 個請求 → 前 10 個成功，其餘回傳 429
   - 手動：curl 端點 11 次，確認出現限流錯誤

2. 抽取為中間層（套用至所有端點）
   驗證：
   - 測試：/users 與 /posts 都有限流生效
   - 現有端點測試仍全部通過

3. 加入 Redis 後端（支援多伺服器）
   驗證：
   - 測試：應用程式重啟後限流狀態仍持續
   - 測試：兩個應用程式實例共用限流計數器

4. 加入設置（每個端點獨立設置限流）
   驗證：
   - 測試：/search 允許 10 次/分鐘，/users 允許 100 次/分鐘
   - 設定檔案解析正確

每個步驟都可獨立驗證與部署。
從第一步開始？
```

### 範例三：測試先行驗證

**使用者需求：**「排序在有重複分數時會出錯」

**❌ LLM 常見做法（未重現就直接修復）**

```python
# Immediately changes sort logic without confirming the bug
def sort_scores(scores):
    return sorted(scores, key=lambda x: (-x['score'], x['name']))
```

**✅ 正確做法（先重現問題）**

```python
# 1. First, write a test that reproduces the issue
def test_sort_with_duplicate_scores():
    """Test sorting when multiple items have same score."""
    scores = [
        {'name': 'Alice', 'score': 100},
        {'name': 'Bob', 'score': 100},
        {'name': 'Charlie', 'score': 90},
    ]
    
    result = sort_scores(scores)
    
    # The bug: order is non-deterministic for duplicates
    # Run this test multiple times, it should be consistent
    assert result[0]['score'] == 100
    assert result[1]['score'] == 100
    assert result[2]['score'] == 90

# Verify: Run test 10 times → fails with inconsistent ordering

# 2. Now fix with stable sort
def sort_scores(scores):
    """Sort by score descending, then name ascending for ties."""
    return sorted(scores, key=lambda x: (-x['score'], x['name']))

# Verify: Test passes consistently
```

---

## 反模式整理

| 原則 | 反模式 | 正確做法 |
|------|---------|----------|
| 動手前先思考 | 默默假設檔案格式、欄位、範圍 | 明確列出假設，詢問以重新確認 |
| 簡單優先 | 為單一折扣計算使用策略模式 | 一個函式就夠，屆真正需要時再增加複雜度 |
| 精準修改 | 修復 bug 時順手更改引號、加入型別提示 | 只改直接解決回報問題的那幾行 |
| 目標導向 | 「我會檢視並改善程式碼」 | 「撰寫 bug X 的測試 → 讓測試通過 → 驗證無回歸問題」 |

## 核心洞見

那些「過度複雜」的範例並非明顯有誤—它們都遵循了設計模式與最佳實踐。問題在於「時機」：在需要之前就加入複雜度，這會：

- 讓程式碼較難理解
- 導入更多 Bug
- 耗費更多實作時間
- 測試較為困難

「簡單」版本的明顯優勢：
- 更易於理解
- 實作更快
- 測試更容易
- 可在真正需要時再重構

**好的程式碼，是用最簡單的方式解決今天的問題，而不是提前解決明天的問題。**
